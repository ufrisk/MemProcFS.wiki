The MemProcFS on ARM64 Windows (Raspberry PI)
=============================================

#### This entry applies to running MemProcFS under Windows on Raspberry PI

#### For instructions regarding Linux please check out [MemProcFS on Linux](https://github.com/ufrisk/MemProcFS/wiki/_Linux)

#### Limitations:
* DMA is currently not supported due to lack of driver support from [FTDI](https://ftdichip.com/drivers/d3xx-drivers/).
* Memory analysis of ARM64 memory dumps are not yet supported.

#### Features:
* Full support for analyzing memory dump files on ARM64 Windows.

## Installation Instructions
1) Install Windows on your ARM64 device. If using Raspberry PI 4 check out [worproject](https://www.worproject.com/) for more information.
2) Download or compile MemProcFS and LeechCore for ARM64. A pre-built binary is found in the [Releases section](https://github.com/ufrisk/MemProcFS/releases/tag/v5.1). Please note that the pre-built ARM64 packages aren't updated for every release. It's recommended to build your own binaries from source with Visual Studio.
3) Install [Visual C++ 2022 redistributables](https://aka.ms/vs/17/release/vc_redist.arm64.exe) from Microsoft.
4) Install the [Dokany virtual file system](https://github.com/dokan-dev/dokany/releases/latest) driver.
5) Unzip MemProcFS to a folder of your choosing.
6) Download and install the Windows SDK from Microsoft. Only select the `Debugging Tools for Windows` feature.
7) Copy the files below to the folder containing the MemProcFS.exe binary:<br/>
   7.1) `C:\Program Files (x86)\Windows Kits\10\Debuggers\arm64\symsrv.dll`<br/>
   7.2) `C:\Program Files (x86)\Windows Kits\10\Debuggers\arm64\dbghelp.dll`
8. Run MemProcFS! **Example:** `memprocfs.exe -device c:\dumps\yourmemorydumpfile.raw`

**Please note that it is not possible to perform DMA attacks using MemProcFS on ARM64 Windows due to the current lack of driver support.**