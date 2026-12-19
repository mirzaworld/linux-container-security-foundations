# Nmap Service Discovery and Host Fingerprinting on an Isolated Subnet
> Used nmap to discover live hosts and common open TCP ports on the test subnet, fingerprinted the operating system of two hosts, and compared TCP SYN ("stealth") scanning with a full connect scan, with the detection and hardening response for each.

| | |
|---|---|
| **Domain** | Network reconnaissance, attack-surface discovery, security tooling |
| **Environment** | Ubuntu Server 24.04 VM (arm64) on a UTM NAT network, 192.168.64.0/24 |
| **Tools** | nmap 7.94 (`-F`, `-O`, `-sS`), sudo |
| **Frameworks** | MITRE ATT&CK T1046 (Network Service Discovery); NIST SP 800-53 RA-5 (vulnerability monitoring and scanning), SI-4 (system monitoring) |

## Executive summary
Discovery scanning shows an attacker, or a defender doing attack-surface review, which hosts are reachable and which services they expose. The test scanned its own virtual subnet with nmap, identified the gateway and the VM, and tested OS fingerprinting and SYN scanning. OS detection worked against the VM and failed against the hypervisor's NAT gateway, and a SYN scan was run against the same two targets for comparison. The main lesson is that discovery is cheap and noisy, so the defence is to reduce what is exposed and to make scanning visible to monitoring.

## Objectives and scope
- Discover live hosts and common open TCP ports on the test subnet.
- Fingerprint the operating system of a host that accepts probes, and explain a failure.
- Compare a SYN scan with a connect scan, and explain why SYN scanning is used.
- Describe how defenders detect and limit this activity.

Scope: the author's own virtual network only (192.168.64.0/24, a private NAT range). No external hosts were scanned.

## Methodology
1. **Subnet discovery and fast port scan.** Scanned the VM's /24 with the fast option (`-F`, top 100 ports):
   ```bash
   sudo nmap -F 192.168.64.0/24
   ```
2. **OS fingerprinting.** Ran OS detection (`-O`) against the gateway and the VM:
   ```bash
   sudo nmap -O 192.168.64.1
   sudo nmap -O 192.168.64.4
   ```
3. **SYN ("stealth") scan.** Sent SYN probes to the VM and to the gateway and compared the replies:
   ```bash
   sudo nmap -sS 192.168.64.4
   sudo nmap -sS 192.168.64.1
   ```
   In a SYN scan, nmap sends a SYN and reads the reply: SYN/ACK means open, RST means closed, and no reply usually means filtered. It never completes the three-way handshake.

## Findings and results
- **Subnet scan.** Enumerated the live hosts on the /24 and their common open TCP ports (Figure 1).
- **OS detection, gateway (192.168.64.1).** Failed. The writeup attributes this to the hypervisor's virtual NAT device, which filters the TCP probes that OS detection depends on. This is a plausible explanation, not a verified one.
- **OS detection, VM (192.168.64.4).** Succeeded, but the match is wrong in version. nmap reported a Linux 2.6.x fingerprint (`OS details: Linux 2.6.32`, Figure 2), while the VM runs Ubuntu 24.04 with kernel 6.8. OS detection is a fingerprint estimate based on TCP/IP behaviour, not a version check.
- **SYN scan.** Run against both targets for comparison. The output is shown in Figure 3.

![Subnet scan with fast port list](assets/nmap-subnet-scan-fast.png)
*Figure 1. Subnet discovery with `nmap -F` across 192.168.64.0/24.*

![OS detection result](assets/nmap-os-detection.png)
*Figure 2. `nmap -O` against the gateway (no OS match) and against the VM (Linux 2.6.32 fingerprint).*

![SYN scan result](assets/nmap-syn-scan.png)
*Figure 3. `nmap -sS` (SYN scan) against the VM and the gateway.*

## Detection and mitigation
- **Detection (MITRE ATT&CK T1046).**
  - Port sweeps and SYN bursts from one source appear in firewall logs as bursts of dropped or reset connections.
  - Network IDS rules (for example Suricata or Snort "port scan" detections) flag sweeps. These detections do not depend on whether the scan completes the handshake.
- **Mitigation.**
  - Default-deny host firewall. Expose only the ports that are needed. On macOS, enable the firewall and stealth mode (see project 01).
  - Keep services patched and remove unused listeners (`ss -tulpn` on Linux shows what is listening).
  - Segment networks so that discovery from one VLAN or container bridge cannot reach everything (see project 04).
  - Run authorised internal scans on a schedule (RA-5) and compare results against the approved service list.

## Lessons learned
- **"Stealth" is relative.** A SYN scan avoids completing the TCP handshake, so it can avoid application-level logs. It does not avoid network sensors. The writeup's statement that IDS systems "usually log only fully established connections" is an oversimplification: SYN scans are among the most common IDS signatures. Defenders should not rely on handshake avoidance for concealment.
- **OS detection is an estimate.** A fingerprint match is a hypothesis to confirm (for example, with a banner check or a version query). The original writeup described the VM as Linux kernel 5.x, but the screenshot shows a 2.6.32 fingerprint on a VM running kernel 6.8. The match was wrong, which is the reason to treat it as an estimate.
- **A failed scan is information.** The gateway's silence to OS detection shows that a hypervisor NAT device filters probes. Failure to fingerprint a host does not mean it is absent or safe.
- **Scope discipline.** Discovery was limited to the author's own virtual network. The same commands against a network without authorisation would be unlawful, so authorisation is part of the method, not an afterthought.

## Skills demonstrated
nmap, host discovery, port scanning, service enumeration, OS fingerprinting, SYN scanning, reconnaissance methodology, MITRE ATT&CK T1046, NIST SP 800-53 RA-5 and SI-4, scan detection and attack-surface reduction
