# Verify Network Configuration

Validate DHCP allocation, DNS resolution, external IPv4 connectivity and the target network acceptance criteria.

## Prerequisites

- Windows workstation connected to the current untagged STAFF LAN
- Working OPNsense WAN and LAN interfaces
- For target acceptance testing, configured VLANs, switch profiles and wireless networks

## Procedure

### Step 1 – Verify DHCP allocation

Open Command Prompt and run:

```cmd
ipconfig /all
```

<img width="800" alt="Windows ipconfig output showing DHCP address, gateway and DNS server" src="images/staff-ipconfig.png">
<br>
<sub><strong>Figure 1.</strong> STAFF Windows client DHCP configuration on Ethernet0; device identifiers redacted.</sub>

| Parameter | Observed value |
| --- | --- |
| IPv4 address | `192.168.10.169` |
| Subnet mask | `255.255.255.0` |
| DHCP range | `192.168.10.100–192.168.10.200` |
| Default gateway | `192.168.10.2` |
| DHCP server | `192.168.10.2` |
| DNS server | `192.168.10.2` |
| DNS suffix | `internal` |

### Step 2 – Verify DNS and internet connectivity

Run the following commands:

```cmd
nslookup google.com
ping 8.8.8.8
```

<img width="800" alt="Windows command prompt showing successful DNS lookup and four ICMP replies" src="images/staff-connectivity.png">
<br>
<sub><strong>Figure 2.</strong> Successful DNS resolution and external IPv4 reachability.</sub>

The DNS server `FW-Altair.internal` (`192.168.10.2`) returned IPv4 and IPv6 records. The ping test returned four replies, 0% packet loss and an average latency of 75 ms (50–112 ms).

**Result: PASS** – DHCP allocation, DNS resolution and external IPv4 reachability on the current untagged STAFF LAN. A DNS AAAA response does not establish IPv6 connectivity.

## Acceptance criteria

| Test | Required result | Evidence status |
| --- | --- | --- |
| WAN / DNS / DHCP | Internet and valid addressing on each user VLAN, including wired access | PASS on current untagged LAN only |
| Guest isolation | No internal, management or peer access | Not established |
| Staff printing | Approved printers reachable; other device access denied | Not established |
| Management | Only authorized admin hosts reach management services | Not established |
| Omada / wireless | Both APs adopted; SSIDs mapped correctly; coverage verified | Not established |
| Recovery | Backups exported; restore procedure tested in lab | Not established |

## Troubleshooting

- Check DHCP leases, VLAN membership and switch port PVID if addressing is incorrect.
- Check the default gateway, firewall policy and outbound NAT if external reachability fails.
- Check the DNS service and firewall policy if DNS resolution fails.
- Investigate firewall rule order and switch/AP isolation controls if guests can reach internal or peer devices.

Record actual results for each acceptance test after deployment. Do not mark the target segmented network as validated based solely on the initial STAFF LAN screenshots.
