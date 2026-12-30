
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
