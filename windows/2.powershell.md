
# Windows PowerShell Commands – Complete Notes

**Topics:** PowerShell | Windows Administration | Networking | SOC | Cybersecurity  
**Level:** Beginner to Advanced

---

# 1. Basic PowerShell Commands

| Command | Description | Example |
|---|---|---|
| `Get-Help` | Displays command help | `Get-Help Get-Process` |
| `Get-Command` | Lists available commands | `Get-Command` |
| `Get-Command *network*` | Searches network-related commands | Same |
| `Get-Alias` | Lists command aliases | `Get-Alias` |
| `Clear-Host` | Clears PowerShell screen | `Clear-Host` |
| `Get-History` | Displays command history | `Get-History` |
| `Invoke-History` | Executes a previous command | `Invoke-History 1` |
| `Get-Location` | Displays current directory | `Get-Location` |
| `Set-Location` | Changes directory | `Set-Location C:\Windows` |
| `Push-Location` | Saves current location and changes directory | `Push-Location C:\Temp` |
| `Pop-Location` | Returns to saved location | `Pop-Location` |
| `Get-Date` | Displays current date and time | `Get-Date` |
| `Get-Random` | Generates a random value | `Get-Random` |
| `Exit` | Closes PowerShell | `Exit` |

# 2. File and Folder Management

| Command | Description | Example |
|---|---|---|
| `Get-ChildItem` | Lists files and folders | `Get-ChildItem` |
| `Get-ChildItem -Force` | Displays hidden items too | Same |
| `Get-ChildItem -Recurse` | Lists items recursively | Same |
| `New-Item` | Creates file or folder | `New-Item Test -ItemType Directory` |
| `Remove-Item` | Deletes files or folders | `Remove-Item test.txt` |
| `Copy-Item` | Copies files or folders | `Copy-Item a.txt D:\Backup` |
| `Move-Item` | Moves files or folders | `Move-Item a.txt D:\Backup` |
| `Rename-Item` | Renames a file | `Rename-Item old.txt new.txt` |
| `Get-Content` | Reads file contents | `Get-Content log.txt` |
| `Set-Content` | Creates or overwrites file content | `Set-Content test.txt "Hello"` |
| `Add-Content` | Appends content to a file | `Add-Content test.txt "New Line"` |
| `Clear-Content` | Clears file contents | `Clear-Content test.txt` |
| `Test-Path` | Checks whether a path exists | `Test-Path C:\Windows` |
| `Get-Item` | Gets information about an item | `Get-Item C:\Windows` |
| `Resolve-Path` | Resolves a path | `Resolve-Path .\test.txt` |

### Practical Examples

```powershell
# List all files
Get-ChildItem

# Show hidden files
Get-ChildItem -Force

# Search for .log files recursively
Get-ChildItem C:\Logs -Filter *.log -Recurse

# Create a folder
New-Item -Path C:\ -Name Cybersecurity -ItemType Directory

# Read a log file
Get-Content C:\Logs\security.log

# Search text inside a file
Select-String -Path C:\Logs\security.log -Pattern "failed"
```

# 3. System Information Commands

| Command | Description |
|---|---|
| `Get-ComputerInfo` | Displays detailed system information |
| `hostname` | Displays computer name |
| `$env:COMPUTERNAME` | Displays computer name |
| `$env:USERNAME` | Displays current username |
| `$env:USERPROFILE` | Displays user profile path |
| `Get-CimInstance Win32_OperatingSystem` | Displays OS information |
| `Get-CimInstance Win32_ComputerSystem` | Displays computer and domain information |
| `Get-CimInstance Win32_BIOS` | Displays BIOS information |
| `Get-CimInstance Win32_Processor` | Displays CPU information |
| `Get-CimInstance Win32_PhysicalMemory` | Displays RAM information |
| `Get-CimInstance Win32_LogicalDisk` | Displays disk information |
| `Get-Uptime` | Displays system uptime, where supported |
| `whoami` | Displays current user identity |

### Examples

```powershell
Get-ComputerInfo

Get-CimInstance Win32_OperatingSystem

Get-CimInstance Win32_ComputerSystem

Get-CimInstance Win32_Processor
```

# 4. User and Account Management

| Command | Description |
|---|---|
| `Get-LocalUser` | Lists local user accounts |
| `Get-LocalUser -Name Administrator` | Displays a specific user |
| `Get-LocalGroup` | Lists local groups |
| `Get-LocalGroupMember Administrators` | Lists local administrator group members |
| `Get-LocalGroupMember Users` | Lists local Users group members |
| `Get-ADUser` | Retrieves Active Directory user information (AD module required) |
| `Get-ADGroup` | Retrieves Active Directory groups (AD module required) |
| `Get-ADComputer` | Retrieves Active Directory computers (AD module required) |

### Examples

```powershell
# List local users
Get-LocalUser

# Check administrator group members
Get-LocalGroupMember -Group Administrators

# Check a specific user
Get-LocalUser -Name Administrator
```

### Account Management (Administrative)

```powershell
# Create a local user
New-LocalUser -Name "TestUser" -Password (Read-Host -AsSecureString "Enter Password")

# Disable a local account
Disable-LocalUser -Name "TestUser"

# Enable a local account
Enable-LocalUser -Name "TestUser"

# Remove a local account
Remove-LocalUser -Name "TestUser"
```

Use account-management commands only on systems you are authorized to administer.

# 5. Process Management

| Command | Description |
|---|---|
| `Get-Process` | Lists running processes |
| `Get-Process -Name chrome` | Finds Chrome processes |
| `Get-Process | Sort-Object CPU -Descending` | Sorts processes by CPU usage |
| `Get-Process | Sort-Object WorkingSet -Descending` | Sorts processes by memory usage |
| `Get-Process -Id 1234` | Finds process by PID |
| `Stop-Process -Id 1234` | Stops a process by PID |
| `Stop-Process -Name notepad` | Stops Notepad |
| `Start-Process notepad` | Starts Notepad |
| `Wait-Process -Name notepad` | Waits for a process to exit |
| `Get-CimInstance Win32_Process` | Retrieves process information |
| `Get-CimInstance Win32_Process -Filter "ProcessId = 1234"` | Retrieves a process by PID |

### SOC Investigation Examples

```powershell
# List running processes
Get-Process

# Find a specific process
Get-Process -Name powershell

# Display process ID and name
Get-Process | Select-Object Id, ProcessName

# Display process CPU usage
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

# Investigate process executable path and command line
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

# 6. Services Management

| Command | Description |
|---|---|
| `Get-Service` | Lists Windows services |
| `Get-Service -Name Spooler` | Checks a specific service |
| `Get-Service | Where-Object Status -eq Running` | Lists running services |
| `Get-Service | Where-Object Status -eq Stopped` | Lists stopped services |
| `Start-Service Spooler` | Starts a service |
| `Stop-Service Spooler` | Stops a service |
| `Restart-Service Spooler` | Restarts a service |
| `Set-Service` | Changes service configuration |
| `Get-CimInstance Win32_Service` | Retrieves detailed service information |

### Examples

```powershell
# List all services
Get-Service

# Check running services
Get-Service | Where-Object {$_.Status -eq "Running"}

# Check a specific service
Get-Service -Name Spooler

# Get service executable path
Get-CimInstance Win32_Service |
Select-Object Name, State, StartMode, PathName
```

# 7. Networking Commands

| Command | Description |
|---|---|
| `Get-NetIPConfiguration` | Displays IP configuration |
| `Get-NetIPAddress` | Displays IP addresses |
| `Get-NetAdapter` | Lists network adapters |
| `Get-NetAdapterStatistics` | Displays adapter statistics |
| `Get-NetRoute` | Displays routing table |
| `Get-NetNeighbor` | Displays ARP/neighbor cache |
| `Get-DnsClientServerAddress` | Displays DNS server addresses |
| `Resolve-DnsName google.com` | Resolves DNS records |
| `Test-Connection google.com` | Tests connectivity |
| `Test-NetConnection google.com -Port 443` | Tests TCP port connectivity |
| `Get-NetTCPConnection` | Displays TCP connections |
| `Get-NetUDPEndpoint` | Displays UDP endpoints |
| `Get-NetTCPConnection -State Listen` | Displays listening TCP connections |
| `Get-NetFirewallProfile` | Displays firewall profile status |

### Practical Examples

```powershell
# Check IP configuration
Get-NetIPConfiguration

# Display all IP addresses
Get-NetIPAddress

# List network adapters
Get-NetAdapter

# Check DNS records
Resolve-DnsName google.com

# Test connectivity
Test-Connection 8.8.8.8 -Count 4

# Test HTTPS connectivity
Test-NetConnection google.com -Port 443

# Display active TCP connections
Get-NetTCPConnection -State Established

# Display listening ports
Get-NetTCPConnection -State Listen
```

# 8. Network Investigation for SOC

```powershell
# List established connections
Get-NetTCPConnection -State Established

# Show connection details
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess

# Find process using a PID
Get-Process -Id 1234

# Check listening ports
Get-NetTCPConnection -State Listen |
Select-Object LocalAddress, LocalPort, OwningProcess

# Find process associated with a remote connection
$connection = Get-NetTCPConnection -State Established
$connection | ForEach-Object {
    Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue |
    Select-Object Id, ProcessName
}
```

# 9. Windows Event Logs – SOC Analyst

| Command | Description |
|---|---|
| `Get-WinEvent -ListLog *` | Lists available event logs |
| `Get-WinEvent -LogName Security -MaxEvents 10` | Reads latest Security events |
| `Get-WinEvent -LogName System -MaxEvents 10` | Reads latest System events |
| `Get-WinEvent -LogName Application -MaxEvents 10` | Reads latest Application events |
| `Get-EventLog -LogName Security -Newest 10` | Legacy event log query |
| `wevtutil el` | Lists event logs |
| `wevtutil qe Security /c:10 /rd:true /f:text` | Reads latest Security events |

### Search Failed Login Event ID 4625

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 20
```

### Search Successful Login Event ID 4624

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20
```

### Search Process Creation Event ID 4688

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 20
```

### Search User Account Creation Event ID 4720

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4720
} -MaxEvents 20
```

### Search Events Within a Time Range

```powershell
$start = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    StartTime = $start
} -MaxEvents 100
```

### Display Selected Event Fields

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message
```

**Important:** Security event visibility depends on audit policy, permissions and log retention.

# 10. Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logged off |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4688 | Process creation |
| 4697 | Service installed |
| 4698 | Scheduled task created |
| 4702 | Scheduled task updated |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4732 | Member added to local security group |
| 4740 | User account locked out |

# 11. Windows Firewall Commands

| Command | Description |
|---|---|
| `Get-NetFirewallProfile` | Displays firewall profiles |
| `Get-NetFirewallRule` | Lists firewall rules |
| `Get-NetFirewallRule -Enabled True` | Lists enabled firewall rules |
| `Get-NetFirewallRule -Action Block` | Lists block rules |
| `Get-NetFirewallPortFilter` | Retrieves firewall port filters |
| `Get-NetFirewallAddressFilter` | Retrieves address filters |
| `Get-NetFirewallApplicationFilter` | Retrieves application filters |
| `Get-NetFirewallProfile -PolicyStore ActiveStore` | Checks active firewall policy |

### Examples

```powershell
# Check firewall status
Get-NetFirewallProfile

# List enabled rules
Get-NetFirewallRule -Enabled True

# Find block rules
Get-NetFirewallRule -Action Block

# Check firewall profile details
Get-NetFirewallProfile |
Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

# 12. Windows Defender / Antivirus Commands

| Command | Description |
|---|---|
| `Get-MpComputerStatus` | Displays Defender status |
| `Get-MpThreat` | Lists detected threats |
| `Get-MpThreatDetection` | Displays threat detection history |
| `Get-MpPreference` | Displays Defender preferences |
| `Start-MpScan -ScanType QuickScan` | Starts quick scan |
| `Start-MpScan -ScanType FullScan` | Starts full scan |
| `Update-MpSignature` | Updates security intelligence |
| `Get-MpComputerStatus | Select AntivirusEnabled, RealTimeProtectionEnabled` | Checks protection status |

### Examples

```powershell
# Check Microsoft Defender status
Get-MpComputerStatus

# Check detected threats
Get-MpThreat

# Check detection history
Get-MpThreatDetection

# Start a quick scan
Start-MpScan -ScanType QuickScan

# Update Defender signatures
Update-MpSignature
```

# 13. Scheduled Tasks Investigation

| Command | Description |
|---|---|
| `Get-ScheduledTask` | Lists scheduled tasks |
| `Get-ScheduledTask -TaskPath \` | Lists tasks in root task path |
| `Get-ScheduledTaskInfo` | Displays task execution information |
| `Get-ScheduledTask -TaskName *Update*` | Searches tasks by name |
| `Export-ScheduledTask` | Exports task configuration |

### Examples

```powershell
# List scheduled tasks
Get-ScheduledTask

# Find tasks with suspicious names
Get-ScheduledTask | Where-Object {$_.TaskName -like "*Update*"}

# Display task details
Get-ScheduledTaskInfo -TaskName "ExampleTask" -TaskPath "\"
```

# 14. Registry Investigation

| Command | Description |
|---|---|
| `Get-ItemProperty` | Reads registry values |
| `Get-Item` | Gets registry key information |
| `Get-ChildItem` | Lists registry subkeys |
| `Test-Path` | Checks whether registry path exists |
| `Set-ItemProperty` | Changes registry values |
| `New-ItemProperty` | Creates a registry value |
| `Remove-ItemProperty` | Deletes a registry value |

### Common Persistence Locations

```powershell
# Current user Run key
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"

# Local machine Run key
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"

# Check 32-bit application Run key
Get-ItemProperty "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run"

# Check Winlogon configuration
Get-ItemProperty "HKLM:\Software\Microsoft\Windows NT\CurrentVersion\Winlogon"
```

**SOC Tip:** Unexpected startup entries can indicate persistence. Validate the executable path, digital signature, user context and creation time before deciding whether an entry is malicious.

# 15. Hashing and File Integrity

| Command | Description |
|---|---|
| `Get-FileHash` | Calculates file hash |
| `Get-FileHash -Algorithm SHA256` | Calculates SHA-256 hash |
| `Get-AuthenticodeSignature` | Checks digital signature |
| `Get-Item` | Displays file metadata |
| `Compare-Object` | Compares two sets of objects |

### Examples

```powershell
# Calculate SHA256 hash
Get-FileHash C:\Temp\sample.exe -Algorithm SHA256

# Calculate MD5 hash
Get-FileHash C:\Temp\sample.exe -Algorithm MD5

# Check digital signature
Get-AuthenticodeSignature C:\Temp\sample.exe

# Check file information
Get-Item C:\Temp\sample.exe |
Select-Object Name, Length, CreationTime, LastWriteTime
```

# 16. Log Searching and Filtering

| Command | Description |
|---|---|
| `Select-String` | Searches text in files |
| `Where-Object` | Filters objects |
| `Sort-Object` | Sorts output |
| `Select-Object` | Selects specific properties |
| `Measure-Object` | Counts or measures objects |
| `Group-Object` | Groups similar objects |
| `Format-Table` | Displays tabular output |
| `Format-List` | Displays detailed output |
| `Export-Csv` | Exports data to CSV |
| `ConvertTo-Json` | Converts objects to JSON |

### Examples

```powershell
# Search for failed login messages
Select-String -Path C:\Logs\*.log -Pattern "failed"

# Filter failed logons
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} | Where-Object {$_.TimeCreated -gt (Get-Date).AddDays(-1)}

# Sort processes by CPU usage
Get-Process | Sort-Object CPU -Descending

# Select specific fields
Get-Process | Select-Object Name, Id, CPU

# Count running processes
Get-Process | Measure-Object

# Export processes to CSV
Get-Process | Export-Csv C:\Temp\processes.csv -NoTypeInformation
```

# 17. PowerShell Execution Policy

| Command | Description |
|---|---|
| `Get-ExecutionPolicy` | Displays current execution policy |
| `Get-ExecutionPolicy -List` | Displays policy at all scopes |
| `Set-ExecutionPolicy` | Changes execution policy |
| `Get-ExecutionPolicy -Scope CurrentUser` | Checks current user's policy |

### Examples

```powershell
# Check execution policy
Get-ExecutionPolicy

# Check policies at all scopes
Get-ExecutionPolicy -List

# Check CurrentUser policy
Get-ExecutionPolicy -Scope CurrentUser
```

**Security Note:** Execution Policy is not a security boundary. Do not change it just to run an unknown script.

# 18. Remote Management

| Command | Description |
|---|---|
| `Test-WSMan` | Tests WinRM availability |
| `Enable-PSRemoting` | Configures PowerShell remoting |
| `Enter-PSSession` | Starts an interactive remote session |
| `New-PSSession` | Creates a remote session |
| `Invoke-Command` | Runs commands remotely |
| `Get-PSSession` | Lists remote sessions |
| `Remove-PSSession` | Closes remote sessions |

### Examples

```powershell
# Test remote management
Test-WSMan SERVER01

# Create remote session
$session = New-PSSession -ComputerName SERVER01

# Execute remote command
Invoke-Command -Session $session -ScriptBlock {
    hostname
    Get-Service
}

# Close remote session
Remove-PSSession $session
```

Use remote administration only with authorized access and properly configured authentication.

# 19. System Repair and Troubleshooting

| Command | Description |
|---|---|
| `sfc /scannow` | Scans protected system files |
| `DISM /Online /Cleanup-Image /CheckHealth` | Checks component store |
| `DISM /Online /Cleanup-Image /ScanHealth` | Scans component store |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repairs component store |
| `Get-PhysicalDisk` | Displays physical disks |
| `Get-Volume` | Displays volumes |
| `Get-Disk` | Displays disk information |
| `Get-PSDrive` | Displays PowerShell drives |
| `Get-CimInstance Win32_Battery` | Displays battery information |

# 20. Useful PowerShell Operators

| Operator | Purpose | Example |
|---|---|---|
| `|` | Pipeline | `Get-Process \| Sort-Object CPU` |
| `>` | Redirect output | `Get-Process > process.txt` |
| `>>` | Append output | `Get-Process >> process.txt` |
| `-eq` | Equal | `$a -eq 10` |
| `-ne` | Not equal | `$a -ne 10` |
| `-gt` | Greater than | `$a -gt 10` |
| `-lt` | Less than | `$a -lt 10` |
| `-like` | Wildcard matching | `$name -like "*admin*"` |
| `-match` | Regular expression match | `$name -match "admin"` |
| `-contains` | Collection membership | `$users -contains "admin"` |
| `-and` | Logical AND | `$a -gt 5 -and $a -lt 20` |
| `-or` | Logical OR | `$a -eq 5 -or $a -eq 10` |
| `$_` | Current pipeline object | `Where-Object {$_.Status -eq "Running"}` |

# 21. PowerShell Variables and Scripting Basics

### Create Variables

```powershell
$name = "Vikram"
$age = 25
$computer = $env:COMPUTERNAME

Write-Output $name
Write-Output $computer
```

### Conditional Statement

```powershell
$number = 10

if ($number -gt 5) {
    Write-Output "Number is greater than 5"
}
else {
    Write-Output "Number is 5 or less"
}
```

### For Loop

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Output $i
}
```

### Foreach Loop

```powershell
Get-Process | ForEach-Object {
    Write-Output $_.ProcessName
}
```

### Function

```powershell
function Get-ComputerName {
    hostname
}

Get-ComputerName
```

# 22. PowerShell History

```powershell
# View current session history
Get-History

# Get the last 10 commands
Get-History -Count 10

# Find PowerShell history file
$historyPath = (Get-PSReadLineOption).HistorySavePath

# Display saved history
Get-Content $historyPath
```

Default PSReadLine history path is generally under:

`%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`

History may contain sensitive commands or accidentally exposed credentials. Handle it carefully during investigations.

# 23. Top 20 PowerShell Commands for SOC Analyst L1

| Priority | Command | Purpose |
|---|---|---|
| 1 | `Get-Process` | Process investigation |
| 2 | `Get-Service` | Service investigation |
| 3 | `Get-NetTCPConnection` | Network connection investigation |
| 4 | `Get-NetIPConfiguration` | IP configuration |
| 5 | `Get-NetAdapter` | Network adapter details |
| 6 | `Get-WinEvent` | Windows event investigation |
| 7 | `Get-LocalUser` | Local account investigation |
| 8 | `Get-LocalGroupMember` | Group membership investigation |
| 9 | `Get-ScheduledTask` | Persistence investigation |
| 10 | `Get-ItemProperty` | Registry investigation |
| 11 | `Get-FileHash` | File hash calculation |
| 12 | `Get-AuthenticodeSignature` | File signature verification |
| 13 | `Get-MpThreatDetection` | Defender threat history |
| 14 | `Get-MpComputerStatus` | Defender status |
| 15 | `Get-NetFirewallProfile` | Firewall status |
| 16 | `Get-CimInstance Win32_Process` | Process details |
| 17 | `Select-String` | Log searching |
| 18 | `Get-Content` | Read log files |
| 19 | `Get-ComputerInfo` | System information |
| 20 | `Get-History` | Command history |

# 24. PowerShell vs CMD

| Feature | CMD | PowerShell |
|---|---|---|
| Environment | Traditional command interpreter | Task automation and scripting shell |
| Output | Mostly text | Structured .NET objects |
| Process command | `tasklist` | `Get-Process` |
| Service command | `sc query` | `Get-Service` |
| Network command | `ipconfig` | `Get-NetIPConfiguration` |
| Event logs | `wevtutil` | `Get-WinEvent` |
| File listing | `dir` | `Get-ChildItem` |
| Filtering | `findstr` | `Where-Object`, `Select-String` |
| Automation | Batch scripts | PowerShell scripts |

# 25. Important Interview Questions

**Q1. What is PowerShell?**

PowerShell is a command-line shell and scripting language developed by Microsoft. It is used for system administration, automation, configuration management and security investigation.

**Q2. What is the difference between CMD and PowerShell?**

CMD is a traditional command interpreter that primarily works with text output. PowerShell works with structured objects and supports advanced scripting and automation.

**Q3. What is Get-Process?**

It retrieves information about running processes on a Windows system.

**Q4. What is Get-WinEvent?**

It retrieves events from Windows Event Logs and helps investigate authentication, process creation and system activities.

**Q5. What is Get-NetTCPConnection?**

It displays TCP connection information, including local and remote addresses, ports, connection state and owning process ID.

**Q6. What is the PowerShell pipeline?**

The pipeline (`|`) passes output objects from one command to another command for further processing.

**Q7. What is Get-ExecutionPolicy?**

It displays the PowerShell script execution policy configured on the system.

**Q8. How do you calculate a file's SHA256 hash?**

Use:

`Get-FileHash filename.exe -Algorithm SHA256`

**Q9. How do you investigate failed login attempts?**

Use Get-WinEvent to filter the Security log for Event ID 4625.

**Q10. How do you check Microsoft Defender status?**

Use `Get-MpComputerStatus`.

---

# 26. Important Practice Notes

- Practice commands on your own Windows lab.
- Run administrative commands only when required.
- Do not blindly execute scripts from unknown sources.
- Investigate process paths, command lines, parent processes and signatures.
- Correlate Event IDs with timestamps and user accounts.
- Learn PowerShell pipelines, filtering and object properties.
- Prefer `Get-CimInstance` over deprecated WMIC commands.
- Some commands require Administrator privileges or additional Windows modules.
- Active Directory commands require the ActiveDirectory PowerShell module.

**Keep Learning, Keep Practicing, and Stay Ethical.**
