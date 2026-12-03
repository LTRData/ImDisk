# ImDisk architecture

ImDisk is a legacy virtual disk driver for Windows. It emulates partitions/volumes, floppy disks and CD/DVD devices, not complete disks through a modern virtual storage adapter. This is an intentional historical design constraint, not a missing abstraction to be modernized in this repository.

```text
Windows volume/device I/O
    <-> imdisk.sys
        <-> image file / virtual memory / proxy backing
```

| Area | Responsibility |
| --- | --- |
| [sys](sys) | Kernel-mode virtual disk driver. |
| [inc](inc) | Shared native declarations and interfaces. |
| [cli](cli) | Native command-line control tool. |
| [cpl](cpl), [cplcore](cplcore) | Control Panel applet and native API. |
| [svc](svc) | ImDskSvc proxy helper service. |
| [devio](devio) | Native proxy I/O server and related components. |
| [ImDiskNet](ImDiskNet) | Managed ImDisk API, DevioNet and DiscUtilsDevio integration. |
| [imdisk.inf](imdisk.inf) | Native driver installation metadata. |

The proxy mode redirects I/O to cooperating components; the driver also supports backing modes that do not use a proxy. Shared interface definitions must remain consistent across native and managed callers. Preserve device lifecycle, handle ownership, I/O bounds, error and completion semantics.

AWEAlloc and DevIoDrv source is now maintained in [Arsenal Image Mounter](https://github.com/ArsenalRecon/Arsenal-Image-Mounter). ImDisk can use compatible versions of those drivers; do not duplicate them here.

## Maintenance boundary

ImDisk is no longer actively developed; serious security-related issues will be addressed. It is not recommended for recent Windows versions, and many modern applications require complete-disk behavior that ImDisk does not provide. Active feature development by the original author is focused on Arsenal Image Mounter. See [README.md](README.md) for historical compatibility and independent community forks. Architecture documentation is not a commitment to support or redesign for any particular Windows version.
