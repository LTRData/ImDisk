# ImDisk agent instructions

## Maintenance scope

ImDisk is legacy software, no longer actively developed. Serious security-related issues will be addressed; no new features are planned. This is not a modernization project. See [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). Active feature development by the original author is focused on [Arsenal Image Mounter](https://github.com/ArsenalRecon/Arsenal-Image-Mounter).

- Keep maintenance changes narrowly scoped to the identified problem. Do not redesign storage integration, add features, remove historical compatibility paths or mass-modernize code/toolchains without explicit maintainer direction.
- Preserve shared native/managed ABI, IOCTL contracts, architecture-specific layouts, proxy semantics, and existing supported configurations. Consult applicable Windows driver documentation before changing kernel behavior. Do not claim that a historical target or modern Windows release is supported just because it builds.
- Preserve access checks, resource lifetimes, I/O bounds and correct error propagation. Verify fixes against the original failure case and existing behavior, including legacy constraints where relevant.
- Use disposable disks and isolated test VMs for kernel verification; distinguish compile checks from runtime results. Record what was actually tested and which historical configurations remain unverified.
- AWEAlloc and DevIoDrv are maintained in Arsenal Image Mounter; do not reintroduce duplicate implementations here. Do not change signing, release policies or merge PRs without explicit authorization.
