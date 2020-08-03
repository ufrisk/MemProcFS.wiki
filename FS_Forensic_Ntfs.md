## The `forensic/ntfs` directory

The directory _forensic/ntfs_ exists as a sub-directory to the file system root.

The directory is hidden by default. It will appear once forensic mode has been started and processing is completed.

The directory contains a best-efford reconstructed file system reconstructed from NTFS MFT entries located in physical memory. If the files are small enough contents may reside within the NTFS MFT and may be recoverable by opening the file.

The file _ntfs_files.txt_ contains a complete record of the recovered NTFS MFT enties and their path. It's also possible to view the recovered files by clicking around in the sub-folders. Please note that the reconstruction is a best-efford reconstruction and may contain errors as well as missing files and folders.

The file _ntfs_files.txt_ have the following format:
```
     #  PHYS_ADDR RECID TIME_CREATE               TIME_MODIFY            SIZE AVAIL DIR PATH   
====== ========= ===== ================================================= ==== ===== === ============      
 21348 4273f4000 1e3d4 2018-10-11 13:50:41 UTC : 2019-03-29 15:37:47 UTC    0     0 D   \1\.\Windows\Prefetch
 21349  5c916800 5bf76 2019-03-29 14:43:19 UTC : 2019-03-29 14:43:19 UTC    0     0     \1\.\Windows\Prefetch\WMIADAP.EXE-F8DFDFA2.pf
 2134a  411e0400  1cf5 2019-03-29 10:08:11 UTC : 2019-03-29 15:25:48 UTC    0     0     \1\.\Windows\Prefetch\SVCHOST.EXE-F78C68D4.pf
...
 3ddae 1e9966000 128a4 2019-01-16 13:43:50 UTC : 2019-01-16 13:43:50 UTC  15b   15b     \u0\AckPacket.java
 3ddaf 1e9966400 128a5 2019-01-16 13:43:50 UTC : 2019-01-16 13:43:50 UTC    0     0 D   \u0\csi
 3ddb0 1e9966800 128a6 2019-01-16 13:43:50 UTC : 2019-01-16 13:43:50 UTC  103   103     \u0\csi\InactivePacket.java
```

Files in the _forensic/ntfs_ directory and its sub-directories are read-only.

### Example

The example shows browsing of the user desktop folder, as well as listings of the files in the file _ntfs_files.txt_.

[[resources/root_forensic_ntfs.png]]

### For Developers
The _forensic/ntfs_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_fc_ntfs.c_ in the vmm project.
