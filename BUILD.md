# Building and testing ImDisk

ImDisk is legacy software in maintenance mode, not under active feature development. Serious security-related issues will be addressed. Build instructions describe existing source configurations; they do not establish support for modern Windows or guarantee that historical configurations remain runnable.

## Native source (Windows)

Open [ImDisk.sln](ImDisk.sln) in Visual Studio/MSBuild with compatible C++ tools, Windows SDK and WDK. Inspect the selected project and its imported property sheets, including [imdisk.props](imdisk.props). Older Visual C++ toolsets and WDK 8.1/10 driver configurations are retained; the [driver project](sys/sys.vcxproj) defines platform-dependent toolsets. Select the matching environment instead of unconditionally retargeting the project.

Example from a matching Developer Command Prompt:

```bat
msbuild ImDisk.sln /m /p:Configuration="Win8.1 Release" /p:Platform=x64
```

The solution lists Win32, x64, ARM and ARM64 configurations with additional historical target names. Inspect individual mappings before building. For user-mode-only work, build the relevant CLI, control panel, service or proxy project.

The root [Makefile](Makefile), [dirs](dirs) and WDK 7 property sheets reflect the historical build.exe and distribution environment. The Makefile contains signing and distribution commands and maintainer-specific paths; do not treat it as a generic local build command or run its release targets inadvertently.

## Managed source

The VB.NET projects are in [ImDiskNet/ImDiskNet.slnx](ImDiskNet/ImDiskNet.slnx). Use an SDK supporting the declared target frameworks (including .NET 11 for DiscUtilsDevio) and the relevant .NET Framework targeting packs; use a Visual Studio/MSBuild version supporting SLNX if building the complete solution. See individual project files and [managed properties](ImDiskNet/Directory.Build.props) for dependencies and configuration.

For a focused API build:

```bat
dotnet build ImDiskNet\ImDiskNet\ImDiskNet.vbproj -c Release
```

DevioNet and DiscUtilsDevio are separate projects; select the affected component and test its dependent callers. Managed compilation is not evidence that the kernel driver can run on a given Windows version.

AWEAlloc and DevIoDrv have moved to [Arsenal Image Mounter](https://github.com/ArsenalRecon/Arsenal-Image-Mounter); obtain their source or compatible driver distributions there when needed. See [README.md](README.md) for details.

## Verification and distribution

Use isolated test VMs and disposable images. Reproduce the original issue, then exercise applicable creation, I/O, removal and cleanup behavior, and relevant architectures. Report the exact toolchain, configuration, target and runtime tested; historical compatibility is not inferred from a successful build. Do not promise qualification on untested Windows versions.

Development builds are separate from signed official distributions. Signing, catalog generation, INF changes and distribution packaging require maintainer-approved procedures. Do not modify those policies or publish artifacts as part of ordinary maintenance.
