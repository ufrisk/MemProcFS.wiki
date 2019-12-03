## The `threads` per-process directory

The directory _threads_ exists as a sub-directory in each process directory.

The _threads_ directory contains one sub-directory for each thread named after its Thread ID (TID) and the _threads.txt_ informational file.

Each thread sub-directory contains an _info.txt_ file and files for the ETHREAD kernel struct, the kernel stack, the user mode stack and the thread environment block. Please note that not all files are guaranteed to exist - for kernel exclusive threads the user-mode kernel thread will be missing.

Each module directory contains a number of informational files and directories related to the loaded module. The files and directories and their contents are listed below:

| File               | Description                                                                   |
| ------------------ | ----------------------------------------------------------------------------- |
| __threads.txt__    | Summary of threads related to the current process.                            |
| [tid]/__info.txt__ | Information about the current thread.                                         |
| [tid]/__ethread__  | The ETHREAD kernel structure.                                                 |
| [tid]/__kstack__   | The kernel mode thread stack.                                                 |
| [tid]/__stack__    | The user mode thread stack.                                                   |
| [tid]/__teb__      | The thread environment block page.                                            |

Files _threads.txt_ and _info.txt_ are read only. Other files in the individual thread sub-directories are writable if a write-capable memory acquisition device is used.

### File: threads.txt

The file _threads.txt_ contains information about threads related to the process. The meaning of the different columns are as follows:

```
#       PID     TID          ETHREAD STATUS/PRIO   ExitSt     StartAddress                 TEB          StackBase         StackLimit  CreateTime                 ExitTime
=========================================================================================================================================================================================
0000    632     636 ffffa50850fbe080  4  0  9  a        0 ffffa50850fbe698 --                0 :                0 >                0 [2019-10-22 15:34:28 UTC :: 2019-10-22 15:34:28 UTC]
0001    632     652 ffffa50850fbf080  5  0  9  a        0     7ffac836ceb0 --       5ee1e5c000 :       5ee2100000 >       5ee20f4000 [2019-10-22 15:34:28 UTC ::                     ***]
0002    632     664 ffffa50851c36080  5  0  9  a        0     7ffac836ceb0 --       5ee1e60000 :       5ee2200000 >       5ee21f4000 [2019-10-22 15:34:28 UTC ::                     ***]
0003    632     668 ffffa50851c35080  5  0  9  9        0 ffffb708e5874510 --       5ee1e62000 :       5ee2280000 >       5ee2274000 [2019-10-22 15:34:28 UTC ::                     ***]
0004    632     672 ffffa50851c3a040  5  0  9  9        0     7ffac836ceb0 --       5ee1e64000 :       5ee2300000 >       5ee22f4000 [2019-10-22 15:34:28 UTC ::                     ***]
0005    632     680 ffffa50851c38040  5  0  9  9        0 ffffb708e5876490 --       5ee1e66000 :       5ee2380000 >       5ee2374000 [2019-10-22 15:34:28 UTC ::                     ***]
0006    632     684 ffffa50851c7c080  5  0  9  9        0 ffffb708e5877630 --       5ee1e68000 :       5ee2400000 >       5ee23f4000 [2019-10-22 15:34:28 UTC ::                     ***]
0007    632     696 ffffa50853272080  5  0  9  d        0     7ffac836ceb0 --       5ee1e88000 :       5ee2480000 >       5ee2474000 [2019-10-22 15:38:26 UTC ::                     ***]
0008    632     740 ffffa50851c34040  5  0  9  9        0     7ffac836ceb0 --       5ee1e72000 :       5ee1db0000 >       5ee1da4000 [2019-10-22 15:34:28 UTC ::                     ***]
0009    632    2220 ffffa508507f5080  5  0  9  9        0     7ffac836ceb0 --       5ee1e7e000 :       5ee2080000 >       5ee2074000 [2019-10-22 15:36:32 UTC ::                     ***]
000a    632    3964 ffffa50854d45500  5  0  9  a        0     7ffac836ceb0 --       5ee1e82000 :       5ee2500000 >       5ee24f4000 [2019-10-22 15:36:32 UTC ::                     ***]
000b    632    8248 ffffa50851f94080  5  0  9  9        0     7ffac836ceb0 --       5ee1e84000 :       5ee2580000 >       5ee2574000 [2019-10-22 15:36:43 UTC ::                     ***]
000c    632   10112 ffffa50854d4a080  5  0  9  9        0     7ffac836ceb0 --       5ee1e86000 :       5ee2180000 >       5ee217b000 [2019-10-22 15:38:15 UTC ::                     ***]


```

### Example

The example below shows the files in the _modules/Actioncenter.dll_ sub-directory of the _explorer.exe_ process. All files are related to the _Actioncenter.dll_ module which is loaded into the explorer.exe process.

Shown in Notepad++ are the sections of the .DLL. While Ubuntu shows the entry, size, exported functions and the three first imported functions.

[[resources/proc_threads.png]]

### For Developers
The _threads_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_threads.c_ in the _vmm_ project.