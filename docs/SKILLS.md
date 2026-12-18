# Skills and tools matrix

Which projects evidence each skill. Flags from the CTF scoreboard are not reproduced; only the challenge categories are listed.

| Skill / tool | 01 macOS posture | 02 Linux hardening | 03 Linux networking | 04 Docker networking | 05 nmap discovery | 06 Apache TLS | 07 SSH hardening |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Account and group management (`adduser`, `usermod`, `groupadd`, `passwd` policy) | ● | ● | | | | | ● |
| File permissions and POSIX ACLs (`chmod`, `setfacl`, `getfacl`) | | ● | | | | | ● |
| Full-disk and directory encryption (FileVault, LVM encryption, eCryptfs) | ● | ● | | | | | |
| Host firewall and stealth mode | ● | | | | | | |
| Log review (`/var/log/auth.log`, login events) | | ● | | | | | ● |
| Patch management (`apt update`, `full-upgrade`) | | ● | | | | | |
| Backup strategy (Time Machine, 3-2-1) | ● | | | | | | |
| Password manager review (iCloud Keychain) | ● | | | | | | |
| IP addressing, subnets, routing (`ip addr`, `ip route`) | | | ● | | | | |
| DNS resolution and resolver configuration (`nslookup`, `systemd-resolved`, `/etc/hosts`) | | | ● | | | | |
| Packet capture and filtering (`tcpdump` BPF filters, pcap files) | | | ● | | | | |
| Application-layer protocols (HTTP, HTTPS, DNS, transport ports) | | | ● | | ● | ● | |
| Docker user-defined bridges and embedded DNS | | | | ● | | | |
| Container network modes (bridge, host, none) | | | | ● | | | |
| Service discovery and port scanning (`nmap -F`, `-sS`, `-O`) | | | ● | | ● | | |
| NIST SP 800-53 and SP 800-179 control mapping | ● | ● | ● | ● | ● | ● | ● |
| Docker image versioning and keeping secrets out of images | | | | | | ● | |
| TLS and X.509 with OpenSSL, Apache mod_ssl | | | | | | ● | |
| SSH public key authentication and sshd hardening | | | | | | | ● |
| Control classification (preventive, detective, corrective) | | | | | | | ● |
| Terminal session recording (asciinema `.cast`) | | | ● | ● | | | |

## Tools used
- **Operating systems:** macOS Sequoia 15.1; Ubuntu Server 24.04 LTS (arm64) under UTM
- **Networking:** `ip`, `ping`, `curl`, `nslookup`, `tcpdump`, `nmap`, `lynx`, `hostnamectl`
- **Containers:** Docker Engine (user-defined bridge, host and none network modes, `docker commit`), Alpine and `httpd` images
- **Identity and crypto:** OpenSSH (`ssh-keygen`, `sshd -t`), OpenSSL, rsyslog, PAM
- **Documentation:** Markdown, pandoc, asciinema

## Web application security (CTF challenges)
Separate from the projects above. A scoreboard of ten numbered flags on a deliberately vulnerable web application covered these categories: DOM-based cross-site scripting, authentication bypass through an administrator login, insecure direct object reference (viewing another user's basket), sensitive data exposure (confidential document, privacy policy), exposed metrics endpoint, error-handling information leakage, hard-coded credentials in client-side code, and hidden-content discovery.
