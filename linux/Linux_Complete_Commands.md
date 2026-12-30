
# Linux Complete Commands – Cybersecurity & SOC Notes

**Level:** Beginner to Advanced  
**For:** SOC Analyst L1 | Cybersecurity | Ethical Hacking | Linux Administration

---

## 1. Basic Linux Commands

| Command | Description |
|---|---|
| `pwd` | Show current working directory |
| `whoami` | Show current logged-in user |
| `id` | Display UID, GID and groups |
| `hostname` | Display system hostname |
| `uname -a` | Display system and kernel information |
| `uname -r` | Display kernel version |
| `date` | Display current date and time |
| `uptime` | Show system running time |
| `clear` | Clear terminal |
| `history` | Display command history |
| `man ls` | Open command manual |
| `ls --help` | Display command help |

## 2. File and Directory Management

| Command | Description |
|---|---|
| `ls` | List files and directories |
| `ls -l` | Detailed listing |
| `ls -la` | Include hidden files |
| `ls -lh` | Human-readable file sizes |
| `cd /home` | Change directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Go to home directory |
| `mkdir test` | Create directory |
| `mkdir -p a/b/c` | Create nested directories |
| `touch file.txt` | Create an empty file |
| `cp file.txt backup.txt` | Copy file |
| `cp -r folder backup` | Copy directory |
| `mv old.txt new.txt` | Rename or move file |
| `rm file.txt` | Delete file |
| `rm -r folder` | Delete directory recursively |
| `file file.txt` | Identify file type |
| `stat file.txt` | Display file metadata |
| `tree` | Display directory structure |

### Example

```bash
mkdir LinuxNotes
cd LinuxNotes
touch commands.txt
ls -la
```

## 3. Read and Search Files

| Command | Description |
|---|---|
| `cat file.txt` | Display complete file |
| `less file.txt` | Read file page by page |
| `more file.txt` | Read file page by page |
| `head file.txt` | Display first 10 lines |
| `head -n 20 file.txt` | Display first 20 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -n 50 file.txt` | Display last 50 lines |
| `tail -f file.log` | Monitor log file live |
| `grep "error" file.log` | Search for specific text |
| `grep -i "failed" file.log` | Case-insensitive search |
| `grep -r "password" /etc/` | Search recursively |
| `grep -n "error" file.log` | Show matching line numbers |
| `find / -name file.txt` | Search file by name |
| `find /var/log -type f` | Find files in directory |
| `wc -l file.txt` | Count lines |
| `sort file.txt` | Sort file content |
| `uniq file.txt` | Remove adjacent duplicate lines |
| `cut -d: -f1 /etc/passwd` | Extract first field |
| `awk '{print $1}' file.txt` | Print first column |
| `sed 's/old/new/g' file.txt` | Replace text in output |

## 4. User and Group Management

| Command | Description |
|---|---|
| `whoami` | Show current user |
| `who` | Show logged-in users |
| `w` | Show users and their activities |
| `id username` | Display user and group IDs |
| `users` | Display logged-in usernames |
| `useradd username` | Create user |
| `adduser username` | Create user interactively on supported distributions |
| `passwd username` | Change user password |
| `usermod -aG sudo username` | Add user to sudo group |
| `userdel username` | Delete user |
| `groupadd developers` | Create group |
| `groups username` | Display user's groups |
| `getent passwd` | Display user account entries |
| `getent group` | Display group entries |

### Important Linux Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and password aging |
| `/etc/group` | Group information |
| `/etc/sudoers` | Sudo permissions configuration |
| `/etc/hostname` | System hostname |

## 5. Linux File Permissions

### Permission Types

- `r` – Read
- `w` – Write
- `x` – Execute

| Command | Description |
|---|---|
| `ls -l` | View file permissions |
| `chmod 755 file.sh` | Set permissions |
| `chmod 644 file.txt` | Set read/write owner and read others |
| `chmod +x script.sh` | Add execute permission |
| `chmod -x script.sh` | Remove execute permission |
| `chown user file.txt` | Change file owner |
| `chown user:group file.txt` | Change owner and group |
| `chgrp developers file.txt` | Change group |
| `umask` | Display default permission mask |

### Permission Example

```bash
chmod 755 script.sh
```

- Owner: Read, Write, Execute
- Group: Read, Execute
- Others: Read, Execute

## 6. Networking Commands

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses |
| `ip a` | Short form of IP address command |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display ARP/neighbour table |
| `ifconfig` | Network interface details (legacy) |
| `ping 8.8.8.8` | Test connectivity |
| `traceroute google.com` | Trace network path |
| `tracepath google.com` | Trace network path and MTU |
| `ss -tulnp` | Display listening TCP/UDP sockets |
| `ss -ant` | Display TCP connections |
| `netstat -tulnp` | Display network connections (legacy) |
| `nslookup google.com` | Perform DNS lookup |
| `dig google.com` | Display DNS query details |
| `host google.com` | Perform DNS lookup |
| `curl https://example.com` | Send HTTP request |
| `wget https://example.com/file` | Download file |
| `arp -a` | Display ARP cache (legacy) |
| `hostname -I` | Display local IP addresses |
| `ethtool eth0` | Display network interface details |

## 7. Process Management

| Command | Description |
|---|---|
| `ps` | Display current shell processes |
| `ps aux` | Display all running processes |
| `ps -ef` | Display full process listing |
| `top` | Live process monitoring |
| `htop` | Interactive process monitoring |
| `pgrep firefox` | Find process by name |
| `pidof sshd` | Find process ID |
| `kill PID` | Send termination signal |
| `kill -9 PID` | Forcefully terminate process |
| `pkill firefox` | Terminate process by name |
| `nice -n 10 command` | Start process with priority |
| `renice 5 -p PID` | Change process priority |
| `jobs` | Display shell jobs |
| `bg` | Resume job in background |
| `fg` | Bring job to foreground |

## 8. Linux Services Management

Systemd-based Linux distributions commonly use these commands.

| Command | Description |
|---|---|
| `systemctl status ssh` | Check SSH service status |
| `systemctl start ssh` | Start service |
| `systemctl stop ssh` | Stop service |
| `systemctl restart ssh` | Restart service |
| `systemctl enable ssh` | Enable service at boot |
| `systemctl disable ssh` | Disable service at boot |
| `systemctl list-units --type=service` | List active services |
| `systemctl list-unit-files` | List installed service units |
| `service ssh status` | Check service status (compatibility command) |

## 9. Linux Logs – SOC Analyst

Linux logging is important for security monitoring, alert investigation and incident response.

| Command | Description |
|---|---|
| `ls /var/log/` | List log directory contents |
| `cat /var/log/syslog` | Read general system logs (Debian/Ubuntu) |
| `cat /var/log/messages` | Read general system logs (some distributions) |
| `cat /var/log/auth.log` | Read authentication logs (Debian/Ubuntu) |
| `cat /var/log/secure` | Read authentication logs (RHEL-based) |
| `tail -f /var/log/syslog` | Monitor logs live |
| `journalctl` | View systemd journal |
| `journalctl -xe` | View recent journal details |
| `journalctl -u ssh` | View SSH service logs |
| `journalctl -f` | Monitor journal live |
| `journalctl --since today` | Display today's logs |
| `journalctl -p err` | Display error-level logs |
| `dmesg` | Display kernel messages |
| `last` | Display login history |
| `lastb` | Display failed login history, if available |
| `lastlog` | Display last login per user |
| `who` | Display currently logged-in users |

### SOC Investigation Examples

Find failed SSH login attempts:

```bash
grep "Failed password" /var/log/auth.log
```

Find successful SSH logins:

```bash
grep "Accepted password" /var/log/auth.log
```

Monitor authentication logs:

```bash
tail -f /var/log/auth.log
```

Search SSH logs using journal:

```bash
journalctl -u ssh --since today
```

**Note:** Log file locations vary by Linux distribution.

## 10. Package Management

### Debian / Ubuntu / Kali Linux – APT

| Command | Description |
|---|---|
| `sudo apt update` | Update repository information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install nmap` | Install package |
| `sudo apt remove nmap` | Remove package |
| `sudo apt purge nmap` | Remove package and configuration |
| `sudo apt autoremove` | Remove unused dependencies |
| `apt search wireshark` | Search packages |
| `dpkg -l` | List installed packages |
| `dpkg -i package.deb` | Install local DEB package |

### RHEL / Fedora – DNF

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nmap
sudo dnf remove nmap
```

## 11. Disk and Storage Management

| Command | Description |
|---|---|
| `df -h` | Display disk space usage |
| `du -sh folder/` | Display folder size |
| `du -ah` | Display file and directory sizes |
| `lsblk` | Display block devices |
| `blkid` | Display filesystem UUID and type |
| `mount` | Display mounted filesystems |
| `findmnt` | Display mount information |
| `free -h` | Display RAM usage |
| `fdisk -l` | Display disk partition information |
| `lscpu` | Display CPU information |
| `lsusb` | Display USB devices |
| `lspci` | Display PCI devices |

## 12. Archive and Compression

| Command | Description |
|---|---|
| `tar -cvf backup.tar folder/` | Create TAR archive |
| `tar -xvf backup.tar` | Extract TAR archive |
| `tar -czvf backup.tar.gz folder/` | Create compressed TAR archive |
| `tar -xzvf backup.tar.gz` | Extract TAR.GZ archive |
| `gzip file.txt` | Compress file |
| `gunzip file.txt.gz` | Extract GZIP file |
| `zip -r backup.zip folder/` | Create ZIP archive |
| `unzip backup.zip` | Extract ZIP archive |

## 13. Important Linux Security Commands

| Command | Description |
|---|---|
| `sudo -l` | Display current user's sudo permissions |
| `getcap -r /usr/bin 2>/dev/null` | Find capabilities in `/usr/bin` |
| `find / -perm -4000 -type f 2>/dev/null` | Find SUID files |
| `find / -perm -2000 -type f 2>/dev/null` | Find SGID files |
| `find / -type f -perm -0002 2>/dev/null` | Find world-writable files |
| `ss -tulnp` | Check listening services |
| `ps aux` | Inspect running processes |
| `lsmod` | List loaded kernel modules |
| `dmesg` | Inspect kernel messages |
| `ufw status` | Check UFW firewall status |
| `iptables -L -n -v` | View iptables rules |
| `nft list ruleset` | View nftables rules |
| `aa-status` | Check AppArmor status, if installed |

## 14. SOC Analyst Investigation Commands

### 1. Check suspicious processes

```bash
ps aux --sort=-%cpu | head
```

### 2. Check listening ports

```bash
sudo ss -tulnp
```

### 3. Find failed login attempts

```bash
grep -i "failed" /var/log/auth.log
```

### 4. Check recently modified files

```bash
find /var/log -type f -mmin -60
```

### 5. Find recently modified files in /tmp

```bash
find /tmp -type f -mmin -60
```

### 6. Check currently logged-in users

```bash
who
w
```

### 7. Check login history

```bash
last -a
```

### 8. Find suspicious process names

```bash
ps aux | grep -v grep
```

### 9. Check scheduled tasks

```bash
crontab -l
ls -la /etc/cron*
```

### 10. Check SSH configuration

```bash
cat /etc/ssh/sshd_config
```

## 15. Bash Shell Commands

| Command | Description |
|---|---|
| `echo "Hello"` | Print text |
| `read name` | Take user input |
| `export VAR=value` | Set environment variable |
| `env` | Display environment variables |
| `alias ll='ls -la'` | Create alias |
| `unalias ll` | Remove alias |
| `which python3` | Locate executable |
| `whereis python3` | Locate binary, source and manual |
| `type cd` | Identify command type |
| `history` | Display command history |
| `source file.sh` | Execute file in current shell |
| `bash script.sh` | Run Bash script |
| `chmod +x script.sh` | Make script executable |

## 16. Redirection and Pipes

| Operator | Description |
|---|---|
| `>` | Redirect output and overwrite file |
| `>>` | Append output to file |
| `<` | Redirect input |
| `2>` | Redirect error output |
| `2>/dev/null` | Discard error output |
| `&>` | Redirect stdout and stderr in Bash |
| `\|` | Pass output to another command |

### Examples

```bash
ls -la > output.txt
```

```bash
echo "Security Logs" >> notes.txt
```

```bash
grep "error" /var/log/syslog 2>/dev/null
```

```bash
ps aux | grep ssh
```

## 17. Cybersecurity Tools in Linux

| Tool | Purpose |
|---|---|
| `nmap` | Network scanning |
| `tcpdump` | Packet capture and analysis |
| `tshark` | Command-line Wireshark |
| `wireshark` | Network protocol analysis |
| `curl` | HTTP requests |
| `wget` | Download files |
| `nc` | Network connections and diagnostics |
| `dig` | DNS investigation |
| `whois` | Domain/IP registration lookup |
| `openssl` | Cryptographic and TLS utilities |
| `journalctl` | System log investigation |
| `grep` | Log searching |
| `awk` | Text and log analysis |
| `sed` | Text processing |

## 18. Quick Revision – Most Important Commands

| Category | Commands |
|---|---|
| Basic | `pwd`, `whoami`, `id`, `uname -a` |
| Files | `ls -la`, `cd`, `mkdir`, `cp`, `mv`, `rm` |
| Search | `find`, `grep`, `awk`, `sed` |
| Users | `who`, `w`, `id`, `last` |
| Permissions | `chmod`, `chown`, `sudo -l` |
| Network | `ip a`, `ip route`, `ping`, `ss`, `dig` |
| Processes | `ps aux`, `top`, `htop`, `kill` |
| Services | `systemctl`, `journalctl` |
| Logs | `tail -f`, `grep`, `lastb`, `dmesg` |
| Storage | `df -h`, `du -sh`, `lsblk` |
| Security | `find`, `getcap`, `ufw`, `nft` |
| Packet Analysis | `tcpdump`, `tshark`, `wireshark` |

## 19. Linux SOC Interview Questions

1. What is the difference between Linux and Windows?
2. What is the purpose of `/var/log`?
3. What is the difference between `chmod` and `chown`?
4. What is the difference between `grep` and `find`?
5. How do you check failed login attempts in Linux?
6. How do you monitor logs in real time?
7. What is the difference between `ps aux` and `top`?
8. How do you check open ports in Linux?
9. What is the purpose of `/etc/passwd` and `/etc/shadow`?
10. What are SUID and SGID?
11. What is the difference between `systemctl` and `journalctl`?
12. How do you investigate suspicious processes?
13. How do you check active network connections?
14. What is cron and how can it be investigated?
15. How do you investigate suspicious SSH login activity?

---

## 20. Recommended Linux Learning Roadmap

1. Basic Linux commands
2. File and directory management
3. File permissions
4. User and group management
5. Networking commands
6. Process management
7. Services management
8. Linux logging
9. Linux security investigation
10. Bash scripting
11. SOC-level threat hunting

**Practice Environment:** Kali Linux | Ubuntu | TryHackMe Linux Labs

**VikramXploit – Keep Learning, Keep Practicing, and Stay Ethical.**
