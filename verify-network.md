# Verify Network Configuration

Validate workstation addressing, the DHCP source, gateway, DNS resolution and external connectivity.

## Prerequisites

- Windows workstation connected to the LAN
- Configured FortiGate WAN and LAN interfaces
- Intended DHCP server and outbound firewall policy

## Procedure

### Step 1 – Check client addressing and connectivity

Open Command Prompt and run:

```cmd
ipconfig /all
ping 172.16.10.2
ping 1.1.1.1
nslookup www.google.com
tracert 1.1.1.1
```

<img width="800" alt="Windows client IP configuration showing DHCP server and default gateway" src="images/client-ipconfig.png">
<br>
<sub><strong>Figure 1.</strong> Reference Windows workstation IP configuration.</sub>

## Observed results

| Parameter | Observed value |
| --- | --- |
| IPv4 address | `172.16.10.128` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `172.16.10.2` |
| DHCP server | `172.16.10.254` |
| DNS server | `172.16.10.2` |

### Step 2 – Investigate DHCP discrepancy

The workstation received an address in the expected range but reports DHCP server `172.16.10.254` instead of the FortiGate. Identify the DHCP source, disable any unintended server, renew the lease and confirm the intended server before acceptance.

## Acceptance criteria

| Test | Required result | Evidence status |
| --- | --- | --- |
| WAN and LAN interfaces | Both up with expected addresses | Shown in reference CLI |
| Client IPv4 and gateway | Expected subnet and gateway | Shown in workstation screenshot |
| DHCP source | Intended firewall DHCP server | Discrepancy – investigate |
| DNS and internet access | Successful resolution and external connectivity | Not demonstrated |
| Outbound NAT and policy | Approved sessions allowed and logged | Policy creation shown; traffic not verified |

> Do not mark the deployment as fully validated until the DHCP discrepancy is resolved and connectivity tests pass.
