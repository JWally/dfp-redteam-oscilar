# Deep Static Bundle Teardown (2026-12-05)

> Companion static-RE pass over the local production JS/WASM bundles captured in this repository. Back to [README.md](README.md) · [Field Atlas](https://github.com/JWally/dfp-redteam-index/blob/main/guides/DEEP_BUNDLE_TEARDOWNS.md).

## Deep Static RE Teardown — `01_oscilar`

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
