# Multi-Site Enterprise Network Lab (Cisco Packet Tracer)

A two-site enterprise network built and verified in Cisco Packet Tracer 9.0.1: a redundant HQ campus (Layer 2 and Layer 3 redundancy, routing, NAT, Layer 2 security) plus a routed branch office. I built it phase by phase, tested each phase, and then injected faults to practise troubleshooting.

**Author:** Humayun Kabir, Ottawa, ON | [LinkedIn](https://linkedin.com/in/networkhk)

**Certifications used:** Cisco CCNA (200-301)

## What this lab demonstrates

- Three VLANs with trunking, a native VLAN kept separate from user traffic, and an LACP EtherChannel between distribution switches
- Rapid PVST+ with root placement split across the two distribution switches for load sharing
- HSRP first-hop redundancy aligned with spanning-tree roots
- Single-area OSPFv2 with a default route originated at the edge router
- DHCP through a relay (`ip helper-address`) to a central server
- NAT/PAT for HQ and branch hosts
- Layer 2 and management hardening: DHCP snooping, Dynamic ARP Inspection, port security, SSH-only management restricted to a management subnet, unused ports shut down
- Troubleshooting of eight injected faults, each documented with symptom, diagnosis, cause, and fix

## Topology

![Topology](docs/topology.png)

*TODO: export the final topology from Packet Tracer (with interface names and IP addresses visible) and save it as `docs/topology.png`.*

| Device | Packet Tracer model | Role |
|---|---|---|
| ISP | 2911 | Simulated internet (loopback 198.51.100.1/32) |
| HQ-R1 | 2911 | HQ edge router: OSPF, default route, NAT/PAT |
| DS1, DS2 | 3650-24PS | Distribution layer: Layer 3 switches, HSRP, OSPF |
| AS1 | 2960 | HQ access switch |
| BR1 | 2911 | Branch router |
| BS1 | 2960 | Branch switch (Layer 2 only) |
| PC1, PC-Admin, PC-BR, SRV1 | PC / Server | Test hosts (SRV1 runs DHCP) |

## Addressing

| Device | Interface | Address |
|---|---|---|
| ISP | Gi0/0 | 203.0.113.1/30 |
| ISP | Loopback0 | 198.51.100.1/32 |
| HQ-R1 | Gi0/0 (to ISP) | 203.0.113.2/30 |
| HQ-R1 | Gi0/1 (to DS1) | 10.0.0.1/30 |
| HQ-R1 | Gi0/2 (to DS2) | 10.0.0.5/30 |
| DS1 | Gi1/0/1 (to HQ-R1) | 10.0.0.2/30 |
| DS1 | Vlan10 / Vlan20 / Vlan99 | 192.168.10.2/24, 192.168.20.2/24, 192.168.99.2/24 |
| DS2 | Gi1/0/1 (to HQ-R1) | 10.0.0.6/30 |
| DS2 | Gi1/0/2 (to BR1) | 10.0.0.9/30 |
| DS2 | Vlan10 / Vlan20 / Vlan99 | 192.168.10.3/24, 192.168.20.3/24, 192.168.99.3/24 |
| AS1 | Vlan99 | 192.168.99.11/24 (gateway 192.168.99.1) |
| BR1 | Gi0/0 (to DS2) | 10.0.0.10/30 |
| BR1 | Gi0/1 (branch LAN) | 172.16.1.1/24 |
| SRV1 | NIC | 192.168.20.10/24 (gateway 192.168.20.1) |
| PC-Admin | NIC | 192.168.99.50/24 (gateway 192.168.99.1) |
| PC-BR | NIC | 172.16.1.10/24 (gateway 172.16.1.1) |
| PC1 | NIC | DHCP, 192.168.10.0/24 (gateway 192.168.10.1) |

**VLANs:** 10 Users (192.168.10.0/24), 20 Servers (192.168.20.0/24), 99 Management (192.168.99.0/24), 999 unused native VLAN. The HSRP virtual IP is `.1` in each VLAN.

## Design decisions

- **Spanning tree:** Rapid PVST+. DS1 is root for VLANs 10 and 99, and DS2 is root for VLAN 20. The HSRP active gateway matches the root for each VLAN so traffic doesn't take an extra hop.
- **EtherChannel:** Po1 (LACP, `Gi1/0/23-24`) between DS1 and DS2, carrying VLANs 10, 20, and 99 with native VLAN 999.
- **HSRP:** DS1 is active for VLANs 10 and 99, DS2 for VLAN 20 (priority 110, preempt on both).
- **Routing:** OSPF process 1, area 0, on the routed /30 links. HQ-R1 originates the default route (`default-information originate`). VLAN-facing interfaces are passive.
- **NAT:** PAT on HQ-R1 (`Gi0/0` outside, `Gi0/1` and `Gi0/2` inside) for the HQ and branch subnets.
- **DHCP:** SRV1 serves VLAN 10 through `ip helper-address` on the DS SVIs.
- **Security:** DHCP snooping and DAI on VLAN 10 (uplinks trusted), sticky port security with a maximum of one MAC and `shutdown` violation mode on access ports, SSHv2 only with a VTY access list for the management subnet, and unused ports shut down in VLAN 999.

## How to verify

| Check | Command | Expected result |
|---|---|---|
| EtherChannel | `show etherchannel summary` (DS1) | `Po1(SU)` with `Gi1/0/23(P)` and `Gi1/0/24(P)` |
| Trunks | `show interfaces trunk` (DS1) | `Po1` and `Gi1/0/3` trunking, native VLAN 999, VLANs 10,20,99 |
| Spanning tree | `show spanning-tree vlan 10` (DS1) | "This bridge is the root" |
| HSRP | `show standby brief` (DS1) | Active for groups 10 and 99, Standby for 20 |
| OSPF | `show ip ospf neighbor` (HQ-R1) | DS1 (2.2.2.2) and DS2 (3.3.3.3) in `FULL` |
| Routing | `show ip route ospf` (HQ-R1) | VLAN subnets and 172.16.1.0/24 |
| NAT | `show ip nat translations` (HQ-R1) after `ping 198.51.100.1` from PC1 | Inside local translated to 203.0.113.2 |
| DHCP snooping | `show ip dhcp snooping binding` (AS1) | PC1 binding on `Fa0/1` |
| Port security | `show port-security interface fa0/1` (AS1) | `Secure-up`, one sticky MAC |
| SSH | `ssh -l admin 192.168.99.2` from PC-Admin | Login prompt and banner (refused from PC1) |
| Branch | `ping 198.51.100.1` from PC-BR | Replies |

*TODO: add screenshots of the key outputs under `docs/screenshots/` and link them here.*

## Troubleshooting log

Problems I hit while building the lab, followed by faults I injected on purpose.

### Real problems during the build

| Symptom | Diagnosis | Fix |
|---|---|---|
| `Po1` stuck at `SD` with member ports `(s)` on one switch and `(I)` on the other | Cabling confirmed with `show cdp neighbors`, and both running configs matched | *TODO: describe the fix that actually worked (rebuilding the bundle, bouncing the ports, or changing the LACP mode)* |
| SSH closed the connection immediately after connecting | `show ip ssh` showed SSH disabled: no RSA keys, because the `modulus` keyword wasn't accepted on this device | Generated keys with `crypto key generate rsa` and entered 2048 when prompted |
| Branch hosts could reach HQ but not 198.51.100.1 (HQ hosts could) | `tracert` stopped after HQ-R1, the PAT ACL showed no matches, and `show ip nat statistics` listed `Gi0/2` as an outside interface | Set `Gi0/2` to `ip nat inside` |
| With HQ-R1 `Gi0/1` shut down, PC1 got "Destination host unreachable" from its own gateway | DS1 had no default route but HSRP still showed it Active: HSRP doesn't track the uplink | Documented only. Interface tracking is the fix, but `track` isn't supported in this Packet Tracer version |

### Injected faults

After the build was verified, I injected eight faults one at a time, diagnosed each from the symptom, fixed it, and confirmed the result. Each one is written up with the commands, output, and screenshots in [docs/troubleshooting.md](docs/troubleshooting.md).

| # | Fault | Where | How I found it |
|---|---|---|---|
| 1 | Access port in the wrong VLAN | AS1 | `show vlan brief`, `show interfaces fa0/3 switchport` |
| 2 | VLAN missing from the trunk allowed list | AS1 | `show interfaces trunk` |
| 3 | Native VLAN mismatch | AS1 / DS1 | CDP log message, `show interfaces trunk` on both ends |
| 4 | OSPF hello-interval mismatch | HQ-R1 | OSPF adjacency log, `show ip ospf neighbor`, `show ip ospf interface` |
| 5 | HSRP virtual IP mismatch | DS2 | `%HSRP-4-DIFFVIP1` log message, `show standby brief` |
| 6 | DHCP relay missing | DS1, DS2 | PC1 APIPA address, `show running-config` on the VLAN 10 interfaces |
| 7 | DHCP snooping trust removed | AS1 | `show ip dhcp snooping` |
| 8 | Management lockout (VTY ACL) | DS1 | "Connection refused" over SSH, then `show access-lists` from the console |

## Limitations

- Packet Tracer 9.0.1 doesn't support the `track` command, so HSRP uplink tracking is described but not implemented.
- This is a simulation. Packet Tracer doesn't reproduce some real-world behaviours, so results (timings, performance effects) may differ on physical hardware.
- Some real-world effects (for example the performance problems caused by a duplex mismatch) can't be reproduced in a simulator, so the injected faults focus on ones with clear, observable symptoms.

## Repository contents

```
.
├── README.md
├── Multi-site-Enterprise-Network.pkt   # Packet Tracer project (open with Packet Tracer 9.0.1)
├── configs/                      # running-config of each device (secrets removed)
│   ├── ISP.txt
│   ├── HQ-R1.txt
│   ├── DS1.txt
│   ├── DS2.txt
│   ├── AS1.txt
│   ├── BR1.txt
│   └── BS1.txt
└── docs/
    ├── topology.png
    ├── troubleshooting.md        # eight injected faults with evidence
    └── screenshots/
```

**Opening the lab:** Download `Multi-site-Enterprise-Network.pkt` and open it in Cisco Packet Tracer 9.0.1. Click a device and use its **CLI** tab. The console doesn't ask for a login, and `enable` asks for the enable secret.

**Lab credentials:** Username `admin`, password and enable secret `Ccna!Lab2026`. They are configured on HQ-R1, DS1, DS2, AS1, and BR1 (SSH from PC-Admin works: `ssh -l admin 192.168.99.2`). The ISP router and the branch switch BS1 have no management login. These credentials are for this lab only and aren't used anywhere else.

## Skills demonstrated

VLANs and trunking, EtherChannel (LACP), Rapid PVST+, HSRP, OSPFv2, inter-VLAN routing, DHCP relay, NAT/PAT, DHCP snooping, DAI, port security, SSH hardening, access lists, and structured troubleshooting with `show` commands.
