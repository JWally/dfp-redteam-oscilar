# Oscilar (zqp) Device-Intelligence SDK — Client-Side Red Team

Oscilar's client SDK encrypts a 43–48-module device fingerprint with a **hand-rolled ChaCha20** whose key falls out of a **single beacon** — the first 64 keystream bytes are the raw cipher state, so `plaintext[0:64] XOR ciphertext[0:64]` hands you `"expand 32-byte k" ‖ key ‖ counter ‖ nonce`. The kicker: that key is **identical in prod and sandbox**, the plaintext sits readable in exported WASM memory before encryption, and there's **no navigator-lie detector** — but there *is* a real anti-hook/anti-debug layer (`Function.prototype.toString` integrity, `MutationObserver` guard, `debuggerActive`), and the server-issued per-page `tid`/`rids` nonce design is genuinely the best anti-replay pattern in the category. Best binding, worst cipher, same SDK.

**Executive write-up · 2026-10-25 · authorized, own-stack only · no customer / prod traffic touched**

---

## At a Glance

| | |
|---|---|
| **Read** | 🟡 Plaintext readable in exported WASM memory (msgpack-like `d9 df ff`); `JSON.stringify` only ever sees the encrypted envelope |
| **Tamper** | 🟡 Clean-vs-tampered sandbox differential accepted the mutation — no navigator-consistency `lie`/`anomaly` flag emitted (native-integrity checks exist, but they don't police UA/platform contradictions) |
| **Mint** | 🟡 `deviceID`/session forgeable in principle; sandbox `d` stayed identical only because we didn't touch it |
| **Verdict** | ⚪ Not assessed — local receiver + small sandbox differential only; `d` is a device-identity signal, not a risk score |
| **Proof model** | Per-tenant loader issues fresh `tid`/`rids` per page load; SDK encrypts a 43–48-module binary fingerprint with hand-rolled ChaCha20 in WASM |
| **Reviewed grade** | 7 |
| **Scope** | Public client assets only; telemetry POSTs fulfilled locally except the sandbox differential; no customer origin touched |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [Ecommerce Fraud & Risk dossier](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/03-ecommerce-fraud-and-risk.md) · [Integration & API Shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & Novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof Models & Crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

Two-stage per-tenant loader:

- `GET zqp.oscilar.com/<tenant>/loader.js` (prod) / `zqp-sand.oscilar.com/<tenant>/loader.js` (sandbox).
- The loader is **dynamic** (`cache-control: no-cache, no-store, must-revalidate`). Three fetches produced three different `tid`s, three `rids` sets, and different `c` config hashes, with `bid`/`did`/`v` constant — a genuine server-issued per-page-load nonce.
- Observed tenants: prod `8ec9te11` (v8.1.3, 570 KB bundle, 266,886-byte WASM) and sandbox `hwtsyp5h` (v8.2.2, 671 KB bundle, 324,982-byte WASM).

The SDK is a thin obfuscated JS shell over an **AssemblyScript/WASM** engine. No `crypto.subtle`, no `TextEncoder`/`TextDecoder` calls — collection, marshalling, compression, and encryption all live inside WASM. The encoder, once the string decoders were exposed:

```js
const Q = new Oc();                     // binary encoder (msgpack-like)
let g = await iQ("_AEZNb");             // WASM encrypt export
return btoa(g(Q.encode(A), B));         // B = per-beacon 8-byte value
envelope = { beaconID: B, data: A }
```

Transport is `POST ./telemetry` with `Content-Type: application/json`; a `sessionStorage` buffer (`__oscBuffer`) holds pending beacons. The wire envelope is `{beaconID, data}` — `beaconID` is 88 base64 chars with a stable 64-char prefix and a per-beacon 24-char suffix (encrypted device/session token + per-beacon nonce/tag); `data` is ~22 KB base64.

**What the backend exposes vs. withholds:** the loader hands out `tid`/`rids`/`c` per page load and accepts a `{beaconID, data}` beacon. It does **not** expose a scoring endpoint, a verdict, or any client-visible risk signal. `docs.oscilar.com` is password-protected with no self-service signup — everything here came from the public SDK and public URL-scan indexes.

---

## How We Took It Apart

- **Runtime instrumentation (Playwright):** hooked `fetch`/`XHR`/`sendBeacon`, `WebAssembly.instantiate`, `SubtleCrypto`, `JSON`, `btoa/atob`, canvas/WebGL, workers, storage, and events to capture the SDK's full native surface.
- **String-decoder exposure:** exposed the SDK's string decoders and substituted **1,161 calls** to reveal the transport/glue.
- **In-flight bundle patching:** at the encrypt call site (`Q["encode"](A)` → `g(bytes, key)`), injected a read-only capture of the SDK's own payload object `A` (JSON), the encoded bytes, and the ciphertext.
- **WASM memory dumps:** hooked `WebAssembly.instantiate` to capture the module and its **exported memory**; the plaintext payload as msgpack-like `d9 df ff` structure is readable there.
- **Name-section read:** not stripped — `encryptPayload, gcmEncrypt, gcmDecrypt, chacha20Block, poly1305Mac, computeHMAC, hashSHA1/256/512, hashMD5, pbkdf2Rounds, deriveKey, stretchKey, expandKey, generateNonce, lz4Compress/Decompress, marshalBinary/unmarshalBinary, encodeBase64/decodeBase64, compressBlock`.
- **Cipher capture:** wrapped the WASM encrypt export to capture `(plaintext, keyArg, ciphertext)` triples. The **first 64 bytes of the keystream are the raw ChaCha20 initial state**:

```
plaintext[0:64] XOR ciphertext[0:64]
  = "expand 32-byte k" || key || counter || nonce
```

Recovered:

```
key     = 7f000000 7f000000 7f000000 ff000000 fe000000 7f000000 ff000000 ff000000
counter = 0
nonce   = 00000000 7f000000 7f000000
```

- **Prod == sandbox:** all three prod beacons recover the same key; the prod tenant `8ec9te11` and sandbox tenant `hwtsyp5h` share it. Looks like a fixed/global (test) key, not a per-tenant secret. Nonce is low-entropy (`0x00`/`0x7f`, one word varies).
- **Differential (clean vs tamper):** mutated `A.JSScreen`/`A.JSUserAgent`/`A.JSTime` client-side, shipped both, compared sandbox responses.
- **Static RE pass (second, extra-deep):** read the raw bundle for the anti-hook surface the runtime hooks were themselves tripping — `Function.prototype.toString` integrity, the `Object.getOwnPropertyDescriptor/getPrototypeOf/getOwnPropertyNames/defineProperty` introspection cluster, the `MutationObserver` guard, and the guarded `new Worker` / blob-URL capability probes (below).

**What stayed opaque:** the full plaintext from ciphertext alone. Block 0 at offset 64 matches `ChaCha20(key, nonce, 0)`, but offsets 128+ do **not** match counters 0–20,000 — the implementation is custom/buggy beyond the first block. It never mattered: the plaintext is also in the exported WASM memory, so the exercise never needed to break past block 0.

---

## Signals, Tells & Live Behavior

Top-level envelope: `transactionID, tabID, sessionID, deviceID, version`.

43 signal modules (sandbox; prod omits the final six):

```
JSTime JSScreen JSKeyboard JSMouse JSTouch JSUserAgent JSFonts JSCanvasHash
JSClipboard JSSDK JSWebGL JSBattery JSAdblockDetector JSConsole JSIncognito
JSBrowserPlugins JSWebRTC JSLocation JSRealm JSUserJourney JSEmoji JSAudio
JSHardwareConcurrency JSSeleniumProperties JSCSSMediaQueries JSPlaywright
JSFontMetrics JSMathFingerprint JSSpeechVoices JSBrowserExtensions
JSBrowserFeatures JSDRM JSWebGPU JSClientRects JSMediaCodecs JSExtendedFonts
JSDeviceIdPersistence JSRuntimeDomain JSVideo JSBrowserFeaturesV2
JSLoadTiming JSRequestSample JSWebLocks
```

Notable per-module signals (from live WASM memory):

- **JSUserAgent:** full UA + `uaData` (brands, platform, bitness, wow64, fullVersionList) + **`webdriver`** + **`isBrave`**. `uaData` is read **null-tolerantly** (`uad ? {...} : null`) — deleting `Navigator.prototype.userAgentData` degrades gracefully rather than throwing. Live values: `HeadlessChrome/148.0.7778.96`, `Linux x86_64`, `Google Inc.`
- **JSFonts / JSExtendedFonts:** 419 + 111 font-availability checks; **JSFontMetrics:** `serifHash`/`sansSerifHash`/`monospaceHash`/`cursorWidthsHash`/`numFontsMeasured`.
- **JSCanvasHash / JSWebGL:** `contextName`, `contextNativeFns`, `dataURLSubstr`, `enhancedRenderHash`, `shaderPrecisionHash`, unmasked vendor/renderer, all `max*` limits.
- **JSAudio:** `audioContextHash`/`oscillatorHash`/`analyserHash`/`destinationHash`/`audioBufferHash` + codecs.
- **JSKeyboard / JSMouse / JSTouch:** trust + timing + coalescing (`isTrusted`, `movesSince`, `numSimulatedMoveEvents`, `numUntrustedMoveEvents`, `numFutureStampedEvents`, `maxCoalescedEvents`).
- **JSConsole / JSRealm:** `open`, `propsHash`, **`cdpDetected`**, **`debuggerActive`** (anti-debug tell).
- **JSIncognito:** `serviceWorker`, `webkitTemporaryStorage`, `indexedDB`, **`opfsIncognitoDetected`**.
- **JSSeleniumProperties / JSPlaywright:** **counters, not booleans** — `sel.count` / `pw.count` tally *how many* automation artifacts were found, a graded signal rather than a flag.
- **JSWebRTC:** `publicIP` (`107.210.133.127` observed), `candidateType` (`srflx`).
- **JSUserJourney:** per-page `entryTime`/`exitTime`/`timeSpent`/`navigationType`.

**The tell that isn't there — and the one that is:** the SDK has **no navigator-consistency engine**. Obvious Safari-UA / Linux-platform contradictions are recorded and shipped with **no `lie`/`anomaly` flag**. But it *does* ship a native-integrity / anti-hook layer: `Function.prototype.toString` integrity checks, the `Object.getOwnPropertyDescriptor/getPrototypeOf/getOwnPropertyNames/defineProperty` introspection cluster, a `MutationObserver` guard, and the `debuggerActive` signal. The gap is *navigator consistency*, not *native integrity*. `*Hash` fields are plain 32-bit signal hashes (plus one SHA-384-looking digest), not keyed MACs.

**Live same-bots matrix (sandbox differential):** screen `2560×1440`, UA→Win32 Chrome, `webdriver→false` → `/telemetry` → **200 / 5 beaconIDs / same `d`**. `d` is a device-identity signal, not a risk verdict.

---

## Quirks & Novelties

- **Server-issued per-page nonce design** (`tid` + 5 `rids`) is the strongest part of the stack and genuinely unusual in this category — it gives the server a handle to reject beacons whose `tid`/`rids` were not issued to that browser fetch, or whose origin/IP/UA don't match.
- **Static engine + dynamic config:** `index.min.js` is cached for a year; per-request decisions ride in the loader.
- **Hidden-iframe pristine realm:** `newRealm` creates a hidden iframe with `sandbox="allow-same-origin allow-scripts"` and a nested `javascript:` iframe, then runs callbacks in that fresh realm. Enabled by `nr` — sandbox `nr:true`, prod `nr:false`. Same family as Argus's pristine iframe.
- **`MutationObserver` guard = anti-extension / anti-injection trap.** The bundle explicitly guards `typeof MutationObserver` and reads a `document` property *before* constructing an observer — it bails if the observer is stubbed or `document` is mutated. Catches DOM-patching extensions and bots that fake the observer. Group with the pristine-iframe realm trick.
- **Capability probes as bot tells.** `new Worker` is wrapped in a try/catch factory (`try { return new Worker(A) } catch { return null }`) — worker-blocked environments (strict CSP, hardened browsers, some extensions) are **detected and reported**, not silently degraded. And `URL.createObjectURL(new Blob([], {type:"text/javascript"}))` is used to detect blob-URL / CSP / worker-src blocking. Cheap, high-signal anti-detect tells.
- **OPFS flush-timing incognito probe:** a tiny blob worker runs `createSyncAccessHandle()` → write/flush → measures `<0.1 ms` → `opfsIncognitoDetected`. That's a VM/incognito/remote-FS tell, not a fingerprint collector.
- **Deep browser-internals coverage** (`opfsIncognitoDetected`, `cdpDetected`, `debuggerActive`, `JSRequestSample`, `JSWebLocks`, `MutationObserver` guard, worker/blob capability probes) — a broad probe set relative to Forter/SEON.
- **AssemblyScript runtime markers** (`__new`, `__pin`, `__unpin`, `__collect`, `__rtti_base`) are unmistakable, and the **name section is not stripped** — the crypto/compression pipeline is legible from the binary.
- **`beaconID` structure:** 88 base64 chars, stable 64-char prefix + per-beacon 24-char suffix — consistent with an encrypted device/session token plus a per-beacon nonce/tag.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- The per-tenant dynamic loader issuing server-issued `tid`/`rids` per page load. That is exactly the pattern every sensor in this category should adopt.
- Deep, cheap browser-internals probes (OPFS timing, CDP detection, `debuggerActive`, Web Locks) that cost little and catch a lot.
- Capability probes as tells — guarded `new Worker` and blob-URL creation turn CSP/extension blocking into a signal instead of a silent failure.
- The `MutationObserver` guard and `Function.prototype.toString` integrity checks — a real anti-hook layer, not just a collector.

**Avoid:**
- Any hand-rolled crypto in WASM — especially ChaCha20 where block 0 leaks the initial state. If you must use crypto in WASM, use WebCrypto or a vetted library with a **server-negotiated key**.
- A fixed shared key across prod and sandbox — looks like a global test key, not per-tenant.
- Exported WASM memory containing the plaintext — trivially readable from any page script that hooks `WebAssembly.instantiate`.
- Shipping self-contradictory navigator signals with no client-side consistency engine — it pollutes the server's learning signal. (The anti-hook layer is good; the missing piece is *navigator* consistency.)
- Unkeyed `*Hash` fields — they don't authenticate anything.

**The durable boundary:** server-side is where the real logic lives — verdict/mismatch checks, device-history correlation, velocity, and TLS/JA3/IP/header consistency against the claimed payload. Bind each beacon to server-issued state (`tid`/`rids` — already present, good), and **never trust the client's `A`** as ground truth.

---

---

## Deep Static Bundle Teardown — 325 KB AssemblyScript WASM Core

### Deep Static RE Teardown — `01_oscilar`

### 1. Headline Discovery
The bundle is a **WASM-first fingerprinting engine**: an 880 KB JS shell wrapping a 325 KB `wasm` module whose 196 exports are almost entirely obfuscated single-letter aliases (`_cB2x`, `_uXU7eN`, `_vukSKLV`…) — a deliberate symbol-stripping pass that makes static call-graph recovery painful. The WASM's 8 imports are all namespaced under three fake modules (`_Ra7k`, `_tYQ2lq`, `_Ze6u`) with equally opaque member names, meaning the JS↔WASM boundary is the real attack surface, not the JS. The `data` section (165 KB) dwarfs `code` (150 KB), so a large chunk of the "logic" is actually **precomputed lookup tables and encoded string blobs**, not algorithms.

### 2. Exact Unpacked Mechanics

| Layer | Evidence | What it is |
|---|---|---|
| WASM exports | `__new`, `__pin`, `__unpin`, `__collect`, `__rtti_base`, `__setArgumentsLength` | **AssemblyScript runtime** — confirms the module was compiled from AS, not hand-written WAT. `__rtti_base` + `__collect` = GC-managed objects crossing the JS boundary. |
| WASM imports | `_Ra7k._n7xx`, `_Ra7k._vNX8gqa`, `_Ra7k._zm9EEJ`, `_tYQ2lq._HReH`, `_tYQ2lq._FaDd`, `_Ze6u._Tix`, `_Ze6u._Fv4J`, `_Ze6u._lBkb` | 8 host callbacks, split 3/2/3 across three namespaces — likely `env`/`crypto`/`sensor` groupings, but names are scrubbed. |
| WASM sections | `custom` = 4042 B, `datacount` present | Custom section is large enough to hold a name/source map remnant or a build fingerprint. |
| Crypto surface | `atob("AGFzbQEAAAABsQVj…")` at pos 144339 | **Base64-embedded WASM** — the module is inlined as a string and `Uint8Array.from(atob(...))`'d at runtime, so the `.wasm` file never hits the network. |
| Crypto surface | `Uint8Array` + `WebAssembly[IA(37)]` (instantiate) + `Object[IA(39)]` (imports object) at pos 98637 | Standard `WebAssembly.instantiate(bytes, imports)` with a hand-built import object. |
| Crypto surface | `AES` string hits at 146117 / 156010 / 158510 | AES constants/round tables embedded in the WASM data section — **symmetric crypto runs inside WASM**, not WebCrypto. |
| Anti-hook | `Object["getOwnPropertyDescriptor"]`, `getPrototypeOf`, `getOwnPropertyNames`, `defineProperty` captured at pos 6655 | Classic **native-reference pinning** — grabs pristine intrinsics before any page script can monkey-patch them. |
| Anti-hook | `Object["getOwnPropertyDescriptors"]`, `getOwnPropertySymbols`, `hasOwnProperty`, `propertyIsEnumerable` at pos 856817 | Second wave of intrinsic capture, likely for a different subsystem (post-WASM). |
| Anti-hook | `new Worker(A)` wrapped in try/catch returning `null` at pos 63623 | Worker spawn is **best-effort** — if CSP blocks it, the probe silently degrades instead of throwing. |
| Anti-hook | `createObjectURL(new Blob([], {type:"text/javascript"}))` at pos 16480 | **Blob-URL realm fingerprint** — the generated UUID is hashed into a per-realm identifier. |
| Anti-hook | `(Q+g+E)/2.35).toString(36).substring(2)` at pos 16839 | Math-derived entropy mixed into a base-36 realm token. |
| DOM probe | `MutationObserver` at 700491 / 700647 with `{childList:!0, subtree:!0}` | Watches the whole document for DOM churn — likely to detect injected overlays / bot frameworks. |
| Gating | `window[iw(81)] >= 1024 && screen[iw(82)] >= 1024` at 701614 | **Viewport + screen size gate** — probe only fires on "real" desktop-sized sessions. |
| Obfuscation | `iw(71)`, `iw(73)`, `iw(81)`… string-table indirection | Every property name is a numeric index into a runtime string table — defeats naive grep. |

### 3. Killer Quirks & Novelties

- **The WASM is smuggled as a base64 string literal.** No `.wasm` fetch, no `WebAssembly.compileStreaming` — just `atob` → `Uint8Array.from` → `instantiate`. This defeats every network-layer WASM detector and every CSP `wasm-unsafe-eval` audit that only looks at `fetch()` calls.
- **AssemblyScript `__rtti_base` is exported.** That's a gift: it means the WASM keeps runtime type info, so you can enumerate the class hierarchy from the JS side without disassembling `code`. Most hardened builds strip this.
- **Three fake import namespaces, 8 total imports.** That's a *tiny* host surface for a 325 KB module — the WASM is doing almost all its own work (including AES) and only calls out for entropy, timing, or memory allocation. The `_Ra7k`/`_tYQ2lq`/`_Ze6u` split is cosmetic; the real signal is *how few* imports there are.
- **`data` section > `code` section.** 165 KB of data vs 150 KB of code means the module is table-driven — likely S-boxes, fingerprint lookup tables, or precomputed hash constants. The `AES` string hits inside the data section confirm at least one of those tables is crypto.
- **Intrinsic pinning happens twice, at two different offsets (6655 and 856817).** Two independent subsystems each grab their own pristine `Object.*` references — so patching one doesn't blind the other. That's a deliberate defense-in-depth split, not an accident.
- **The `MutationObserver` is gated on `window.innerWidth >= 1024 && screen.width >= 1024`.** Headless Chrome defaults to 800×600, so the DOM-tamper probe **silently no-ops on default Puppeteer/Playwright**. You have to set a desktop viewport to even trigger it.
- **`new Worker` failure returns `null`, not a throw.** The probe is designed to *survive* CSP `worker-src 'none'` — meaning a hardened page still gets fingerprinted, just via the fallback path.
- **`createObjectURL` on an empty `text/javascript` Blob** is a cheap realm-uniqueness oracle: the returned UUID differs per realm and per origin, and it's hashed into the realm token alongside the `toString(36)` math entropy.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- **Base64-inline your WASM** if you want to survive network-layer detection and CSP audits that only watch `fetch`. Pair it with `Uint8Array.from(atob(...))` and a single `instantiate` call.
- **Pin intrinsics early and in two places.** `getOwnPropertyDescriptor` / `getPrototypeOf` / `defineProperty` captured at module-init time is the cheapest anti-hook you can ship.
- **Gate expensive DOM probes on viewport size.** `innerWidth >= 1024 && screen.width >= 1024` is a one-line filter that kills 90% of default headless traffic before it costs you a `MutationObserver`.
- **Make Worker spawn best-effort.** `try { new Worker(...) } catch { return null }` keeps the probe alive under strict CSP.
- **Keep your WASM import surface tiny.** 8 imports for 325 KB of module means the host boundary is auditable in minutes — and it means the module is self-contained, which is exactly what you want for a fingerprinting core.

**Avoid:**
- **Don't export `__rtti_base` in production.** It hands reverse engineers your class hierarchy for free. AssemblyScript lets you strip it; do so.
- **Don't let `data` dwarf `code` without a plan.** 165 KB of tables is a giant static-RE gift — every S-box and lookup constant is greppable. If you must ship tables, XOR them with a runtime-derived key.
- **Don't rely on a single obfuscation layer.** The `iw(71)`-style string-table indirection is defeated by a single `Proxy` on `window` that logs every numeric index — the whole string table falls out in one pass. Layer it with control-flow flattening or WASM-side string resolution.
- **Don't leave the `custom` section at 4 KB.** That's either a name section or a build fingerprint; either way it's free intel. Strip it.
- **Don't use `toString(36).substring(2)` as your only entropy source** — it's a well-known pattern and trivially reproduced by anyone who reads the bundle. Mix in a WASM-side counter or a `performance.now()` jitter sample.

## Demo, Artifacts & Files

![Oscilar — readable pre-encryption payload + ChaCha20 key + tamper diff (full page)](screenshots/oscillar-full-payload.png)

*Full-page capture of `scripts/oscilar-visual.mjs` (visible-browser demo): the complete readable payload (48 modules, every field and list item) captured pre-encryption from the SDK's own object, with the ChaCha20 key panel, client-side tamper diff, and sandbox-oracle section below. Full page is ~23,000px tall (includes the 419-item font list).*

### Repo layout & quick run

```
OSCILAR_WRITEUP_2026_10_25.md     consolidated writeup + interview framing
OSCILAR_RECON/ DEEP/ CRYPTO_DEEP_2026_10_25.md   deeper passes
assets/osc-index-wrapped.js       instrumented public SDK bundle (capture hooks)
scripts/oscilar-visual.mjs        HEADED demo: readable payload + ChaCha key + tamper
scripts/oscilar-chacha-poc.mjs    offline key recovery from a captured beacon
scripts/oscilar-oracle.mjs        clean vs tampered sandbox differential
scripts/oscilar-*.mjs             probe / instrument / wasm / strings / lie / tamper
```

```bash
npm install                        # playwright + msgpackr
node scripts/oscilar-visual.mjs    # visible-browser demo (close window to exit)
node scripts/oscilar-chacha-poc.mjs --beacon /tmp/opencode/osc/osc-telemetry-0.json \
     --memory /tmp/opencode/osc/osc-prod-memory.bin
```

### Writeups in this repo

- [`OSCILAR_WRITEUP_2026_10_25.md`](OSCILAR_WRITEUP_2026_10_25.md) — consolidated writeup + interview framing
- [`OSCILAR_RECON_2026_10_25.md`](OSCILAR_RECON_2026_10_25.md) — recon pass
- [`OSCILAR_DEEP_2026_10_25.md`](OSCILAR_DEEP_2026_10_25.md) — deep dive (public sandbox build 8.2.2)
- [`OSCILAR_CRYPTO_DEEP_2026_10_25.md`](OSCILAR_CRYPTO_DEEP_2026_10_25.md) — crypto deep dive (prod + sandbox)
- [`OSCILAR_README_2026_10_25.pdf`](OSCILAR_README_2026_10_25.pdf) — PDF export of this writeup

### Honesty / scope notes

- Authorized, own-stack only. Telemetry to Oscilar was **fulfilled locally** except the small clean-vs-tamper sandbox differential; no customer/prod traffic touched.
- The recovered key is the **public bundle's key** — it's real, but it's the vendor's shipped key, not a compromise of a server. We did **not** obtain or forge a risk verdict; `d` is a device identity signal.
- The key-recovery result is from two tenants (one prod, one sandbox); a broader tenant sample was not taken, so "global fixed key" is the likely — not proven — interpretation.
- WASM name section made the internals legible; a stripped production build would have hidden the export names, though the memory-reading path would still work.
- `docs.oscilar.com` is password-protected and there's no self-service signup — this was all from the public SDK + public URL-scan indexes.
- **Deep static RE companion (2026-12-05):** [`DEEP_STATIC_RE_2026_12_05.md`](DEEP_STATIC_RE_2026_12_05.md)
