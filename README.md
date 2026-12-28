# IPv6 Security Lab
**Mihailo Todorović** · School of Electrical Engineering, University of Belgrade · 2026

**How do you tell whether a packet changed a system?** In my undergraduate thesis, I compared packet captures with routing tables, neighbor entries, kernel counters, service responses and Windows event logs. The study covered five areas of IPv6 security in a dual-stack laboratory.

## Laboratory design

![Four Linux containers connected by two experimental bridges and a separate management network](assets/topology.svg)

*Redrawn from thesis figure 4.3.1 and defense slide 4. Dashed links represent management traffic. Chapter 9 added a Windows guest to the LAN through a TAP interface.*

I designed the two-segment network and automated its initial configuration with Bash, Docker and Containerlab. The Kali test node and Linux client shared a LAN. A Linux router connected them to a server on a simulated WAN. The client had a configured IPv6 address and learned its default router through Router Advertisements.

The [architecture and address plan](docs/architecture.md) records the original node names, bridge ports, addressing and routing behavior.

## Engineering work

- **Infrastructure:** I used separate container images for the test node, endpoints and router. The original [endpoint Dockerfile](reference/Dockerfile.endpoint), [router Dockerfile](reference/Dockerfile.router) and [radvd configuration](reference/radvd.conf) are included unchanged.
- **Automation:** The original startup script established the bridges, deployed the topology, checked the learned default route and verified routed IPv6 connectivity. A separate script attached the Windows guest for the implementation study.
- **Python and packet analysis:** The [inventory of 15 Scapy scripts](docs/scripts.md) connects each research question to the endpoint or network evidence examined. I used tcpdump and Wireshark to compare traffic with system behavior.

## Selected findings

| Research area | Evidence and limits |
| --- | --- |
| First-hop trust | Separate trials changed client routes, neighbor entries and configuration. |
| Header processing | The destination accepted traffic missed by the tested inspection rules. |
| Resource pressure | Reassembly memory rose from 0 to 547,360 bytes. The trial did not establish an outage. |
| Dual-stack policy | An IPv4 rule recorded three dropped packets totaling 180 bytes. The same HTTP service remained reachable over IPv6. |
| Windows implementation | A stop code and system log documented an availability impact for CVE-2024-38063. The study did not demonstrate arbitrary code execution. |

![Reassembly measurements transcribed from thesis figure 7.2.1](assets/results.svg)

[Research method and evidence](docs/research.md) · [Academic sources and measurements](academic/README.md) · [Publication scope and credits](THIRD_PARTY_NOTICES.md)

This portfolio presents selected material from the original study. It does not include a deployable copy of the lab. The findings are historical observations from the thesis.
