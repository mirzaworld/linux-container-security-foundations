# Docker Container Networking: Bridge, Host and None Modes
> Built a user-defined Docker bridge network, ran two containers on it and tested name-based connectivity, then compared bridge, host and none network modes for isolation, attack surface and operational trade-offs.

| | |
|---|---|
| **Domain** | Container security, network segmentation, workload isolation |
| **Environment** | Ubuntu Server 24.04 VM (arm64) running Docker Engine; Alpine base images |
| **Tools** | `docker network create`, `docker network ls`, `docker run` (`--network`, `-dit`), `docker exec`, `docker ps`, `ping`, `apt` |
| **Frameworks** | NIST SP 800-53 SC-7 (boundary protection), AC-4 (information flow enforcement), SC-39 (process isolation), CM-7 (least functionality); CIS Docker Benchmark (container runtime: do not share the host network namespace) |

## Executive summary
Docker's network mode decides how far a container's compromise can travel. A user-defined bridge (`labnet`) gives containers their own network segment and name-based service discovery, with traffic between them still unrestricted by default. Host mode removes the network boundary entirely. None mode removes networking, which is the strongest isolation and the least useful. The lab confirmed name-based connectivity on the user-defined bridge and showed why host mode should be avoided in production.

## Objectives and scope
- Create a user-defined bridge network and run containers on it.
- Verify container-to-container connectivity by name.
- Explain the isolation difference between the default bridge and a user-defined bridge.
- Describe the security effect of host and none network modes.

Scope: containers on one Docker host inside a VM. No registry or external service was exposed.

## Methodology
1. **Create a segment.** Created a user-defined bridge network and listed networks:
   ```bash
   docker network create labnet
   docker network ls
   ```
2. **Run two containers on it.** Started two Alpine containers attached to `labnet`:
   ```bash
   docker run -dit --name containerA --network labnet alpine sh
   docker run -dit --name containerB --network labnet alpine sh
   docker ps
   ```
3. **Test connectivity by name.** From `containerA`, pinged `containerB` by its container name:
   ```bash
   docker exec -it containerA ping -c 3 containerB
   ```
4. **Host network mode.** Ran a container on `--network host`, installed Apache and an SSH server inside it, and checked the service locally:
   ```bash
   docker run -dit --name containerC --network host alpine sh
   docker exec -it containerC sh
   apk add --no-cache apache2 openssh curl net-tools
   curl localhost
   ```
5. **None network mode.** Ran a container with no network and tried to reach an external name:
   ```bash
   docker run -dit --name containerD --network none alpine sh
   docker exec -it containerD ping google.com
   ```
6. **Clean up.** Removed the test containers and the network.

## Findings and results
- **Custom bridge.** `labnet` was created and both containers joined it. Both could be reached by name. Docker's embedded DNS resolved `containerB` from `containerA` to its address on the bridge (Figure 1).
- **Host mode.** The container shared the host's network stack. Apache was installed inside the container and answered `curl localhost` with its default page. Because the container used the host network, its listening sockets belonged to the host's network namespace and needed no port mapping (Figure 2).
- **None mode.** The container had no network device or route out. Resolving an external name failed with `bad address`, because there was no DNS path out (Figure 3).

![Two containers on the custom bridge and name-based ping](assets/containers-running-and-ping-by-name.png)
*Figure 1. Containers attached to `labnet` and listed by `docker ps`; `containerA` reaches `containerB` by name.*

![Host-network container serving Apache](assets/host-network-container-apache.png)
*Figure 2. Container on the host network stack with Apache and SSH installed; `curl localhost` returns the Apache page.*

![None-network container](assets/none-network-container.png)
*Figure 3. Container with no network mode: an external name does not resolve.*

*Evidence note: the bridge-creation screenshot is withheld from this public copy because it shows the author's name in a recording command. The Part 2 terminal recording is included, with its header and handles sanitised: [`assets/part2-docker-terminal-session.cast`](assets/part2-docker-terminal-session.cast).*

## Default bridge versus user-defined bridge

| Property | Default bridge (`docker0`) | User-defined bridge (`labnet`) |
|---|---|---|
| Name-based discovery | Not available. Containers reach each other by IP only, or through legacy `--link`. | Embedded DNS resolves container names. |
| Segment | All containers on the default bridge share one layer-2 segment. | Only containers attached to the network share it. |
| Isolation from other networks | Limited to the default segment. | Separate subnet, separate iptables rules, separate DNS scope. |
| Recommended use | Legacy and quick tests. | Application stacks and anything with a security boundary. |

**Correction to the original working.** The writeup stated that containers on the default bridge "can resolve" each other. On Docker's default bridge, containers can reach each other by IP but not by name, and the embedded DNS service is available only on user-defined networks. The segmentation point stands.

## Detection and mitigation
- **Detection.** Log container start events (`docker events`) and network attachments. Alert on containers attached to `host` or `none` unexpectedly. Monitor for port scanning and lateral movement between containers on the same bridge.
- **Mitigation (SC-7, AC-4).**
  - Use a user-defined bridge per application tier, and attach only the containers that need to talk.
  - Apply default-deny firewall rules between networks where the platform allows it.
  - Use TLS or mutual TLS for container-to-container traffic. For multi-host deployments, use an encrypted overlay or a service mesh.
- **Mitigation (CM-7, CIS Docker Benchmark).** Do not use `--network host` for application containers, because it removes the network namespace boundary. Use `none` for offline batch work, data processing and malware analysis. Drop unneeded capabilities.
- **Mitigation (SC-39).** Give each container least privilege. A compromised container on a shared bridge can scan its neighbours, so treat every container as a potential threat to the others.

## Lessons learned
- **Network mode is a security control.** The mode decides what a compromise can reach, so choose it as deliberately as the image.
- **Host mode is convenient and costly.** Port mapping disappears, and so does the boundary. A compromised host-mode container has the host's interfaces.
- **None mode is strong but narrow.** It suits work that needs no network. Package installs, API calls and log shipping need a network, so plan volumes or a later attachment.
- **Name discovery depends on the network type.** Use user-defined networks, and verify behaviour with tests rather than assumptions.

## Skills demonstrated
Docker networking, user-defined bridges, container network modes (bridge, host, none), container-to-container connectivity testing, container isolation analysis, Alpine and Ubuntu images, `docker exec` troubleshooting, CIS Docker Benchmark alignment, NIST SP 800-53 SC-7, AC-4, SC-39 and CM-7 mapping
