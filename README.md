# Reckless — WASM release assets

Standalone release repository for the browser build of **Reckless**
(Rust, licence: AGPL-3.0).

Original repository: https://github.com/codedeliveryservice/Reckless.git

## Release files

These generated files are required at runtime; they are uploaded to a
GitHub Release and intentionally **gitignored** here:

- `engine.js`
- `engine_bg.wasm`
- `engine.d.ts`
- `engine_bg.wasm.d.ts`

Network files and build tools (if any) are build inputs, not runtime files —
the network is embedded in or fetched alongside the WASM module by the worker.

## Licence

AGPL-3.0. Keep the upstream licence notice with the release.
