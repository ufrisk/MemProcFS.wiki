## The `sysinfo` directory

The directory _sysinfo_ exists as a sub-directory to the file system root.

The directory contains files displaying various system information.

The files and their functions are listed below:

* **proctree:** process tree - list processes and their parent processes in a tree view.
* **proctree-v:** process tree verbose - also list process image path and command line.
* **version:** operating system version on format: major.minor.build.
* **version-major:** operating system major version.
* **version-minor:** operating system minor version.
* **version-build:** operating system build version.

Files in the **sysinfo/** directory are read-only.

### File: proctree
The file proctree contains a per-pid tree view of the known processes in the system. The view includes all processes including terminated ones.

#### Flags: 
`T` Process is terminated
`*` Process is outside standard paths.

```
   Process                  Pid Parent Flag 
--------------------------------------------
 - System                     4      0      
 -- Registry                 88      4      
 -- smss.exe                304      4      
 -- MemCompression         1592      4      
 - csrss.exe                396    388      
 - wininit.exe              468    388      
 -- services.exe            604    468      
...
 -- userinit.exe           3996    564   T  
 --- explorer.exe          4028   3996      
 ---- mspaint.exe          1832   4028 
...
```

### Example

The example shows the **sysinfo/** directory, the operating system version and the verbose process tree.

[[resources/root_sysinfo.png]]

### For Developers
The _sysinfo_ directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_sysinfo.c_ in the _vmm_ project.
