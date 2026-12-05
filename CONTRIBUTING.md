# Contributing to ImDisk

## Maintenance status

ImDisk is legacy software, no longer actively developed. Serious security-related issues will be addressed, but no new features are planned. Other narrowly scoped maintenance changes may be considered by the maintainer; there is no promise to accept feature requests, modern Windows integration changes or large refactorings. See [README.md](README.md) for limitations and independent forks. The original author's active feature development is focused on [Arsenal Image Mounter](https://github.com/ArsenalRecon/Arsenal-Image-Mounter).

## Issues and pull requests

For ordinary reproducible bugs, provide the exact ImDisk version, OS/architecture, backing mode, expected/actual behavior and minimal reproduction. Do not disclose confidential data. Discuss changes beyond a targeted maintenance fix before undertaking them.

Read [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). AI-assisted contributions should follow [AGENTS.md](AGENTS.md); contributors remain responsible for understanding and verifying their code.

Keep fixes small and preserve legacy behavior, shared native/managed interfaces and existing compatibility constraints. Explain the affected component, relevant platform requirements, regression tests and actual build/runtime verification. Use isolated test environments and disposable data. Explicitly identify configurations not tested. No new compatibility or release guarantees are implied by a contribution.

Follow [LICENSE.md](LICENSE.md) and retain copyright and third-party notices. Do not change signing, packaging or release policies as part of ordinary maintenance. Maintainers decide whether changes are accepted, merged or released.
