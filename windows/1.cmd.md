
# Windows CMD Commands – Complete Notes

**Topics:** Windows CMD | IT Support | Networking | System Administration | SOC Analyst  
**Level:** Beginner to Intermediate

---

# 1. Basic CMD Commands

| Command | Description | Example |
|---|---|---|
| `cls` | Clear the CMD screen | `cls` |
| `dir` | List files and folders | `dir` |
| `cd` | Change directory | `cd C:\Users` |
| `cd ..` | Move one directory back | `cd ..` |
| `cd \` | Go to root directory | `cd \` |
| `mkdir` | Create a new directory | `mkdir Cybersecurity` |
| `rmdir` | Remove an empty directory | `rmdir Test` |
| `del` | Delete a file | `del test.txt` |
| `copy` | Copy files | `copy a.txt D:\Backup` |
| `move` | Move files | `move a.txt D:\Backup` |
| `ren` | Rename a file | `ren old.txt new.txt` |
| `type` | Display file contents | `type notes.txt` |
| `echo` | Display text or write to a file | `echo Hello` |
| `tree` | Display folder structure | `tree /f` |
| `help` | Display available commands | `help` |
| `exit` | Close CMD | `exit` |

# 2. System Information Commands

| Command | Description |
|---|---|
| `systeminfo` | Displays detailed Windows system information |
| `hostname` | Displays computer name |
| `whoami` | Displays current logged-in user |
| `whoami /all` | Displays user, groups and privileges |
| `ver` | Displays Windows version |
| `winver` | Opens Windows version information |
| `set` | Displays environment variables |
| `echo %USERNAME%` | Displays current username |
| `echo %COMPUTERNAME%` | Displays computer name |
| `echo %USERPROFILE%` | Displays user profile path |
| `date /t` | Displays current date |
| `time /t` | Displays current time |

# 3. User and Account Management

| Command | Description | Example |
|---|---|---|
| `net user` | Lists local user accounts | `net user` |
| `net user username` | Displays account information | `net user administrator` |
| `net user username /active:yes` | Enables an account | `net user test /active:yes` |
| `net user username /active:no` | Disables an account | `net user test /active:no` |
| `net localgroup` | Lists local groups | `net localgroup` |
| `net localgroup administrators` | Lists local administrators | `net localgroup administrators` |
| `whoami /groups` | Displays current user's group membership | `whoami /groups` |
| `query user` | Displays logged-in user sessions | `query user` |

**Security Note:** Account enable/disable commands require appropriate privileges. Use them only on systems you administer.

# 4. Networking Commands

| Command | Description | Example |
|---|---|---|
| `ipconfig` | Displays IP configuration | `ipconfig` |
| `ipconfig /all` | Displays detailed network configuration | `ipconfig /all` |
| `ipconfig /release` | Releases DHCP IP address | `ipconfig /release` |
| `ipconfig /renew` | Requests a new DHCP IP address | `ipconfig /renew` |
| `ipconfig /flushdns` | Clears DNS resolver cache | `ipconfig /flushdns` |
| `ipconfig /displaydns` | Displays DNS cache | `ipconfig /displaydns` |
| `ping` | Tests network connectivity | `ping 8.8.8.8` |
| `ping -t` | Continuously sends ping requests | `ping -t 8.8.8.8` |
| `tracert` | Traces network route | `tracert google.com` |
| `pathping` | Analyzes route and packet loss | `pathping google.com` |
| `nslookup` | Queries DNS records | `nslookup google.com` |
| `arp -a` | Displays ARP cache | `arp -a` |
| `route print` | Displays routing table | `route print` |
| `getmac` | Displays MAC addresses | `getmac /v` |
| `netstat -ano` | Displays connections and process IDs | `netstat -ano` |
| `netstat -r` | Displays routing table | `netstat -r` |
| `netsh interface show interface` | Displays network interfaces | Same |
| `netsh wlan show profiles` | Displays saved Wi-Fi profiles | Same |
| `netsh wlan show interfaces` | Displays wireless interface details | Same |

# 5. Network Troubleshooting

### Check IP Configuration
```cmd
ipconfig /all
```

### Test Internet Connectivity
```cmd
ping 8.8.8.8
```

### Test DNS Resolution
```cmd
nslookup google.com
```

### Trace Network Route
```cmd
tracert google.com
```

### Clear DNS Cache
```cmd
ipconfig /flushdns
```

### Check Active Connections
```cmd
netstat -ano
```

### Find a Process Using a Port
```cmd
netstat -ano | findstr :443
```

# 6. Process and Task Management

| Command | Description |
|---|---|
| `tasklist` | Displays running processes |
| `tasklist /v` | Displays detailed process information |
| `tasklist /svc` | Displays services associated with processes |
| `taskkill /PID 1234 /F` | Forcefully terminates a process by PID |
| `taskkill /IM notepad.exe /F` | Terminates Notepad |
| `start notepad` | Starts Notepad |
| `where notepad` | Finds the executable location |
| `wmic process list brief` | Legacy process listing command |

**Example:**
```cmd
tasklist
tasklist | findstr chrome
taskkill /PID 1234 /F
```

# 7. Windows Services Management

| Command | Description |
|---|---|
| `sc query` | Lists service information |
| `sc query type= service state= all` | Lists all services |
| `sc query Spooler` | Checks Print Spooler service |
| `sc qc Spooler` | Displays service configuration |
| `net start` | Lists running services |
| `net start Spooler` | Starts a service |
| `net stop Spooler` | Stops a service |

**Note:** Starting or stopping services may require Administrator privileges.

# 8. Disk and Storage Management

| Command | Description |
|---|---|
| `diskpart` | Opens DiskPart utility |
| `list disk` | Lists disks inside DiskPart |
| `list volume` | Lists volumes inside DiskPart |
| `chkdsk` | Checks a disk for errors |
| `chkdsk C: /f` | Fixes filesystem errors |
| `chkdsk C: /r` | Checks for bad sectors and attempts recovery |
| `vol` | Displays volume label and serial number |
| `fsutil volume diskfree C:` | Displays available disk space |
| `defrag C: /A` | Analyzes fragmentation |

**Warning:** DiskPart commands can modify or erase storage. Verify the selected disk before making changes.

# 9. Windows Security and SOC Commands

| Command | Description |
|---|---|
| `whoami /all` | Checks current user privileges |
| `net user` | Lists local accounts |
| `net localgroup administrators` | Checks local administrator membership |
| `netstat -ano` | Investigates network connections |
| `arp -a` | Checks ARP cache |
| `tasklist /v` | Investigates running processes |
| `sc query` | Checks Windows services |
| `schtasks /query /fo LIST /v` | Lists scheduled tasks |
| `wevtutil el` | Lists Windows Event Logs |
| `wevtutil qe Security /c:10 /rd:true /f:text` | Reads latest 10 Security log events |
| `wevtutil qe System /c:10 /rd:true /f:text` | Reads latest 10 System log events |
| `auditpol /get /category:*` | Displays audit policy |
| `gpresult /r` | Displays applied Group Policy information |
| `gpresult /h report.html` | Generates Group Policy report |
| `cipher /c filename` | Displays file encryption information |
| `sfc /scannow` | Checks and repairs protected system files |

# 10. Windows Event Log Commands

### List Available Event Logs
```cmd
wevtutil el
```

### Check Latest Security Events
```cmd
wevtutil qe Security /c:10 /rd:true /f:text
```

### Check Latest System Events
```cmd
wevtutil qe System /c:10 /rd:true /f:text
```

### Search for Failed Login Event ID 4625
```cmd
wevtutil qe Security /q:"*[System[(EventID=4625)]]" /c:10 /rd:true /f:text
```

### Search for Successful Login Event ID 4624
```cmd
wevtutil qe Security /q:"*[System[(EventID=4624)]]" /c:10 /rd:true /f:text
```

**Important Windows Event IDs for SOC:**

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4688 | Process creation |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4732 | Member added to a security-enabled local group |
| 4740 | User account locked out |

# 11. File Search and Text Filtering

| Command | Description | Example |
|---|---|---|
| `find` | Searches for text in files | `find "error" log.txt` |
| `findstr` | Searches text using patterns | `findstr "failed" log.txt` |
| `findstr /i` | Case-insensitive search | `findstr /i "error" log.txt` |
| `findstr /s` | Searches subdirectories | `findstr /s "password" *.txt` |
| `where` | Locates files/executables | `where python` |
| `more` | Displays output page by page | `type log.txt \| more` |
| `sort` | Sorts text lines | `sort log.txt` |
| `fc` | Compares two files | `fc file1.txt file2.txt` |

# 12. System Repair and Troubleshooting

| Command | Description |
|---|---|
| `sfc /scannow` | Scans and repairs protected system files |
| `DISM /Online /Cleanup-Image /CheckHealth` | Checks component store health |
| `DISM /Online /Cleanup-Image /ScanHealth` | Scans component store |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repairs component store |
| `chkdsk C: /f` | Checks and fixes disk errors |
| `powercfg /batteryreport` | Generates battery health report |
| `powercfg /energy` | Analyzes power efficiency |
| `gpupdate /force` | Refreshes Group Policy |
| `gpresult /r` | Displays applied policies |

# 13. Firewall Commands

### Check Firewall Profiles
```cmd
netsh advfirewall show allprofiles
```

### Display Firewall Rules
```cmd
netsh advfirewall firewall show rule name=all
```

### Check Firewall State
```cmd
netsh advfirewall show currentprofile
```

### Display Windows Defender Status (PowerShell)
```powershell
Get-MpComputerStatus
```

# 14. Useful CMD Operators

| Operator | Purpose | Example |
|---|---|---|
| `&` | Runs multiple commands | `ipconfig & hostname` |
| `&&` | Runs next command if previous succeeds | `mkdir Test && cd Test` |
| `||` | Runs next command if previous fails | `dir Missing || echo Failed` |
| `|` | Sends output to another command | `tasklist \| findstr chrome` |
| `>` | Redirects output to a file (overwrite) | `ipconfig > output.txt` |
| `>>` | Appends output to a file | `ipconfig >> output.txt` |
| `<` | Takes input from a file | `sort < names.txt` |

# 15. Important Commands for SOC Analyst L1

These commands are especially useful during initial endpoint investigation.

### 1. Identify Current User
```cmd
whoami
whoami /all
```

### 2. Identify Computer
```cmd
hostname
systeminfo
```

### 3. Check Network Configuration
```cmd
ipconfig /all
```

### 4. Identify Active Connections
```cmd
netstat -ano
```

### 5. Identify Suspicious Processes
```cmd
tasklist /v
```

### 6. Map PID to Process
```cmd
tasklist /FI "PID eq 1234"
```

### 7. Check Running Services
```cmd
sc query
```

### 8. Check Scheduled Tasks
```cmd
schtasks /query /fo LIST /v
```

### 9. Check Logged-in Users
```cmd
query user
```

### 10. Investigate Failed Logins
```cmd
wevtutil qe Security /q:"*[System[(EventID=4625)]]" /c:20 /rd:true /f:text
```

---

# 16. Quick Interview Questions

**Q1. What is the difference between ipconfig and ipconfig /all?**

`ipconfig` displays basic IP configuration, whereas `ipconfig /all` displays detailed information such as MAC address, DNS servers, DHCP status and more.

**Q2. What is the purpose of netstat -ano?**

It displays active network connections, listening ports, protocol information and associated Process IDs.

**Q3. What is the purpose of tasklist?**

It displays currently running processes on a Windows system.

**Q4. What is the purpose of whoami /all?**

It displays the current user's identity, group memberships, privileges and security information.

**Q5. How do you check failed login attempts using CMD?**

Use `wevtutil` to query the Security event log for Event ID 4625.

**Q6. What is the difference between ping and tracert?**

`ping` tests connectivity to a destination, whereas `tracert` identifies the network hops taken to reach it.

**Q7. What is the purpose of nslookup?**

It is used to query DNS servers and troubleshoot domain name resolution.

---

# 17. Important Notes

- Run CMD as Administrator when elevated privileges are required.
- Understand a command before executing it.
- Do not terminate unknown processes without investigation.
- Do not disable security controls without authorization.
- Event log access depends on permissions and audit configuration.
- WMIC is deprecated; prefer PowerShell CIM commands for modern administration.
- Commands and available options may vary between Windows versions.

**Practice:** Use these commands in your own Windows lab and document the output for learning.
