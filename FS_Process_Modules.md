## The `modules` per-process directory

The directory _modules_ exists as a sub-directory in each process directory.

The _modules_ directory contains one sub-directory for each loaded module (.DLLs and EXEs)

For _kernel_ "processes" such as the System process in Windows (PID 4) the directory will contain loaded drivers (.SYS-files and .DLLs)

Each module directory contains a number of informational files and directories related to the loaded module. The files and directories and their contents are listed below:

* **base:** base virtual address of the module.
* **directories:** information about the 16 data directories in the PE/MZ header.
* **entry:** entry point virtual address of the module.
* **export:** functions exported by the module.
* **import:** functions imported by the module and their corresponding modules.
* **sections:** sections of the module.
* **size:** size of the module.
* **directoriesd:** directory containing a file for each of the 16 data directories.
* **sectionsd:** directory containing a file for each section.

Files in the individual module directories are read-only. Files in the **directoriesd** and **sectionsd** sub-directories are writable if a write-capable memory acquisition device is used.

### Example

The example below shows the files in the _modules/Actioncenter.dll_ sub-directory of the _explorer.exe_ process. All files are related to the _Actioncenter.dll_ module which is loaded into the explorer.exe process.

Shown in Notepad++ are the sections of the .DLL. While Ubuntu shows the entry, size, exported functions and the three first imported functions.

[[resources/proc_modules.png]]

### For Developers
The _modules_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_ldrmodules.c_ in the _vmm_ project. The plugin contains limited caching functionality that will allow it to cache generated listings of the export and import address tables.