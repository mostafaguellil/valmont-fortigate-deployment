# Network Topology and IP Addressing

Define the WAN handoff, FortiGate firewall and single-LAN architecture for the Valmont Data Services portfolio case study.

## Prerequisites

- Confirm ISP address, subnet mask and gateway.
- Confirm appliance interfaces, firmware, licensing and administrative access.
- Connect the WAN to the ISP handoff and the LAN to the switch.
- Back up any existing configuration.

## Network topology

<img width="800" alt="FortiGate single-LAN topology" src="images/network-topology.png">
<br>
<sub><strong>Figure 1.</strong> Target physical topology – WAN, firewall, switch and internal equipment.</sub>

## IP addressing

| Parameter | Configuration |
| --- | --- |
| WAN interface | `port2` – static IP, mask and gateway supplied by ISP |
| Reference WAN address | `203.0.113.117/24` (documentation only) |
| LAN interface | `port1` – `172.16.10.2/24` |
| LAN subnet | `172.16.10.0/24` |
| LAN DHCP range | `172.16.10.100` – `172.16.10.200` |
| Client gateway | `172.16.10.2` |
| System DNS | `1.1.1.1`, `9.9.9.9` |
| Target hostname | `FGT-VALMONT-01` |

Staff PCs use DHCP. Data servers and printers use fixed addresses; Wi-Fi APs provide staff wireless access. No VLANs are configured in this case study.

> External IP addresses in the reference evidence are reserved for technical documentation. Use the actual ISP parameters in production.
