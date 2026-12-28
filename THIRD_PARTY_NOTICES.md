# Scope, sources and attribution

The original project directory contained 29 regular files. Three are reproduced byte for byte under reference/. The remaining files are described below. The [academic index](academic/README.md) identifies the underlying evidence.

| Original material | Portfolio treatment and reason |
|---|---|
| Dockerfile.endpoint, Dockerfile.router, configs/radvd.conf | Included unchanged under reference/ for inspection. |
| ipv6-security.clab.yml | Documented through the diagram and address plan. The original depends on the private scripts mount and test image. |
| Dockerfile.attacker | Omitted with the operational test environment. |
| lab-up.sh, win-up.sh | Described in the architecture notes. The originals modify host network resources and depend on private lab components. |
| scripts/ (15 files) | [Purpose and evidence inventory](docs/scripts.md) only. Operational implementations and code of unresolved provenance remain private. |
| clab-ipv6sec/ (7 files) | Excluded generated CA key and certificate, SSH authorization file, Ansible and Nornir inventories, topology export and runtime state. |
| External Windows materials | Excluded VM disk, installation media and three local CMD helpers because of redistribution rights, local configuration and privacy. |
| External captures and archives | Excluded three unreviewed PCAP files and the original project archive containing private runtime material. |
| Academic source files | Original PDFs, editable drafts, screenshots, recordings and embedded artwork remain private pending rights and privacy review. |

The SVG topology restates figure 4.3.1 and defense slide 4. The measurement chart and CSV transcribe reported values. These presentation materials, Markdown files and ignore rules were prepared for this portfolio.

The study used Docker, Containerlab, Alpine Linux, Kali Linux, Windows, QEMU, Scapy, THC-IPv6, tcpdump, Wireshark, radvd and nftables. No software distributions or VM images are included. Thesis reference 36 credits prior work by ynwarcs on CVE-2024-38063. No claim of discovery is made.

The three configuration files have no explicit license headers. No new license has been assigned. Authorship, applicable third-party terms and institutional permissions require confirmation before wider distribution.
