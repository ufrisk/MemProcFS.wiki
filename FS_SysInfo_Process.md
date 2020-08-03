## The `sysinfo/proc` directory

The directory _sysinfo/proc_ exists as a sub-directory to the file system root.

The directory contains process related information in a convenient tree format.

The files in the **sysinfo/proc** directory are listed in the table below:
| File            | Description                                                             |
| --------------- | ----------------------------------------------------------------------- |
| tree.txt        | Process tree - list processes and their parent processes in a tree view |
| tree-v.txt      | Process tree verbose - also list process image path and command line    |

Files in the _sysinfo/proc_ directory are read-only.

### File: tree.txt
The file tree.txt contains a per-pid tree view of the known processes in the system. The view includes all processes including terminated ones.

#### Flags: 
`T` Process is terminated<br>
`*` Process is outside standard paths.

```
   Process                  Pid Parent Flag User
-----------------------------------------------------
 - System                     4      0      SYSTEM
 -- Registry                 88      4      SYSTEM
 -- smss.exe                304      4      SYSTEM
 -- MemCompression         1592      4      SYSTEM
 - csrss.exe                396    388      SYSTEM
 - wininit.exe              468    388      SYSTEM
 -- services.exe            604    468      SYSTEM
...
 -- userinit.exe           3996    564   T  JohnSmith
 --- explorer.exe          4028   3996      JohnSmith
 ---- mspaint.exe          1832   4028      JohnSmith
...
```

### Example

The example shows the _sysinfo/proc_ directory and the ordinary non-verbose process tree.

[[resources/root_sysinfo_proc.png]]

### For Developers
The _sysinfo/proc_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_sysinfo_proc.c_ in the vmm project.
