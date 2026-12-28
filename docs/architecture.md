# Original laboratory architecture

[Project overview](../README.md) · [Research evidence](research.md)

![Four containers, two experimental bridges and the management network](../assets/topology.svg)

## Experimental environment

The thesis reports Kali GNU/Linux Rolling 2025.4 in a virtual machine, Docker 27.5.1 and Containerlab 0.78.2. Four containers shared the host kernel but had separate network namespaces. Containerlab defined four Linux nodes and two bridge nodes. The simulated WAN was internal. The separate management network used automatic subnet allocation. IPv6 was disabled on each container's management interface (eth0).

## Address plan

Thesis table 4.3.1 and the original topology specify five virtual Ethernet links with MTU 1500. Fixed MAC addresses assigned to these virtual interfaces produced stable link-local addresses through modified EUI-64.

| Node | Interface | Bridge / port | IPv4 | IPv6 ULA |
|---|---|---|---|---|
| attacker | eth1 | br-ipv6lab / a-port | 10.0.1.3/24 | fd00:1::3/64 |
| victim | eth1 | br-ipv6lab / v-port | 10.0.1.2/24 | fd00:1::2/64 |
| router | eth1 | br-ipv6lab / r-port | 10.0.1.1/24 | fd00:1::1/64 |
| router | eth2 | br-ipv6wan / rw-port | 10.0.2.1/24 | fd00:2::1/64 |
| server | eth1 | br-ipv6wan / s-port | 10.0.2.2/24 | fd00:2::2/64 |

| Virtual interface | Assigned MAC | IPv6 link-local |
|---|---|---|
| attacker / eth1 | aa:c1:ab:a8:bb:ee | fe80::a8c1:abff:fea8:bbee |
| victim / eth1 | aa:c1:ab:a5:78:cf | fe80::a8c1:abff:fea5:78cf |
| router / eth1 | aa:c1:ab:2a:01:db | fe80::a8c1:abff:fe2a:1db |
| router / eth2 | aa:c1:ab:2a:02:db | fe80::a8c1:abff:fe2a:2db |
| server / eth1 | aa:c1:ab:5e:72:01 | fe80::a8c1:abff:fe5e:7201 |

## Baseline routing

- **router** forwarded IPv4 and IPv6 between connected segments and ignored Router Advertisements. The [original radvd configuration](../reference/radvd.conf) advertised on eth1 at intervals of 450–600 seconds with medium preference and a 1,800 second default lifetime.
- **victim** had an explicitly assigned ULA. Router Advertisement acceptance and address autoconfiguration were enabled. The baseline advertisement contained no prefix block. The client learned its default route through the router's LAN link-local address. Its IPv4 route to 10.0.2.0/24 used 10.0.1.1.
- **attacker** had explicit routes to the WAN via 10.0.1.1 and fd00:1::1. **server** had return routes to the LAN via 10.0.2.1 and fd00:2::1. Both disabled Router Advertisement acceptance and autoconfiguration.

The original startup check waited for the expected link-local next hop on the client and verified IPv6 reachability to the server.

## Chapter 9 extension

A separate QEMU Windows guest used tap-win on br-ipv6lab and the configured address fd00:1::4/64. It was outside the four-container baseline shown in the thesis diagram. The guest had its own kernel. Some trials temporarily changed baseline settings.
