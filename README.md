# Valmont Data Services – FortiGate Firewall Configuration

An operational portfolio case study for configuring a FortiGate firewall as the primary gateway for a single internal LAN, including static WAN addressing, routing, DHCP, outbound NAT, firewall policies and workstation verification. The reference environment uses FortiOS 7.4.14.

## Project contents

- `network-topology.md`: network architecture and IP addressing plan.
- `configure-fortigate.md`: initial console configuration, WAN and LAN interfaces, default route and DNS.
- `configure-dhcp-and-firewall.md`: DHCP, outbound firewall policy, NAT and security hardening.
- `verify-network.md`: Windows workstation verification and troubleshooting.
- `images/`: topology and reference configuration screenshots.

## Quick start

1. Review the [network topology and IP addressing plan](network-topology.md).
2. Confirm ISP addressing, physical port mapping, licensing and administrative access.
3. Connect the WAN handoff to `port2` and the LAN switch to `port1`.
4. Configure the interfaces, default route and DNS using the [FortiGate configuration procedure](configure-fortigate.md).
5. Follow the [DHCP and firewall policy procedure](configure-dhcp-and-firewall.md).
6. Run the [network verification procedure](verify-network.md) and resolve the DHCP discrepancy before acceptance.

## How the network works

The FortiGate provides routing, NAT, DHCP and controlled internet access for the internal network `172.16.10.0/24`. A managed switch connects staff workstations, data servers, Wi-Fi access points and printers. The target design uses a single LAN without VLAN segmentation.

<img width="800" alt="Target physical topology showing ISP, FortiGate, managed switch and internal equipment" src="images/network-topology.png">
<br>
<sub><strong>Figure 1.</strong> Target physical network topology.</sub>

## Deployment status

The lab reference shows both interfaces up with static addresses, the configured DHCP range, and a LAN-to-WAN policy creation screen with NAT enabled. The workstation received an IPv4 address in the expected range, but reports DHCP server `172.16.10.254` rather than the firewall. Internet connectivity and complete production policy enforcement are not established by the screenshots.

## Security and validation

- Replace the documentation-only WAN addresses with the confirmed ISP values for production.
- Restrict management to authorized hosts and disable unnecessary WAN management and SSH.
- Apply approved services, security profiles and logging according to licensing and business requirements.
- Identify the DHCP source and confirm routing, DNS and internet reachability before acceptance.

## Author

Mostafa GUELLIL
