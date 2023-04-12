## The `forensic/yara` directory

The directory _forensic/yara_ exists as a sub-directory to the file system root.

The directory is hidden by default. It will appear once forensic mode has been started and processing is completed.

The directory contains results of a forensic yara scan of process address spaces.

Please find a description of the files below:

| File                      | Description                                   |
| ------------------------- | --------------------------------------------- |
| XXXX.csv                  | Kernel drivers.                               |
| XXXX.csv                  | Handles related to all processes.             |



### Example

The example shows looking at XXXXXX.

[[resources/root_forensic_yara.png]]



### For Developers
The _forensic/yara_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _modules/m_fc_yara.c_ in the vmm project.
