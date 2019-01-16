## The `root` directory

The root directory of the Memory Process File System contains multiple directories and file _pmem_ which contains the physical memory of the target.

The `/name/` and `/pid/` directories list processes by name and by pid.

Other directories are related to plugins with primary examples being the _.status_ and _py_ directories.

The _pmem_ file is writable if a write-capable memory acquisition device is used.

### Example

The example below shows hex editing of the _pmem_ file which reflects the physical memory of the target being analyzed. In this example the low stub is being analyzed and the kernel page table base (PML4) is marked at address 0x10a0.

[[resources/root_root.png]]

### For Developers
It is possible to add sub-directories if registering general/root functionality in native plugins.