## The `sysinfo/certificates` directory

The directory _sysinfo/certificates_ exists as a sub-directory to the file system root.

The directory contains process related information in a convenient tree format.

The files in the **sysinfo/certificates** directory are listed in the table below:
| File                           | Description                                               |
| ------------------------------ | --------------------------------------------------------- |
| certificates/certificates.txt  | certificate information for all located certificates.     |
| certificates/[user]/*.cer      | certificate files.                                        |

Files in the _sysinfo/certificates_ directory are read-only.


### Example

The example shows the Local Machine certificate store inside the _sysinfo/cert_ directory, a certificate and the file certificates.txt which contain a summary of all certificates successfully enumerated.

[[resources/root_sysinfo_certificates.png]]

### For Developers
The _sysinfo/certificates_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_sysinfo_cert.c_ in the vmm project.
