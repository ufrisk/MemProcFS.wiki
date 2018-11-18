## The `vmemd` per-process directory

The directory _vmemd_ exists as a sub-directory in each process directory.

The directory contains files of virtual memory according to the process memory map. Each file maps towards a memory map entry. A file may consist of one or more contiguous virtual memory pages with the same page permissions (srwx - supervisor-read-write-execute) and should map perfectly against the process memory map.

The Memory Process File System will use tag information in the memory map, such as module/.dll name, and include it in file names should such information exist.

The files in the _vmemd_ directory does not allow read/write past the end of file even if virtual memory with different page permissions should exist contiguously in virtual memory after the end of the file.

Files are writable if a write-capable memory acquisition device is used.

### Example

The example below shows hex editing of the file _0x00007ff74d0000-cmd.exe.vmem_ - when looking at the process memory map file the hex edited file maps perfectly towards the virtual memory page containing the PE(MZ) header of the cmd.exe module in the cmd.exe process.

[[resources/proc_vmemd.png|hexediting a virtual memory file in the vmemd directory.]]

### For Developers
The _vmemd_ sub-directory is implemented as a "stand alone" native C-code plugin. The plugin _m_vmemd.dll_ is located in the plugins directory that exists as a sub-directory to the directory of _MemProcFS.exe_. Well documented source code exists in the _m_vmemd_ project in the Visual Studio solution.