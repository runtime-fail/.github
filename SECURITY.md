# Security Policy

## Reporting a Vulnerability

Do **not** open a public GitHub issue, pull request, or discussion for security vulnerabilities.

Email **[contact@runtime.fail](mailto:contact@runtime.fail)** with:
- Affected repository and commit/tag (or URL if deployed)
- Vulnerability class and potential impact (e.g. sandbox escape, XSS, SSRF in netcode relays, RCE in build/recomp tooling)
- Minimal reproduction steps, payload, or proof of concept
- Browser, OS, and environment details if client-side

We aim to acknowledge reports within 48 hours and coordinate a fix before any public disclosure.

## Scope

In scope across `runtime-fail` repositories and hosted services:
- **Client runtime & shims:** Cross-site scripting, origin/COOP/COEP bypasses, OPFS/IndexedDB data corruption or leakage, WebAssembly memory-corruption primitives exposed to untrusted input.
- **Networking & relays:** Authentication bypasses, relay abuse, DoS vectors, or packet-parsing memory safety bugs in lobby/socket shims.
- **Toolchains & recompilers:** Arbitrary code execution or path traversal when parsing untrusted binaries, archives, or asset containers.

Out of scope:
- Crashes or WASM traps caused by malformed, pirated, or modified user-supplied game files (open a normal bug report if reproducible on clean legal assets).
- Missing or misconfigured security headers on third-party embeds or local dev servers.
- Denial of service via excessive local client resource usage (e.g. OOM on oversized user assets).

## Disclosure & Credit

Please give us reasonable time to patch and deploy before publishing details. If you'd like credit in the advisory or release notes, include the handle or name you want listed.
