# Original Python research inventory

The original directory contained 15 Python files (384 lines including comments and whitespace). The table describes their research questions and the evidence relevant to each. File counts do not measure independent findings. The implementations remain private.

| Original filename | Research purpose | Evidence to examine |
|---|---|---|
| neighbor_cache_poison.py | Neighbor mapping integrity | Client neighbor table |
| redirect_spoof.py | Next-hop selection | Route lookup |
| rogue_ra_router.py | Default router trust | Default route |
| rogue_ra_prefix.py | Prefix acceptance | Address list |
| rogue_ra_mtu.py | Link MTU configuration | Interface state |
| rogue_ra_dns.py | Resolver configuration | Resolver state |
| rogue_dhcpv6_server.py | Configuration source trust | Assigned parameters |
| ipv6_source_spoof.py | Source identity assumptions | Source attribution in traces |
| eh_filter_bypass.py | Extension header inspection | Filter decision versus delivery |
| ra_guard_bypass.py | Router advertisement classification | Policy decision and host state |
| frag_dpi_bypass.py | Fragment inspection coverage | Endpoint interpretation |
| fragment_reassembly_exhaust.py | Reassembly resource pressure | Memory and kernel counters |
| packet_too_big_spoof.py | Path MTU integrity | Cached path MTU |
| cve-2024-38063.py | Published Windows vulnerability case | Guest logs |
| cve-2024-38063-burst.py | Virtualized variant of the same case | Guest availability and stop code |

The Windows variants concern one disclosed issue. Thesis reference 36 credits prior work by ynwarcs. This inventory makes no claim of independent discovery or sole authorship of all implementations. Some thesis trials used external tools, so the inventory does not map one-to-one to the five chapters.
