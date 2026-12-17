# Configure DHCP and Firewall Policy

Configure LAN DHCP, outbound internet access and NAT, then apply the production security requirements.

## Prerequisites

- Configured WAN and LAN interfaces
- Working administrator access from an authorized LAN workstation
- Confirmed default route and DNS configuration
- No unintended DHCP server on the LAN

## Procedure

### Step 1 – Configure DHCP server

1. Open `https://172.16.10.2` from an authorized workstation.
2. Navigate to **Network > Interfaces > LAN (port1) > DHCP Server**.
3. Enable DHCP and configure the following values.

| Parameter | Configuration |
| --- | --- |
| DHCP server | Enabled |
| IP range | `172.16.10.100` – `172.16.10.200` |
| Subnet mask | `255.255.255.0` |
| Default gateway | Same as interface IP: `172.16.10.2` |
| DNS | System DNS or internal DNS if required |

<img width="800" alt="FortiGate interfaces page showing WAN, LAN and DHCP range" src="images/fortigate-gui-interfaces.png">
<br>
<sub><strong>Figure 1.</strong> Reference FortiGate GUI showing the LAN, WAN and DHCP range.</sub>

Ensure only the intended DHCP service is active. Use internal DNS for Active Directory clients where applicable.

### Step 2 – Configure outbound firewall policy

Navigate to **Policy & Objects > Firewall Policy > Create New**.

| Parameter | Configuration |
| --- | --- |
| Name | `LAN-to-WAN` |
| Incoming interface | `port1` (LAN) |
| Outgoing interface | `port2` (WAN) |
| Source / destination | LAN subnet / all |
| Schedule / action | Always / ACCEPT |
| Services | Approved business services |
| NAT | Enabled – outgoing interface address |
| Logging | All sessions |

<img width="800" alt="Reference LAN-to-WAN firewall policy creation screen with NAT enabled" src="images/fortigate-firewall-policy.png">
<br>
<sub><strong>Figure 2.</strong> Reference firewall policy creation and outbound NAT.</sub>

The reference screen uses source and destination `all`, service `ALL`, and disabled security profiles. Logging is not visible. The table describes the intended production policy, not a fully verified configuration.

## Security hardening

- Restrict management access to authorized administration hosts; enable MFA and named administrator accounts.
- Apply IPS, antivirus, DNS filtering and application control as supported by licensing and tested business requirements.
- Export an encrypted configuration backup, centralize logs and plan firmware maintenance.

## Validation

Verify the policy matches the intended LAN traffic, NAT is enabled, approved services work and session logs are recorded. Complete the [workstation verification procedure](verify-network.md).
