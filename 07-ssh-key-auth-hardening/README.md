# SSH Key Authentication and sshd Hardening
> Moved a remote Linux server from password logins to Ed25519 key-only access, disabled root login, raised log detail, added a legal banner, verified the result in the authentication log, and classified each control as preventive, detective or corrective.

| | |
|---|---|
| **Domain** | Linux hardening, identity and access management, logging |
| **Environment** | Ubuntu host VM (client) and a supplied Ubuntu server reached through an SSH proxy port |
| **Tools** | `ssh`, `ssh-keygen`, `scp`, `sshd -t`, `service`, `netstat`, `adduser`, `chown`, `chmod`, `rsyslogd`, `/var/log/auth.log` |
| **Frameworks** | NIST SP 800-53 IA-2 (identification and authentication), IA-5 (authenticator management), AC-6(2) (no privileged-account login), AC-8 (system use notification), AU-2, AU-3, AU-12 (audit events and content), CM-6; MITRE ATT&CK T1110 (brute force), T1021.004 (remote services: SSH); CIS Ubuntu Linux Benchmark section 5 (SSH server) |

## Executive summary
Password-based SSH is the most brute-forced service on the internet. This lab removed it. An Ed25519 key with a passphrase replaced the password for the author's account. A second account was provisioned with a supplied public key and correct permissions. `sshd` was then set to key-only authentication with root login disabled, verbose logging and a pre-authentication warning banner. The authentication log confirmed that the key login was accepted, while invalid users and a forced password attempt were rejected.

## Objectives & scope
- Verify password access and confirm the SSH service and its listeners.
- Generate a key pair on the client and install it for two accounts.
- Harden `sshd_config`, logging and the banner without locking out the administrator.
- Classify each control by its primary objective.

Scope: the author's assigned lab server. The proxy maps an external port to port 22 on the server. Host names and accounts below are placeholders.

## Methodology
1. **Baseline.** Logged in with a password, then confirmed that the service was running and listening on IPv4 and IPv6:
   ```bash
   ssh -p <proxy-port> <user>@lab-server.example
   service ssh status
   sudo netstat -ntlp        # 0.0.0.0:22 and :::22
   ```
2. **Generate a key on the client.** Ed25519, with a passphrase and 100 KDF rounds to slow offline cracking of a stolen key file:
   ```bash
   ssh-keygen -t ed25519 -a 100 -o -C "<user>@lab" -f ~/.ssh/id_ed25519_lab
   ```
3. **Install it for the author's account.** Copied the public key and set strict permissions:
   ```bash
   scp -P <proxy-port> ~/.ssh/id_ed25519_lab.pub <user>@lab-server.example:~/
   # on the server
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   cat ~/id_ed25519_lab.pub >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ls -ld ~/.ssh
   ```
   Then logged in with `ssh -i ~/.ssh/id_ed25519_lab ...`. The client asked for the key passphrase and the server did not ask for the account password.
4. **Provision a second account.** Created the account and installed a supplied public key (not reproduced here), with root-owned files handed back to the user:
   ```bash
   sudo adduser labadmin
   sudo mkdir /home/labadmin/.ssh
   sudo nano /home/labadmin/.ssh/authorized_keys
   sudo chown -R labadmin:labadmin /home/labadmin/.ssh
   sudo chmod 700 /home/labadmin/.ssh
   sudo chmod 600 /home/labadmin/.ssh/authorized_keys
   ```
   This login could not be tested, because the private key is held by the server administrator.
5. **Harden sshd.** Backed up the configuration first, set the directives below, validated the syntax and restarted:
   ```bash
   sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
   ```
   ```
   PasswordAuthentication no
   ChallengeResponseAuthentication no
   PubkeyAuthentication yes
   PermitRootLogin no
   LogLevel VERBOSE
   Banner /etc/issue.net
   ```
   ```bash
   sudo sshd -t && sudo service ssh restart
   ```
6. **Logging and banner.** Confirmed `session optional pam_loginuid.so` in `/etc/pam.d/sshd`. The minimal image had no syslog service, so `rsyslogd` was started and checked with `ps aux | grep [r]syslogd`. The authorised-use notice from the handout went in `/etc/issue.net`, and sshd shows it before authentication.
7. **Verify.** Generated a key login, logins as non-existent users and a client forcing password authentication, then read `sudo tail -n 50 /var/log/auth.log`.

## Findings / Results
| Test | Expected | Observed |
|---|---|---|
| Key login, author's account | Accepted after the key passphrase, no account password | Accepted; logged as an accepted publickey login with the key fingerprint |
| Forced password authentication | Refused | Refused; the method was rejected and logged |
| Non-existent user | Refused and logged | Logged as invalid user attempts |
| Banner | Shown before authentication | Shown |
| `.ssh` permissions | `700` directory, `600` key file | Confirmed |

### Control classification
| Control | Type | Why |
|---|---|---|
| Key-only authentication | Preventive | Removes password guessing (T1110) |
| Ed25519 with a passphrase and `-a 100` | Preventive | A stolen key file is slow to crack |
| `700`/`600` on `.ssh` and `authorized_keys` | Preventive | Other users cannot add or read keys, and sshd's `StrictModes` refuses keys with loose permissions |
| `PermitRootLogin no` | Preventive | One stolen credential does not give root (AC-6(2)) |
| Warning banner | Preventive (deterrent) | Notice of monitoring and of no expectation of privacy (AC-8) |
| `LogLevel VERBOSE`, `rsyslogd`, `auth.log` review | Detective | Records user names, key fingerprints and rejected methods (AU-3) |
| `pam_loginuid.so` | Detective | Keeps the login UID in the audit trail |
| `sshd_config.bak` and `sshd -t` | Corrective | A bad change can be found and reversed before it locks the administrator out |
| `ssh-keygen -R` for a changed host key | Corrective | Removes a stale `known_hosts` entry after the server was rebuilt |

## Detection & mitigation
- **Detect brute force.** Alert on bursts of `Invalid user` and `Failed`/`rejected` lines in `auth.log`, and forward the logs to a SIEM so that an attacker on the host cannot erase them. Add `fail2ban` or `sshguard` for automatic blocking.
- **Confirm the effective configuration.** `sudo sshd -T | grep -Ei 'passwordauth|kbdinteractive|permitroot'` shows the settings actually in force. Files in `/etc/ssh/sshd_config.d/` are read first and can override the main file, and some Ubuntu cloud images ship one that turns passwords back on.
- **Go further.** `AllowUsers` or `AllowGroups`, `MaxAuthTries 3`, `LoginGraceTime 30`, `X11Forwarding no`, `AllowTcpForwarding no` where it is not needed, and current key-exchange and cipher lists.
- **Current option names.** `ChallengeResponseAuthentication` is a deprecated alias for `KbdInteractiveAuthentication` from OpenSSH 8.7. New configurations should use the new name.
- **Host-key trust.** A changed host key should be checked against a fingerprint obtained out of band before the old entry is removed. Otherwise `ssh-keygen -R` can accept an on-path attacker.

## Lessons learned
- Back up the file, validate it and keep the current session open before restarting `sshd`. A typo in a remote SSH configuration can lock you out.
- Logging is not on just because the setting says so. On a minimal image nothing was writing `auth.log` until `rsyslogd` was started.
- A host-key warning is a security event first and an inconvenience second.

## Skills demonstrated
SSH hardening, OpenSSH, sshd_config, Ed25519, public key authentication, key management, Linux permissions, PAM, rsyslog, auth.log analysis, account provisioning, least privilege, legal banners, preventive, detective and corrective controls, NIST SP 800-53, CIS Benchmark, MITRE ATT&CK T1110

---
**Evidence:** seven screenshots exist in the original report (password login, key generation, `.ssh` permissions, `authorized_keys`, key login, `auth.log` entries and the banner). They are withheld because they show the author's lab account, the server's host name and the administrator's public key. The commands and results above are taken from the report.
