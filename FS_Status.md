## The `.status` directory

The directory _.status_ exists as a sub-directory to the file system root.

The file contains global Memory Process File System status and configuration settings not related to individual processes. The status and settings are exposed as files - please find them listed below:

* **cache_file_enable:** in-memory caching of memory pages when reading/writing memory - **read/write**
* **cache_paging_enable:** enable virtual memory - including Win10 compressed memory - **read/write**
* **config_printf_enable:** enable various informational texts in the console window - **read/write**
* **config_printf_v:** enable verbosity level 1 - **read/write**
* **config_printf_vv:** enable verbosity level 2 - **read/write**
* **config_printf_vvv:** enable verbosity level 3 - **read/write**
* **config_process_show_terminated:** show terminated processes - **read/write**
* **config_refresh_enable:** is memory/process list refresh enabled (only applies to read/write capable memory acquisition devices) - **read**
* **config_refresh_tick_period_ms:** tick period in ms for refresh functionality - **read/write**
* **config_refresh_read:** refresh timeout for read cache - **read/write**
* **config_refresh_tlb:** refresh timeout for page table cache - **read/write**
* **config_refresh_proc_partial:** refresh timeout for process list - **read/write**
* **config_refresh_proc_total:** refresh timeout for process list - **read/write**
* **config_refresh_registry:** refresh timeout registry subsystem - on write always force refresh / clear memory - **read/write**
* **config_symbol_enable:** enable debugging symbol subsystem - **read/write**
* **config_symbolcache:** local debugging symbol cache directory - **read/write**
* **config_symbolserver:** remote symbol server - **read/write**
* **config_symbolserver_enable:** enable remote symbol server - **read/write**
* **native_max_address:** max physical address of target system/memory acquisition device - **read**
* **native_max_iosize:** max read size per pass supported by memory acquisition device - **read**
* **statistics:** various internal statistics - **read**
* **statistics_fncall:** internal function call statistics - **read**

#### Debugging symbols configuration
MemProcFS utilizes debugging symbols retrieved from .pdb files for some advanced features. By default MemProcFS will load symbols from the Microsoft Symbol Server after a user has accepted the EULA popup into a local cache directory. The local cache directory resides in the `\Symbols` sub-directory from the MemProcFS directory.

It is possible to configure non-default values of the local symbol cache directory and the symbol server by editing the files `config_symbolcache` and `config_symbolserver` in the `.status` directory. Valid non-default changes to these files will be persisted under the registry key `HKCU\Software\UlfFrisk\MemProcFS\` in the per-user registry hive.

It is possible to permanently disable symbols or the symbol server by DWORD values named `SymbolEnable` and `SymbolServerEnable` consisting of the value 0 under the above registry key. It is also possible to disable the symbol server at startup with the `-symbolserverdisable` startup option.

### Example

The example show the status directory and its contents. The statistics file content is generated from various statistics - such as internal cache hits/misses. It is also possible to check and alter various settings. The example shows enabling verbosity by editing the file _config_printf_enable_ and looking at the maximum physical address of the target system.

[[resources/root_status.png]]

### For Developers
The _.status_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_status.c_ in the _vmm_ project. In addition of being responsible for global status and configuration settings it's responsible for per-process status and configuration settings.