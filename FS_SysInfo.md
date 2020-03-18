## The `sysinfo` directory

The directory _sysinfo_ exists as a sub-directory to the file system root.

The directory contains directories and files displaying various system information.


The files in the **sysinfo** directory are listed in the table below:
| File            | Description                                                             |
| ----------------- | ----------------------------------------------------------------------- |
| computername.txt  | Name of the computer                                                    |
| version.txt       | Operating system version on format: major.minor.build                   |
| version-major.txt | Operating system major version                                          |
| version-minor.txt | Operating system minor version                                          |
| version-build.txt | Operating system build number                                           |


The files in the **sysinfo/certificates** directory are listed in the table below:
| File                           | Description                                              |
| ------------------------------ | -------------------------------------------------------- |
| certificates/certificates.txt  | certificate information for all located certificates     |
| certificates/[user]/*.cer      | certificate files                                        |

The files in the **sysinfo/memory** directory are listed in the table below:
| File                  | Description                                              |
| ----------------------| -------------------------------------------------------- |
| memory/pfndbaddr.txt  | virtual address of the PFN database                      |
| memory/pfndb.txt      | short information about each PFN                         |
| memory/physmemmap.txt | physical memory map as interpreted by Windows registry   |


The files in the **sysinfo/net** directory are listed in the table below:
| File              | Description                                                           |
| ----------------- | --------------------------------------------------------------------- |
| net/netstat.txt   | Netstat list of TCP connections. (UDP and TCP listening ports are not yet implemented |
| net/netstat-v.txt | Netstat verbose version - also list time and process image path       |


The files in the **sysinfo/proc** directory are listed in the table below:
| File            | Description                                                             |
| --------------- | ----------------------------------------------------------------------- |
| proc/tree.txt   | Process tree - list processes and their parent processes in a tree view |
| proc/tree-v.txt | Process tree verbose - also list process image path and command line    |

Files in the **sysinfo/** directory and sub-directories are read-only.

### File: proc/tree.txt
The file proc/tree.txt contains a per-pid tree view of the known processes in the system. The view includes all processes including terminated ones.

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

### File: net/netstat.txt
The file net/netstat.txt contains a listing of active TCP connections similar to _netstat -no_. The listing currently does not display UDP and TCP listening ports - which will be implemented in the future.

```
TCPv4  10.8.0.101:53176  10.8.0.5:445          ESTABLISHED      4  System
TCPv4  127.0.0.1:58326   127.0.0.1:58325       ESTABLISHED   2936  firefox.exe
TCPv4  10.8.0.101:57372  40.67.251.132:443     ESTABLISHED   3796  svchost.exe
TCPv4  10.8.0.101:58523  169.254.164.112:7680  SYN_SENT      4192  svchost.exe
TCPv6  [::1]:58228       [::1]:28473           ESTABLISHED  10416  MemProcFS.exe
TCPv6  [::1]:58231       [::1]:28473           ESTABLISHED  10416  MemProcFS.exe
TCPv4  10.8.0.101:57644  13.93.117.220:443     ESTABLISHED  11824  vsls-agent.exe
TCPv4  127.0.0.1:57949   127.0.0.1:57950       ESTABLISHED  13192  firefox.exe
TCPv6  [::1]:28473       [::1]:58231           ESTABLISHED  17180  leechagent.exe
TCPv6  [::1]:28473       [::1]:58228           ESTABLISHED  17180  leechagent.exe
...
```

### File: memory/pfndb.txt
The file memory/pfndb.txt contains information from the Windows page frame number (PFN) database. Each PFN denotes one 0x1000 (4096) byte physical memory page. For memory mapped as process private the process PID is shown. The flags are as following: [Priority 0-7][Modified M/-][Prototype P/-]. Also the corresponding virtual address is shown if it can be derived.
```
PFN#     PID TYPE    SUBTYPE    FLAG  VIRTUALADDRESS
====================================================
2be54      0 Active  File       7-P                0
2be55      0 Active  File       7-P                0
2be56   3908 Active  ProcPriv   5M-     7ff836d72000
2be57   2828 Active  ProcPriv   5M-      20d24013000
...
```

### Example

The example shows the **sysinfo/** directory, the operating system version and the verbose process tree and the verbose netstat.

[[resources/root_sysinfo.png]]

### For Developers
The _sysinfo_ directory is implemented as three built-in native C-code plugins. The plugin sources are located in the vmm project in the files:
- _m_sysinfo.c_
- _m_sysinfo_cert.c_
- _m_sysinfo_mem.c_
- _m_sysinfo_net.c_
- _m_sysinfo_proc.c_
