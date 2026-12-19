# Linux & Container Security Foundations
Hands-on Linux and SSH hardening, network traffic analysis, Docker isolation, containerised TLS and service discovery, documented as technical writeups with verified evidence and NIST or CIS control mapping.

**Author:** Mirza Saad Ali Baig

## Highlights
- Built and hardened an Ubuntu Server 24.04 VM with encryption at install, separate administrator and standard accounts, and ACL-based least privilege. Negative tests confirmed the boundary: the standard user could read a shared file but could not create or delete files in the directory.
- Assessed a macOS workstation against NIST SP 800-179 across six control areas. Weaknesses were ranked, and each deferred control was recorded with its residual-risk reason (cost or storage).
- Captured HTTP, HTTPS and DNS with `tcpdump` and showed that cleartext HTTP payloads and DNS names are visible to an on-path observer while TLS content is not. Documented NAT and resolver behaviour from observed output.
- Built a user-defined Docker bridge, verified name-based container connectivity, and compared bridge, host and none network modes for isolation, with the reasons host networking should be avoided in production.
- Ran nmap host discovery, OS fingerprinting and SYN scans on an authorised isolated subnet, then mapped each technique to MITRE ATT&CK T1046 detection and hardening responses.
- Moved a remote server to Ed25519 key-only SSH with root login disabled, verbose logging and a legal banner, confirmed in `auth.log` that password and invalid-user attempts were rejected, and classified every control as preventive, detective or corrective.
- Served Apache over TLS from a versioned Docker image, then found in review that the private key was baked into the image layers, and wrote up the fix (run-time secrets, a Dockerfile, explicit port publishing).

## Projects
| # | Project | Focus | Key tools | Frameworks |
|---|---------|-------|-----------|------------|
| 01 | [macOS Host Security Posture Assessment](01-macos-host-security-posture/) | Six-area posture review, weakness ranking, deferred-risk record | FileVault, macOS firewall, iCloud Keychain | NIST SP 800-179, NIST SP 800-53 IA-5, SC-7, SC-28, SI-3, CP-9 |
| 02 | [Linux System Setup, Hardening & Access Control](02-linux-system-hardening-access-control/) | Encrypted install, least-privilege ACLs, negative testing, auth-log review, eCryptfs | Ubuntu Server, `setfacl`, `auth.log`, `apt`, eCryptfs | NIST SP 800-53 AC-3, AC-6, AU-6, SI-2, SC-28; CIS Ubuntu Linux Benchmark |
| 03 | [Linux Networking Fundamentals](03-linux-networking-fundamentals/) | Addressing, routing, NAT, DNS resolution, `tcpdump` capture analysis | `ip`, `nslookup`, `tcpdump`, pcap | MITRE ATT&CK T1040; NIST SP 800-53 SC-8, SC-20, SC-21, SI-4 |
| 04 | [Docker Container Networking](04-docker-container-networking/) | User-defined bridge, host and none modes, isolation trade-offs | Docker Engine, `docker exec` | NIST SP 800-53 SC-7, AC-4, SC-39, CM-7; CIS Docker Benchmark |
| 05 | [Nmap Service Discovery](05-nmap-service-discovery/) | Subnet discovery, OS fingerprinting, SYN scanning, detection | nmap | MITRE ATT&CK T1046; NIST SP 800-53 RA-5, SI-4 |
| 06 | [Containerised Apache Web Server with TLS](06-apache-container-tls/) | Container web server, self-signed TLS, image versioning, secrets in images | Docker, Apache httpd, OpenSSL | NIST SP 800-53 SC-8, SC-12, SC-17, CM-2; CIS Docker Benchmark |
| 07 | [SSH Key Authentication and sshd Hardening](07-ssh-key-auth-hardening/) | Key-only SSH, root login off, verbose logging, banner, control classification | OpenSSH, `ssh-keygen`, rsyslog, `auth.log` | NIST SP 800-53 IA-2, IA-5, AC-6(2), AC-8, AU-3; MITRE ATT&CK T1110; CIS Ubuntu Benchmark |

The skills matrix is in [docs/SKILLS.md](docs/SKILLS.md).

## Skills demonstrated
- **Offensive and reconnaissance:** nmap host discovery, port and service scanning, OS fingerprinting, SYN scanning, on-path traffic observation with `tcpdump`
- **Defensive and detection:** auth-log review, packet-capture analysis, scan detection, container network segmentation, monitoring recommendations
- **Linux and endpoint hardening:** full-disk and directory encryption (LVM, eCryptfs), POSIX ACLs, account and group management, patch management, macOS FileVault, firewall and password policy
- **Network:** IP addressing and subnetting, routing, NAT, DNS resolution and resolver configuration, ICMP and HTTP troubleshooting, pcap analysis
- **Containers:** Docker user-defined bridges, network modes (bridge, host, none), container isolation, image versioning, keeping secrets out of images, CIS Docker Benchmark alignment
- **Identity and cryptography:** SSH public key authentication (Ed25519), sshd hardening, PAM, TLS with OpenSSL and self-signed X.509 certificates
- **GRC and frameworks:** NIST SP 800-53 and SP 800-179 control mapping, MITRE ATT&CK, CIS Benchmarks, risk-acceptance records
- **Tooling:** `ip`, `tcpdump`, nmap, Docker, `setfacl`, `apt`, Markdown and pandoc, asciinema terminal recordings
- **Web application security:** challenge categories only (XSS, authentication bypass, IDOR, sensitive data exposure, misconfiguration)

## Ethics & scope
All testing was performed on virtual machines and virtual networks built for this work, or on public test services for connectivity checks (example.com, ifconfig.me, Google public DNS). Scanning was limited to the author's own private test subnet. No unauthorised systems were accessed. Captures and recordings were sanitised: the author's public addresses were replaced with RFC 5737 documentation addresses, and account identifiers were removed. Screenshots that showed the author's name, account names, a typed credential or a public address were withheld rather than edited; each project README says what was withheld.

## Use
Shared for professional evaluation. All rights reserved; see [LICENSE](LICENSE).
