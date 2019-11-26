## The `handles` per-process directory

The directory _handles_ exists as a sub-directory in each process directory.

!!!!

The _modules_ directory contains one sub-directory for each loaded module (.DLLs and EXEs). It also contains the _modules.txt_ info file with shorthand information about each loaded module.

For _kernel_ "processes" such as the System process in Windows (PID 4) the directory will contain loaded drivers (.SYS-files and .DLLs)

Each module directory contains a number of informational files and directories related to the loaded module. The files and directories and their contents are listed below:

| File            | Description                                                                  |
| --------------- | ---------------------------------------------------------------------------- |
| base            | Base virtual address of the module                                           |
| directories     | Information about the 16 data directories in the PE/MZ header                |
| entry           | Entry point virtual address of the module                                    |
| export          | Functions exported by the module                                             |
| import          | Functions imported by the module and their corresponding modules             |
| pefile.dll      | Best-effort reconstructed module, .exe/.dll/.sys, file from memory fragments |
| sections        | Sections of the module                                                       |
| size            | Size of the module                                                           |
| directoriesd    | Directory containing a file for each of the 16 data directories              |
| sectionsd       | Directory containing a file for each section                                 |

Files in the individual module directories are read-only. pefile.dll and files in the **directoriesd** and **sectionsd** sub-directories are writable if a write-capable memory acquisition device is used.

### File: sections

The file sections contains information about the module PE sections. The meaning of the different columns are as follows:

```
#   name  memory address   base offset   size page file offset   size
=====================================================================
00 .text  00007ff7959a1000 00001000  0002e338 r-x  00000400  0002e400
...
05 .rsrc  00007ff7959fb000 0005b000  000084f8 r--  0003b600  00008600
06 .reloc 00007ff795a04000 00064000  00000308 r--  00043c00  00000400
```

### Example

The example below shows the files in the _modules/Actioncenter.dll_ sub-directory of the _explorer.exe_ process. All files are related to the _Actioncenter.dll_ module which is loaded into the explorer.exe process.

Shown in Notepad++ are the sections of the .DLL. While Ubuntu shows the entry, size, exported functions and the three first imported functions.

[[resources/proc_modules.png]]

### For Developers
The _modules_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_ldrmodules.c_ in the _vmm_ project. The plugin contains limited caching functionality that will allow it to cache generated listings of the export and import address tables.