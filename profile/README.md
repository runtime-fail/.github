<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/banner-light.svg">
    <img alt="runtime.fail — Native software, running in a browser tab." src="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/banner-dark.svg" width="840">
  </picture>

  <br><br>

  <a href="https://runtime.fail"><img src="https://img.shields.io/badge/web-runtime.fail-e64a50?style=flat-square&labelColor=0b0b0b" alt="runtime.fail"></a>
  <a href="mailto:contact@runtime.fail"><img src="https://img.shields.io/badge/contact-contact%40runtime.fail-262626?style=flat-square&labelColor=0b0b0b" alt="contact@runtime.fail"></a>
</div>

<br>

## Focus

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pillars-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pillars-light.svg">
    <img alt="Focus areas: Web Ports, Static Recompilation, Reverse Engineering, Tooling & Glue" src="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pillars-dark.svg" width="840">
  </picture>
</div>

## Pipeline

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pipeline-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pipeline-light.svg">
    <img alt="Pipeline: Native Target to Recomp and Clang to Web Subsystems to Browser Tab" src="https://raw.githubusercontent.com/runtime-fail/.github/main/assets/pipeline-dark.svg" width="840">
  </picture>
</div>

## How it works

- **Execution:** Native C/C++ engines and statically recompiled binaries compiled down to WebAssembly with `SharedArrayBuffer` / pthread support where threading is required.
- **Graphics & Audio:** Direct3D, OpenGL, and platform audio backends shimmed onto WebGL / WebAudio without requiring native plugins.
- **Storage:** Client-side virtual filesystems backed by OPFS and IndexedDB—game data is mounted locally in the browser and never leaves your machine.
- **Networking:** Native socket and lobby APIs bridged over WebSockets and WebRTC relays for multiplayer.

| Layer | Technologies |
|---|---|
| Core & Recomp | `C` · `C++` · `LLVM` · `WebAssembly` |
| Graphics & I/O | `WebGL` · `WebAudio` · `OPFS` · `Gamepad API` |
| Tooling & Shims | `Python` · `JavaScript` · `Emscripten` · `PowerShell` |

## Status

Most projects live in private repositories while in active development. Public releases, libraries, and shared tooling land here as they stabilize.

> [!IMPORTANT]
> No game assets, keys, or proprietary binaries are ever distributed. Every port requires your own legally obtained copy. Not affiliated with or endorsed by any rights holder.

## Security & Contributing

- **Vulnerabilities:** Report security issues privately to [contact@runtime.fail](mailto:contact@runtime.fail) — see [`SECURITY.md`](../SECURITY.md) for scope and disclosure details.
- **Bugs & PRs:** Check [`CONTRIBUTING.md`](../CONTRIBUTING.md) before opening a pull request. Never include game assets, keys, or proprietary binaries in issues, logs, or commits.
