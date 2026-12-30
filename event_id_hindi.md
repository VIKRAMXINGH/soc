
# Bonus: Important Event IDs – Quick Revision Sheet (Hinglish)

Ye sheet important Windows Security, Sysmon, PowerShell aur Microsoft Defender Event IDs ko quickly revise karne ke liye banayi gayi hai. Ismein har Event ID ka meaning aur SOC Analyst ke perspective se description diya gaya hai.

## 1. Windows Security Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **4624** | Successful Login | Jab koi user successfully Windows system mein login karta hai, tab ye event generate hota hai. Analyst username, source IP, Logon Type aur Logon ID investigate kar sakta hai. |
| **4625** | Failed Login | Jab login attempt fail hota hai, tab ye event generate hota hai. Multiple failed attempts brute-force attack ya password guessing indicate kar sakte hain. |
| **4634** | Logoff | Jab kisi user ka logon session terminate hota hai, tab ye event generate hota hai. Isse user session ke end ko track kar sakte hain. |
| **4647** | User-Initiated Logoff | Jab user khud logoff process initiate karta hai, tab ye event generate hota hai. Isse user-initiated session termination identify kar sakte hain. |
| **4720** | User Created | Jab Windows ya Active Directory mein naya user account create hota hai, tab ye event generate hota hai. Unauthorized account creation suspicious activity indicate kar sakti hai. |
| **4722** | User Enabled | Jab previously disabled user account ko enable kiya jata hai, tab ye event generate hota hai. Analyst ko verify karna chahiye ki account legitimate reason se enable hua hai ya nahi. |
| **4724** | Password Reset Attempt | Jab kisi account ka password reset karne ki attempt hoti hai, tab ye event generate hota hai. Isse unauthorized password reset activity investigate kar sakte hain. |
| **4725** | User Disabled | Jab kisi user account ko disable kiya jata hai, tab ye event generate hota hai. Unexpected account disabling suspicious administrative activity indicate kar sakti hai. |
| **4726** | User Deleted | Jab Windows ya Active Directory se user account delete hota hai, tab ye event generate hota hai. Isse unauthorized account deletion identify kar sakte hain. |
| **4732** | Added to Local Security Group | Jab kisi user ya group ko local security-enabled group mein add kiya jata hai, tab ye event generate hota hai. Administrators group mein unexpected addition privilege escalation indicate kar sakta hai. |

## 2. Sysmon Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1** | Process Creation | Jab system par koi naya process execute hota hai, tab ye event generate hota hai. Ismein Process ID, Parent Process ID, Command Line aur executable details milti hain. |
| **3** | Network Connection | Jab koi process network connection establish karta hai, tab ye event generate hota hai. Analyst source IP, destination IP, ports aur associated process investigate kar sakta hai. |
| **11** | File Creation | Jab system par koi file create hoti hai, tab ye event generate hota hai. Isse suspicious file creation, malware downloads aur dropped payloads detect karne mein help milti hai. |
| **23** | File Delete + Archive | Jab koi file delete hoti hai, tab ye event generate hota hai. Sysmon configured archive directory mein deleted file ki copy preserve kar sakta hai. |
| **26** | File Delete Detected | Jab file deletion detect hoti hai, tab ye event generate hota hai. Ye deletion activity record karta hai, lekin deleted file ko archive nahi karta. |

### Important Difference: Event ID 23 vs. Event ID 26

- **Event ID 23:** File deletion record karta hai aur deleted file ko archive bhi kar sakta hai.
- **Event ID 26:** File deletion activity record karta hai, lekin deleted file ko archive nahi karta.

## 3. PowerShell Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **400** | Engine Started | Jab PowerShell engine start hota hai, tab ye event generate hota hai. Isse PowerShell session ki starting identify kar sakte hain. |
| **403** | Engine Stopped | Jab PowerShell engine stop hota hai, tab ye event generate hota hai. Isse PowerShell session ke termination ko track kar sakte hain. |
| **4103** | Module Logging | Jab Module Logging enabled hoti hai, tab PowerShell module pipeline execution details record hoti hain. Isse executed commands aur module activities investigate kar sakte hain. |
| **4104** | Script Block Logging | Jab Script Block Logging enabled hoti hai, tab PowerShell script blocks ka content log hota hai. Analyst suspicious commands, encoded PowerShell aur potentially malicious scripts investigate kar sakta hai. |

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

- **4624 + 4625:** Successful aur failed login activities ko correlate karo.
- **4720 + 4732:** Check karo ki newly created account ko kisi privileged group mein add toh nahi kiya gaya.
- **Sysmon Event ID 1:** Parent Process aur Command Line details investigate karo.
- **Sysmon Event ID 3:** Unknown ya suspicious external IP addresses ke saath network connections identify karo.
- **PowerShell Event ID 4104:** Suspicious script content aur encoded commands examine karo.
- **Logon ID + Process ID:** Multiple logs ko correlate karke complete attack chain reconstruct karne mein help milti hai.

> **SOC Analyst Tip**
>
> Sirf Event ID dekhkar kisi activity ko malicious declare mat karo.
>
> Hamesha timestamps, usernames, source IP addresses, process details, command lines aur related events ko correlate karo.
>
> **Remember: One Event = One Clue. Multiple Correlated Events = Better Investigation.**

## Technical Note

Ye Event IDs tabhi generate honge jab relevant Windows auditing policies, PowerShell logging settings ya Sysmon configurations enabled honge.

Sysmon Event IDs 23 aur 26 ke liye appropriate file deletion monitoring configuration required hai.

---

# 6. Additional Windows Security Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1102** | Security Log Cleared | Jab Windows Security audit log clear kiya jata hai, tab ye event generate hota hai. Ye malicious activity ke evidence ko hide karne ki attempt indicate kar sakta hai. |
| **4672** | Special Privileges Assigned | Jab kisi new logon session ko special privileges assign kiye jate hain, tab ye event generate hota hai. Isse privileged accounts aur administrative activities identify kar sakte hain. |
| **4688** | Process Creation | Jab koi naya process create hota hai, tab ye event generate hota hai. Isse suspicious process execution aur command-line activity investigate kar sakte hain. |
| **4689** | Process Terminated | Jab koi process terminate hota hai, tab ye event generate hota hai. Isse process termination track kar sakte hain aur execution timeline build kar sakte hain. |
| **4697** | Service Installed | Jab system par nayi service install hoti hai, tab ye event generate hota hai. Unexpected service installation malware persistence indicate kar sakti hai. |
| **4698** | Scheduled Task Created | Jab koi naya scheduled task create hota hai, tab ye event generate hota hai. Attackers scheduled tasks ka use persistence maintain karne ke liye kar sakte hain. |
| **4699** | Scheduled Task Deleted | Jab scheduled task delete hota hai, tab ye event generate hota hai. Unexpected deletion suspicious activity ya evidence removal indicate kar sakti hai. |
| **4700** | Scheduled Task Enabled | Jab kisi scheduled task ko enable kiya jata hai, tab ye event generate hota hai. |
| **4701** | Scheduled Task Disabled | Jab kisi scheduled task ko disable kiya jata hai, tab ye event generate hota hai. |
| **4702** | Scheduled Task Updated | Jab existing scheduled task modify kiya jata hai, tab ye event generate hota hai. |
| **4719** | Audit Policy Changed | Jab system ki audit policy change hoti hai, tab ye event generate hota hai. Unauthorized changes security monitoring ko reduce kar sakte hain. |
| **4738** | User Account Changed | Jab kisi user account mein changes kiye jate hain, tab ye event generate hota hai. Analyst account properties aur permissions mein changes investigate kar sakta hai. |
| **4740** | Account Locked Out | Jab configured lockout threshold reach hone ke baad user account lock ho jata hai, tab ye event generate hota hai. Repeated lockouts password attacks indicate kar sakte hain. |
| **4670** | Permissions Changed | Jab kisi object ki permissions change hoti hain, tab ye event generate hota hai. Unexpected permission changes unauthorized access ya privilege manipulation indicate kar sakte hain. |

# 7. Additional Sysmon Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **5** | Process Terminated | Jab koi process terminate hota hai, tab ye event record hota hai. Isse process lifecycle track kar sakte hain. |
| **6** | Driver Loaded | Jab system mein koi driver load hota hai, tab ye event record hota hai. Unexpected driver loading kernel-level threats indicate kar sakti hai. |
| **7** | Image Loaded | Jab kisi process mein DLL ya executable image load hoti hai, tab ye event record hota hai. Isse suspicious module loading aur DLL side-loading investigate kar sakte hain. |
| **8** | CreateRemoteThread | Jab ek process kisi doosre process ke andar thread create karta hai, tab ye event detect hota hai. Ye process injection indicate kar sakta hai. |
| **10** | Process Access | Jab ek process doosre process ko access karta hai, tab ye event record hota hai. Isse credential theft aur process injection investigate kar sakte hain. |
| **12** | Registry Object Created/Deleted | Jab registry key ya object create ya delete hota hai, tab ye event record hota hai. Isse suspicious registry modifications identify kar sakte hain. |
| **13** | Registry Value Set | Jab registry value modify hoti hai, tab ye event record hota hai. Isse Run Keys ke through persistence investigate kar sakte hain. |
| **14** | Registry Key/Value Renamed | Jab registry key ya value ka naam change hota hai, tab ye event record hota hai. |
| **16** | Sysmon Configuration Changed | Jab Sysmon configuration change hoti hai, tab ye event record hota hai. Unexpected changes monitoring tampering indicate kar sakte hain. |
| **17** | Named Pipe Created | Jab koi named pipe create hota hai, tab ye event record hota hai. Isse inter-process communication investigate kar sakte hain. |
| **18** | Named Pipe Connected | Jab koi process named pipe se connect hota hai, tab ye event record hota hai. |
| **19** | WMI Filter Activity | Jab WMI event filter register hota hai, tab ye event record hota hai. |
| **20** | WMI Consumer Activity | Jab WMI event consumer register hota hai, tab ye event record hota hai. |
| **21** | WMI Consumer Filter Binding | Jab WMI event filter ko consumer ke saath bind kiya jata hai, tab ye event record hota hai. Ye WMI-based persistence detect karne mein useful hai. |
| **22** | DNS Query | Jab koi process DNS query perform karta hai, tab ye event record hota hai. Isse suspicious domains aur Command and Control (C2) activity investigate kar sakte hain. |
| **25** | Process Tampering | Jab process image manipulation techniques detect hoti hain, tab ye event generate hota hai. Example: Process Hollowing. |

# 8. Microsoft Defender Antivirus Event IDs

| Event ID | Meaning | Description |
|---|---|---|
| **1116** | Malware Detected | Jab Microsoft Defender malware ya potentially unwanted software detect karta hai, tab ye event generate hota hai. |
| **1117** | Remediation Action Taken | Jab Microsoft Defender system ko protect karne ke liye action leta hai, jaise quarantine ya malware removal, tab ye event generate hota hai. |
| **5001** | Real-Time Protection Disabled | Jab Microsoft Defender ki Real-Time Protection disable hoti hai, tab ye event generate hota hai. |
| **5004** | Protection Configuration Changed | Jab Real-Time Protection feature ki configuration change hoti hai, tab ye event generate hota hai. |
| **5007** | Defender Configuration Changed | Jab Microsoft Defender ki configuration change hoti hai, tab ye event generate hota hai. Unexpected changes security tampering indicate kar sakte hain. |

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

- Event IDs tabhi generate hote hain jab relevant Windows auditing policies, logging settings ya Sysmon configurations enabled hoti hain.
- Sysmon Event IDs configured Sysmon version aur event filtering rules par depend karte hain.
- Event ID 23 deleted files ko archive kar sakta hai, agar archiving configured hai.
- Event ID 26 file deletion record karta hai, lekin file archive nahi karta.
- Event ID 4688 mein process command-line details capture karne ke liye appropriate audit policy enabled honi chahiye.
- Event ID 4104 ke liye PowerShell Script Block Logging enabled honi chahiye.
- Event ID 4732 local security-enabled groups mein additions ko record karta hai.

> **SOC Analyst Tip**
>
> Sirf Event ID dekhkar kisi activity ko malicious declare mat karo.
>
> Hamesha timestamps, usernames, source IP addresses, process details, command lines aur related events ko correlate karo.
>
> **Remember: One Event = One Clue. Multiple Correlated Events = Better Investigation.**

---

## Final Revision Advice

SOC Analyst L1 preparation ke liye sabhi Event IDs ratne ki zaroorat nahi hai.

Sabse pehle Authentication, Account Management, Process Creation, Network Connections, PowerShell Logging aur Persistence se related Event IDs ko practically samjho.

**Focus on Understanding, Correlation, and Investigation – Not Just Memorization.**

