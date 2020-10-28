## The `sysinfo/services` directory

The directory _sysinfo/services_ exists as a sub-directory to the file system root.

The directory and its sub-directories contains information about services extracted from the service control manager (SCM).

The files in the **sysinfo/proc** directory are listed in the table below:
| File                       | Description                                               |
| -------------------------- | --------------------------------------------------------- |
| __services.txt__           | Summary inforamtion about all services listed by ordinal. |
| by-id/[id]/__svcinfo.txt__ | Detailed information about each service.                  |

Files in the _sysinfo/services_ directory and sub-directories are read-only.

### File: services.txt

The file _services.txt_ contains summary information about the services. The meaning of the different columns are as follows:

```
#       PID START_TP     STATE      TYPE TYPE    RECORD_ADDR  NAME / DISPLAYNAME          :: PATH [USERNAME]
=================================================================================================================================
0001      0 DEMAND_START STOPPED    DRV  KERNEL  02ac1020da90 1394ohci                                                     ::
...
0049      0 DEMAND_START STOPPED    PROC SHR     02ac1021ec70 BDESVC                                                       ::                                                                                                  
0050      0 SYSTEM_START RUNNING    DRV  KERNEL  02ac102319c0 Beep                                                         :: \Driver\Beep                                                                                     
0051   2656 AUTO_START   RUNNING    PROC SHR     02ac10233780 BFE / Base Filtering Engine                                  :: C:\Windows\system32\svchost.exe -k LocalServiceNoNetworkFirewall -p :: NT AUTHORITY\LocalService 
0052      0 AUTO_START   RUNNING    DRV  FS      02ac10231af0 bindflt / Windows Bind Filter Driver                         :: \FileSystem\bindflt                                                                              
0053   7120 AUTO_START   RUNNING    PROC OWN|SHR 02ac10233040 BITS / Background Intelligent Transfer Service               :: C:\Windows\system32\svchost.exe -k netsvcs -p :: SYSTEM
0054      0 DEMAND_START STOPPED    PROC SHR     02ac10233cf0 BluetoothUserService                                         ::                                                                                                  
0055      0 DEMAND_START RUNNING    DRV  FS      02ac10231c20 bowser / Browser                                             :: \FileSystem\bowser                                                                               
0056    776 AUTO_START   RUNNING    PROC SHR     02ac10233210 BrokerInfrastructure / Background Tasks Infrastructure Service :: C:\Windows\system32\svchost.exe -k DcomLaunch -p :: SYSTEM
...
0627   2336 AUTO_START   RUNNING    PROC OWN|SHR 02ac1070edd0 WpnUserService_15af4                                         :: C:\Windows\system32\svchost.exe -k UnistackSvcGroup :: User
```

### File: by-id/[id]/svcinfo.txt

The files svcinfo.txt_ contains detailed information about each service as shown below:

```
Ordinal:          56
Service Name:     BrokerInfrastructure
Display Name:     Background Tasks Infrastructure Service
Record Address:   0x02ac10233210
Service Type:     SERVICE_AUTO_START (0x2)
Service State:    SERVICE_RUNNING (0x4)
Service Type:     SERVICE_WIN32_SHARE_PROCESS (0x20)
Process ID (PID): 776
Path:             C:\Windows\system32\svchost.exe -k DcomLaunch -p
User Type:        DcomLaunch
User Account:     SYSTEM
```

### Example

The example shows the _sysinfo/services_ directory with the summary information and detailed information about one service.

[[resources/root_sysinfo_services.png]]

### For Developers
The _sysinfo/services_ sub-directory is implemented as a built-in native C-code plugin. The plugin source is located in the file _m_sysinfo_services.c_ in the vmm project.
