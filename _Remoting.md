# MemProcFS Remoting

MemProcFS Remoting allows for extremely efficient remote memory analysis and forensics over the network!

Open source memory forensics at scale in corporate active-directory settings are now a real possibility!

MemProcFS Remoting can be run in two different modes:
1. **Remote File System Mode** in which all memory analysis takes place on the remote target with a memory bandwith of GigaBytes/Second and only file system accesses are sent over the network. This is the recommended way to run MemProcFS Remoting.
2. **Local File System Mode** in which memory is pulled from the remote system over the network to the local system which performs all analysis. This is more network intense than the Remote File System Mode. This mode is limited by the network capacity.

MemProcFS Remoting is dependent on the [LeechAgent service](https://github.com/ufrisk/LeechCore-dev/wiki/LeechAgent) being installed on the remote computer. If both the local and remote computer are part of the same Active Directory Domain and some minimal firewall openings (SMB - `tcp/445`) is open it's possible to remotely install the LeechAgent as a service on the remote computer. Once the LeechAgent service is installed it's possible to use it for MemProcFS remoting. For information about how to install LeechAgent see the [LeechAgent Install Wiki](https://github.com/ufrisk/LeechCore-dev/wiki/LeechAgent_Install)

The user connecting must be an Administrator on the remote computer and run MemProcFS from an elevated command prompt locally.


### Example: Install LeechAgent on a remote computer and perform MemProcFS forensics at GigaBytes/Second:
1. Prerequisites
 * The local user is an administrator on the remote computer.
 * The local user have network access to the remote computer C$ drive over SMB - `tcp/445`
2. LeechAgent zip is downloaded from the [LeechCore releases](https://github.com/ufrisk/LeechCore/releases/latest/) section and unzipped.
3. Install LeechAgent as a service on the remote computer: `leechagent.exe -remoteinstall infectedcomputer.evilcorp.evil`. In this example the remote computer is named infectedcomputer and is part of the evilcorp.evil domain.
4. Connect with MemProcFS performing remote memory forensics utilizing the WinPMEM driver accessing memory at GBs/s. Connect over SMB named pipe `tcp/445`. Perform mutual authentication verifying the remote computers computer account (LeechAgent service is running as SYSTEM on the remote computer) using Kerberos.<br/> `memprocfs.exe -device pmem -remote smb://infectedcompute$@evilcorp.evil:infectedcomputer.evilcorp.evil -remotefs -forensic 1`

[[resources/memprocfs_remoting.png]]



### Example: Connect to a non-domain joined computer using NTLM
1. Prerequisites
 * The remote computer allows connections to SMB - `tcp/445`.
 * LeechAgent is already installed as a service (running as SYSTEM).
2. Connect with MemProcFS performing remote memory forensics utilizing the WinPMEM driver accessing memory at GBs/s. Connect over SMB named pipe `tcp/445`. Use NTLM and ask for credentials for remote local administrator account.<br/> `memprocfs.exe -device pmem -remote smb://ntlm:remotecomputer:logon -remotefs -forensic 1`
