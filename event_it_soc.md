
# Bonus: Important Event IDs – Quick Revision Sheet

You can use this sheet as a quick revision reference for important Windows Security, Sysmon, and PowerShell Event IDs from a SOC Analyst's perspective.

## 1. Windows Security Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **4624** | Successful Login | Generated when a user successfully logs into a Windows system. Analysts can investigate the username, source IP, Logon Type, and Logon ID. |
| **4625** | Failed Login | Generated when a login attempt fails. Multiple failed attempts may indicate brute-force attacks or password guessing. |
| **4634** | Logoff | Generated when a user's logon session is terminated. It helps track when a user session ends. |
| **4647** | User-Initiated Logoff | Generated when a user initiates the logoff process. It helps identify user-initiated session termination. |
| **4720** | User Created | Generated when a new user account is created in Windows or Active Directory. Unauthorized account creation may indicate suspicious activity. |
| **4722** | User Enabled | Generated when a previously disabled user account is enabled. Analysts should verify whether the account was enabled for a legitimate reason. |
| **4724** | Password Reset Attempt | Generated when an attempt is made to reset an account's password. It helps investigate potentially unauthorized password reset activity. |
| **4725** | User Disabled | Generated when a user account is disabled. Unexpected account disabling may indicate suspicious administrative activity. |
| **4726** | User Deleted | Generated when a user account is deleted from Windows or Active Directory. It helps identify unauthorized account deletion. |
| **4732** | Added to Local Security Group | Generated when a user or group is added to a local security-enabled group. Unexpected additions to the Administrators group may indicate privilege escalation. |

## 2. Sysmon Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1** | Process Creation | Generated when a new process is created. It provides details such as Process ID, Parent Process ID, Command Line, and executable information. |
| **3** | Network Connection | Generated when a process establishes a network connection. Analysts can investigate source IP, destination IP, ports, and the associated process. |
| **11** | File Creation | Generated when a file is created on the system. It helps detect suspicious file creation, malware downloads, and dropped payloads. |
| **23** | File Delete + Archive | Generated when a file is deleted. Sysmon can preserve a copy of the deleted file in its configured archive directory. |
| **26** | File Delete Detected | Generated when a file deletion is detected. It records the deletion activity without archiving the deleted file. |

### Important Difference: Event ID 23 vs. Event ID 26

- **Event ID 23:** Records file deletion and can archive the deleted file.
- **Event ID 26:** Records file deletion activity without archiving the deleted file.

## 3. PowerShell Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **400** | Engine Started | Generated when the PowerShell engine starts. It helps identify the beginning of a PowerShell session. |
| **403** | Engine Stopped | Generated when the PowerShell engine stops. It helps track the termination of a PowerShell session. |
| **4103** | Module Logging | Records PowerShell module pipeline execution details when Module Logging is enabled. It helps investigate executed commands and module activities. |
| **4104** | Script Block Logging | Records the content of PowerShell script blocks when Script Block Logging is enabled. Analysts can investigate suspicious commands, encoded PowerShell, and potentially malicious scripts. |

## 4. SOC Analyst – Quick Revision: What to Investigate?

| Suspicious Activity | Important Event IDs |
|---|---|
| Brute-Force Attack | 4625 |
| Successful Login Investigation | 4624 |
| Logoff Activity | 4634, 4647 |
| Unauthorized Account Creation | 4720 |
| Account Re-enablement | 4722 |
| Suspicious Password Reset | 4724 |
| Account Disabling | 4725 |
| Account Deletion | 4726 |
| Privilege Escalation Investigation | 4732 |
| Suspicious Process Execution | Sysmon 1 |
| Suspicious Network Connection | Sysmon 3 |
| Malware File Creation | Sysmon 11 |
| Suspicious File Deletion | Sysmon 23, 26 |
| PowerShell Engine Activity | 400, 403 |
| PowerShell Command Investigation | 4103, 4104 |

## 5. Important Notes for SOC Analysts

- **4624 + 4625:** Correlate successful and failed login activities.
- **4720 + 4732:** Check whether a newly created account was added to a privileged group.
- **Sysmon Event ID 1:** Investigate Parent Process and Command Line details.
- **Sysmon Event ID 3:** Identify connections to unknown or suspicious external IP addresses.
- **PowerShell Event ID 4104:** Examine suspicious script content and encoded commands.
- **Logon ID + Process ID:** Correlate multiple logs to reconstruct the complete attack chain.

> **SOC Analyst Tip**
>
> Never classify an activity as malicious based on an Event ID alone.
>
> Always correlate timestamps, usernames, source IP addresses, process details, command lines, and related events before making a decision.
>
> **Remember: One Event = One Clue. Multiple Correlated Events = Better Investigation.**

## Technical Note

These Event IDs are recorded only when the relevant Windows auditing policies, PowerShell logging settings, or Sysmon configurations are enabled. Sysmon Event IDs 23 and 26 also require appropriate file deletion monitoring configuration.


# 6. Additional Windows Security Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1102** | Security Log Cleared | Generated when the Windows Security audit log is cleared. This may indicate an attempt to hide malicious activity. |
| **4672** | Special Privileges Assigned | Generated when special privileges are assigned to a new logon session. Useful for identifying privileged accounts and administrative activity. |
| **4688** | Process Creation | Generated when a new process is created. It helps investigate suspicious process execution and command-line activity. |
| **4689** | Process Terminated | Generated when a process exits. Useful for tracking process termination and building execution timelines. |
| **4697** | Service Installed | Generated when a new service is installed on the system. Unexpected service installation may indicate malware persistence. |
| **4698** | Scheduled Task Created | Generated when a scheduled task is created. Attackers may use scheduled tasks to maintain persistence. |
| **4699** | Scheduled Task Deleted | Generated when a scheduled task is deleted. Unexpected deletion may indicate suspicious activity or evidence removal. |
| **4700** | Scheduled Task Enabled | Generated when a scheduled task is enabled. |
| **4701** | Scheduled Task Disabled | Generated when a scheduled task is disabled. |
| **4702** | Scheduled Task Updated | Generated when an existing scheduled task is modified. |
| **4719** | Audit Policy Changed | Generated when the system audit policy is changed. Unauthorized changes may reduce security monitoring visibility. |
| **4738** | User Account Changed | Generated when a user account is modified. Analysts can investigate changes to account properties and permissions. |
| **4740** | Account Locked Out | Generated when a user account is locked after reaching its configured lockout threshold. Repeated lockouts may indicate password attacks. |
| **4670** | Permissions Changed | Generated when permissions on an object are changed. Unexpected permission changes may indicate unauthorized access or privilege manipulation. |

# 7. Additional Sysmon Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **5** | Process Terminated | Records when a process terminates. Useful for tracking process lifecycles. |
| **6** | Driver Loaded | Records when a driver is loaded into the system. Unexpected driver loading may indicate kernel-level threats. |
| **7** | Image Loaded | Records when a DLL or executable image is loaded into a process. Useful for investigating DLL side-loading and suspicious module loading. |
| **8** | CreateRemoteThread | Detects when a process creates a thread inside another process. This behavior may indicate process injection. |
| **10** | Process Access | Records when one process accesses another process. Useful for investigating credential theft and process injection. |
| **12** | Registry Object Created/Deleted | Records registry key and object creation or deletion. Useful for identifying suspicious registry modifications. |
| **13** | Registry Value Set | Records when a registry value is modified. Useful for investigating persistence through registry Run Keys. |
| **14** | Registry Key/Value Renamed | Records registry key or value renaming activity. |
| **16** | Sysmon Configuration Changed | Records changes to the Sysmon configuration. Unexpected changes may indicate monitoring tampering. |
| **17** | Named Pipe Created | Records when a named pipe is created. Useful for investigating inter-process communication. |
| **18** | Named Pipe Connected | Records when a process connects to a named pipe. |
| **19** | WMI Filter Activity | Records WMI event filter registration. |
| **20** | WMI Consumer Activity | Records WMI event consumer registration. |
| **21** | WMI Consumer Filter Binding | Records the binding of a WMI event filter to a consumer. These events can help detect WMI-based persistence. |
| **22** | DNS Query | Records DNS queries made by processes. Useful for investigating suspicious domains and command-and-control activity. |
| **25** | Process Tampering | Detects process image manipulation techniques, such as process hollowing. |

# 8. Microsoft Defender Antivirus Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1116** | Malware Detected | Generated when Microsoft Defender detects malware or potentially unwanted software. |
| **1117** | Remediation Action Taken | Generated when Microsoft Defender takes action to protect the system, such as quarantine or removal. |
| **5001** | Real-Time Protection Disabled | Generated when Microsoft Defender real-time protection is disabled. |
| **5004** | Protection Configuration Changed | Generated when a real-time protection feature configuration changes. |
| **5007** | Defender Configuration Changed | Generated when Microsoft Defender configuration changes. Unexpected changes may indicate security tampering. |

# 9. SOC Analyst – Recommended Priority List

## Windows Security – Must Know

- `4624` – Successful Login
- `4625` – Failed Login
- `4672` – Special Privileges Assigned
- `4688` – Process Creation
- `4720` – User Created
- `4724` – Password Reset Attempt
- `4732` – Added to Local Security Group
- `4740` – Account Locked Out
- `1102` – Security Log Cleared
- `4698` – Scheduled Task Created
- `4104` – PowerShell Script Block Logging

## Sysmon – Must Know

- `1` – Process Creation
- `3` – Network Connection
- `7` – Image Loaded
- `8` – CreateRemoteThread
- `10` – Process Access
- `11` – File Creation
- `12` – Registry Object Created/Deleted
- `13` – Registry Value Set
- `22` – DNS Query
- `23` – File Delete + Archive
- `25` – Process Tampering
- `26` – File Delete Detected

## Additional Monitoring

- `4697` – Service Installed
- `4702` – Scheduled Task Updated
- `4719` – Audit Policy Changed
- `4738` – User Account Changed
- `4670` – Permissions Changed
- `1116` – Malware Detected
- `1117` – Remediation Action Taken
- `5001` – Real-Time Protection Disabled
- `5007` – Defender Configuration Changed

# 10. Important SOC Investigation Scenarios

| Investigation Scenario | Event IDs to Correlate |
|---|---|
| Brute-Force Attack | 4625 → 4624 |
| Privileged Login | 4624 + 4672 |
| New Account and Privilege Escalation | 4720 + 4732 |
| Suspicious Process Execution | 4688 + Sysmon 1 |
| Scheduled Task Persistence | 4698 + 4702 |
| Windows Service Persistence | 4697 |
| Registry Persistence | Sysmon 12 + 13 + 14 |
| Process Injection | Sysmon 8 + 10 |
| DNS-Based C2 Investigation | Sysmon 22 + 3 |
| Malware Detection and Remediation | Defender 1116 + 1117 |
| Security Log Tampering | 1102 |
| Defender Protection Disabled | 5001 + 5007 |

# 11. Important Technical Notes

- Event IDs are generated only when the relevant Windows auditing policies, logging settings, or Sysmon configurations are enabled.
- Sysmon Event IDs depend on the configured Sysmon version and event filtering rules.
- Event ID 23 can archive deleted files when archiving is configured.
- Event ID 26 records file deletion without archiving.
- Event ID 4688 process command-line details require the appropriate audit policy to be enabled.
- Event ID 4104 requires PowerShell Script Block Logging.
- Event ID 4732 applies to additions to local security-enabled groups.

> **SOC Analyst Tip**
>
> Never classify an activity as malicious based on an Event ID alone.
>
> Always correlate timestamps, usernames, source IP addresses, process details, command lines, and related events before making a decision.
>
> **Remember: One Event = One Clue. Multiple Correlated Events = Better Investigation.**
