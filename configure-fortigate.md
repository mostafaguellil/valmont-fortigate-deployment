# Configure FortiGate WAN and LAN

Initialize the FortiGate, assign static addresses to the LAN and WAN interfaces, and configure routing and DNS.

## Prerequisites

- FortiGate console and administrator access
- Confirmed physical port mapping: LAN `port1`, WAN `port2`
- ISP addressing and upstream gateway
- Appropriate firmware and license for the deployment
- Protected configuration backup

## Procedure

### Step 1 – Initialize the firewall

Connect to the console, authenticate as `admin`, set a unique password, confirm the port mapping, and verify firmware and licensing.

```text
config system global
    set hostname "FGT-VALMONT-01"
end
```

### Step 2 – Configure LAN and WAN interfaces

Replace `<WAN_IP>` and `<SUBNET_MASK>` with the confirmed ISP values before applying the configuration.

```text
config system interface
    edit "port1"
        set mode static
        set ip 172.16.10.2 255.255.255.0
        set allowaccess ping https ssh
        set alias "LAN"
        set role lan
    next
    edit "port2"
        set mode static
        set ip <WAN_IP> <SUBNET_MASK>
        unset allowaccess
        set alias "WAN"
        set role wan
    next
end
```

Restrict LAN administration to authorized hosts and disable SSH if not required. The target design disables WAN management; the reference GUI shows WAN ping enabled.

### Step 3 – Configure default route and DNS

Replace `<ISP_GATEWAY>` with the confirmed upstream gateway.

```text
config router static
    edit 0
        set gateway <ISP_GATEWAY>
        set device "port2"
    next
end

config system dns
    set primary 1.1.1.1
    set secondary 9.9.9.9
end
```

### Step 4 – Verify interfaces and routing

```text
get system interface physical
get router info routing-table all
execute ping 1.1.1.1
execute ping www.fortinet.com
```

<img width="800" alt="FortiGate console showing both physical interfaces up with static IPv4 addresses" src="images/fortigate-cli-interfaces.png">
<br>
<sub><strong>Figure 1.</strong> Reference CLI output showing both interfaces up with static addresses.</sub>

The screenshot confirms interface status and addresses only. Verify the default route, DNS and external reachability separately.

## Troubleshooting

- Confirm physical link status and interface assignment.
- Check the WAN IP, subnet mask and gateway against ISP values.
- Review the routing table and DNS settings if external tests fail.
- Maintain console access while changing administrative access settings.
