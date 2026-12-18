# Linux Networking Fundamentals: Addressing, Routing, DNS and Packet Capture
> Mapped a Linux VM's interfaces, addressing, default route, DNS resolution and name resolution, showed how NAT changes the visible address, and captured HTTP, HTTPS and DNS traffic with `tcpdump` to see what an observer on the path can and cannot read.

| | |
|---|---|
| **Domain** | Network security fundamentals, network troubleshooting, traffic analysis |
| **Environment** | Ubuntu Server 24.04 VM (arm64) on a UTM NAT network: VM 192.168.64.4/24, gateway 192.168.64.1 |
| **Tools** | `ip` (`addr`, `route`), `ping`, `curl`, `nslookup`, `hostnamectl`, `/etc/hosts`, `lynx`, `tcpdump`, Wireshark-compatible pcap |
| **Frameworks** | MITRE ATT&CK T1040 (Network Sniffing), NIST SP 800-53 SC-8 (transmission confidentiality), SC-20 / SC-21 (secure name resolution), SI-4 (system monitoring) |

## Executive summary
The VM was walked through its network stack from the bottom up: interfaces and addresses, the route to the internet, the name-resolution path, and the packets that leave the host. Outbound connectivity was confirmed with HTTP, even though ICMP to the gateway was not answered. A packet capture showed that HTTP payloads are readable in cleartext, HTTPS payloads are not, and DNS queries reveal every name looked up. These are the observations that matter for monitoring and for deciding what must be encrypted.

## Objectives and scope
- Identify interfaces, addresses, subnet and the default route on a Linux host.
- Explain loopback, gateway and NAT behaviour from observed output.
- Change DNS resolution and observe the query transport.
- Capture and filter HTTP, HTTPS and DNS with `tcpdump`, and state what each protocol exposes.

Scope: one VM on a private virtual network. The only external destinations were public test services (example.com, ifconfig.me, Google public DNS and a university website).

## Methodology
1. **Interfaces and addresses.** Listed interfaces in brief and detailed form:
   ```bash
   ip -br addr
   ip addr show
   ip -4 addr show dev enp0s1
   ```
2. **Default route.** Filtered the routing table to the default entry:
   ```bash
   ip route | grep default
   ```
3. **Change the address within the subnet (runtime only).**
   ```bash
   sudo ip addr add 192.168.64.8/24 dev enp0s1
   sudo ip addr del 192.168.64.4/24 dev enp0s1
   ```
4. **Gateway reachability.** Pinged the gateway, then tested outbound HTTP with `curl -I http://example.com`.
5. **Name resolution.** Ran `nslookup www.google.com` with the default resolver, then with `8.8.8.8`.
6. **Browser-level view of NAT.** Loaded `ifconfig.me` from a text browser (`lynx`) to see which address the internet sees.
7. **Capture.** Ran `tcpdump` with progressively broader filters, then wrote a combined capture and verified it by reading it back:
   ```bash
   sudo tcpdump -A port 80
   sudo tcpdump -A 'port 80 or port 443 or port 53' -w tcpdump-http-https-dns-capture.pcap
   tcpdump -r tcpdump-http-https-dns-capture.pcap
   ```

## Findings and results

**Interfaces and routing.** Four interfaces were present: loopback (`lo`), the VM's NIC (`enp0s1`, 192.168.64.4/24), the Docker bridge (`docker0`, 172.17.0.1/16) and a veth pair (`vethc6cc6e8@if2`). The default route goes via 192.168.64.1 on `enp0s1`, learned by DHCP with metric 100. The interface listings are described here; their screenshots are withheld (see the evidence note below).

**Subnet size.** A /24 leaves 2^(32-24) - 2 = 2^8 - 2 = **254** usable host addresses. The original working, (32 - 24)^2 - 2, is wrong: it evaluates to 62, not 254. The portfolio copy uses the correct expression, and the answer is unchanged.

**Gateway.** ICMP to the gateway (192.168.64.1) received no reply. ICMP to the VM's own address (192.168.64.4) did reply, averaging 0.197 ms. Outbound HTTP still worked: `curl -I http://example.com` returned `HTTP/1.1 200 OK`. The gateway is therefore reachable for routing while not answering ping. ICMP alone does not prove connectivity.

**Hostname and hosts file.** The hostname was changed to `labhost` with `hostnamectl set-hostname`, and the change was verified with `hostnamectl`. A static `/etc/hosts` entry mapped the name `third` to a test address, and `ping -c 5 third` got no reply. Name resolution succeeded but the host did not answer.

**DNS.** The default resolver is the systemd-resolved stub at 127.0.0.53. After the resolver was changed to 8.8.8.8, `nslookup` queries went to the public resolver. DNS queries use UDP port 53. TCP port 53 is used for large responses and zone transfers.

**NAT.** `lynx` loaded `ifconfig.me` over HTTP (TCP port 80). The page reported the public address of the NAT gateway, which is different from the VM's private address. The lookup of `ifconfig.me` itself used DNS first (UDP 53), so a second protocol is involved. The public address is not reproduced in this copy.

**Capture.** The combined filter captured 53 packets over about 15 seconds of browsing and lookups:
- DNS queries (A and AAAA) for `ifconfig.me` and `www.university01.edu` to 8.8.8.8, and their replies.
- An HTTP `GET /` to `ifconfig.me` on port 80 with its `200 OK` response, readable in ASCII with `-A`.
- TCP sessions to port 443 whose payloads are TLS and therefore unreadable.

![Change of VM address](assets/change-vm-ip-address.png)
*Figure 1. Runtime address change within the subnet (`ip addr add` and `ip addr del`).*

![Gateway route](assets/gateway-route.png)
*Figure 2. Routing table showing the default route via the gateway, learned by DHCP.*

![Ping to gateway and own address](assets/ping-gateway-and-own-address.png)
*Figure 3. ICMP results (no reply from the gateway, replies from the VM's own address) and an HTTP 200 response from `example.com`.*

![Hostname before change](assets/hostname-before-change.png)
*Figure 4. `hostnamectl` before the change.*

![hostnamectl after change](assets/hostnamectl-after-change.png)
*Figure 5. `hostnamectl` after the change to `labhost`.*

![Resolver set to 8.8.8.8 and nslookup](assets/nslookup-public-resolver.png)
*Figure 6. Resolver changed to 8.8.8.8 and an `nslookup` query answered by the public resolver.*

![tcpdump HTTP and HTTPS](assets/tcpdump-http-https.png)
*Figure 7. `tcpdump` capture of HTTPS sessions on port 443. The payloads are TLS and are not readable.*

![tcpdump HTTPS and DNS](assets/tcpdump-https-dns.png)
*Figure 8. `tcpdump -A port 53`: DNS queries and answers for the lookups in this test.*

The capture is included as [`captures/tcpdump-http-https-dns-capture.pcap`](captures/tcpdump-http-https-dns-capture.pcap). The terminal recording is in [`assets/part1-networking-terminal-session.cast`](assets/part1-networking-terminal-session.cast). Both were sanitised: the author's public address in the HTTP response body and in the recording was replaced with the documentation address `198.51.100.201`, and the file name and host handle were replaced.

*Evidence note: 12 of the 26 screenshots from this project are withheld from this public copy. They show the author's name in a recording command, a third-party test address, or the author's public address. These include the interface listings, the subnet calculation, the default-resolver view, the hosts-file ping, the `lynx` page, the cleartext `tcpdump -A` output and the pcap write. The commands and results are described in the text above.*

## Detection and mitigation
- **Detection (MITRE ATT&CK T1040).** Passive capture on a monitored segment shows cleartext HTTP, DNS queries and their answers. Use this to find unexpected plaintext services and unusual DNS lookups. Zeek or Suricata produce these as logs.
- **Mitigation (SC-8).** Serve everything over HTTPS with HSTS, so that a path observer sees only TLS metadata. Refuse cleartext HTTP for sensitive services.
- **Mitigation (SC-20 / SC-21).** Use a trusted, monitored resolver. Consider DNS over TLS or DNS over HTTPS where the platform supports it. Log resolver queries.
- **Mitigation (name resolution).** `/etc/hosts` entries silently override DNS. Keep them under change control and check them during host reviews.
- **Mitigation (monitoring, SI-4).** Capture only what is needed, use BPF filters, and handle pcaps as sensitive data because payloads can include credentials.

## Lessons learned
- **Check the protocol that matters.** A gateway that does not answer ping can still route traffic. `curl` proved what ICMP could not.
- **Runtime changes do not persist.** `ip addr add/del` changes last only until reboot. Persistent addressing belongs in the netplan configuration.
- **Cleartext protocols expose content.** `tcpdump -A` made the HTTP body and headers readable. The same capture showed TLS only as metadata.
- **Scope captures with filters.** BPF filters such as `port 80 or port 443 or port 53` keep captures small and relevant.
- **Check the working, not just the answer.** The original host-count working was wrong even though the final number was right. Subnet arithmetic should be written as 2^(32 - prefix) - 2 and checked.

## Skills demonstrated
Linux networking (`ip`, routing, DHCP, NAT), subnetting, DNS resolution and resolver configuration, `/etc/hosts`, `hostnamectl`, ICMP and HTTP troubleshooting, `tcpdump` with BPF filters, pcap analysis, MITRE ATT&CK T1040, NIST SP 800-53 SC-8, SC-20, SC-21 and SI-4
