## The `Process Base` per-process directory

All processes that are identified are listed in an individual directory shown by name in the `/name/` directory and by PID in the `/pid/` directory.

Each process directory contains both files and sub-directories related to the process. All directories are implemented as separate plugin/modules. Please check the individual documentation for each sub-directory for their function.

The files and their functions are listed below:

* **map:** memory map constructed from walking the actual page tables.
* **name:** name of the process.
* **name-long:** complete name of the process.
* **pid:** process identifier (pid).
* **dtb:** directory table base in physical address space (PML4/PDPT/PT) [memory model dependant]).
* **dtb-user:** user-mode directory table base in physical address space (only for processes with Meltdown mitigations enabled).
* **vmem:** the virtual memory as a file.
* **win-cmdline:** process startup command line if existing.
* **win-entry:** entry point of the process main executable.
* **win-eprocess:** virtual address of the EPROCESS struct.
* **win-modules:** loaded modules (.dlls) by walking the Ldr modules list.
* **win-path:** kernel path of the process executable.
* **win-peb:** process environment block (peb).
* **win-peb32:** 32-bit process environment block (peb) if existing.

The memory map is constructed by walking the actual page tables that the CPUs MMU use to translate virtual memory into physical memory. The memory map only contain user-mode accessible memory for normal processes. Kernel memory mapped into the processes are filtered out for normal processes. The most noteworthy exception is the Windows System process (PID 4) which displays kernel memory.

The virtual memory file `vmem` is an 1:1 mapping between file and user-accessible virtual memory. In the 64-bit x64 memory model memory is located between virtual addresses `0x0-0x7fff'ffffffff`. Non existent memory mappings are null/zero-byte padded. Kernel memory is traditionally put into the range `0x80000000'0000000-0xffffffff'ffffffff` - with the topmost 16 bits set to `0xffff`. Due to file system limitations it's not possible to display this large files on Windows. To analyze kernel memory in the System process it's possible to just remove the top 16-bits (0xffff) from the virtual address and have a look int he file for the correct contents. In the 32-bit x86 and PAE memory models memory are shown in the range `0x0-0xffffffff`.

The win-eprocess file shows the address of the EPROCESS structure in virtual memory. Since EPROCESS is a kernel structure it's not displayed by the Memory Process File System in the process memory map or vmem file for the specific process - even though it may exist in it. To view the EPROCESS in the vmem file please address the vmem file of the System process.

All files in the process base directory are read-only with the exception of the _vmem_ file. The _vmem_ file is writable if a write-capable memory acquisition device is used.

### Example

The example below shows the process directory of _cmd.exe_ with PID 8796. The _win-modules_ file is shown in notepad. The _map_ file is shown in Notepad++ and the _vmem_ file is hex edited at the base of _cmd.exe_ in the hex editor.

[[resources/proc_base.png]]

### For Developers
The process directories are part of the vmm project core. All sub-directories are however implemented as plugins/modules in order to be able to easily extend the Memory Process File System. Plugins may be implemented as native C plugins or as embedded Python plugins. Please consult separate documentation for more information.