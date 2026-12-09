# Contributing

## Before You Start

- **Open an issue first** for anything larger than a small bugfix or typo so we don't duplicate work or clash on architecture.
- **Keep PRs focused.** One fix or feature per pull request. Separate refactors from behavior changes.
- **Match the existing style.** C/C++ shims, Python tooling, and JS glue each follow the conventions already in the target repo.

## Legal & Asset Rules

- **Never commit game assets, keys, decryption blobs, or proprietary binaries.** This includes test fixtures extracted from commercial games.
- **Repros must use clean inputs.** If a bug only triggers on a specific game file, describe the format/offset or provide a minimal synthetic fixture—never upload copyrighted files to issues or PRs.

## Writing Good Bug Reports

For runtime crashes, rendering glitches, or build failures, include:
1. **Environment:** Browser + version, OS, GPU/WebGL renderer (`about:gpu` or `chrome://gpu` if graphics-related).
2. **Trace:** Full browser console output, WASM trap / stack trace, or compiler error log.
3. **Flags & build:** Whether `SharedArrayBuffer` / cross-origin isolation is active, and the commit SHA you're running.

## Pull Request Checklist

- Builds cleanly with no new warnings in the target toolchain.
- Tested in a real browser (and with `SharedArrayBuffer` enabled if touching threading/pthreads).
- No proprietary assets, keys, or unrelated changes included.
