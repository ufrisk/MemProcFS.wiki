## The `registry` directory

The directory _registry_ exists as a sub-directory to the file system root.

The directory contains artifacts related to the Windows Registry. Currently only hive files are listed in the _registry/hive_files/_ sub-directory. Hive files are reconstructed from memory fragments with a best-effort algorithm. Hive files may be partially corrupt due to unavailable paged-out memory pages being zero-padded. Individual registry keys and their values are not shown in the registry module at this moment.

Files in the **registry/hive_files/** sub-directories are writable if a write-capable memory acquisition device is used.

### Example

The example shows the **registry/hive_files/** directory and its contents in the form of enumerated registry hive files.

[[resources/registry_hive_file.png]]

### For Developers
The _registry_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_registry.c_ in the _vmm_ project.
