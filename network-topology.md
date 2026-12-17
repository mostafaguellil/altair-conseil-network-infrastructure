# Network Topology and IP Addressing

Define the WAN handoff, wired LAN, VLANs and infrastructure addressing for a single-floor office with 13–17 employee laptops, phones, two printers and meeting visitors.

## Prerequisites

- Building RJ45 internet handoff
- OPNsense firewall
- Managed PoE switch
- Two TP-Link Omada access points
- Confirmed WAN parameters (DHCP, static IP or PPPoE, including any required VLAN tag)

## Network topology

<img width="800" alt="Target topology with staff, guest, device and management networks" src="images/network-topology.png">
<br>
<sub><strong>Figure 1.</strong> Target segmented architecture; the current STAFF LAN remains untagged.</sub>

## WAN and LAN addressing

| Parameter | Current configuration |
| --- | --- |
| WAN interface | `em0` |
| WAN IP | `10.10.70.117/24` |
| WAN gateway | `10.10.70.2` |
| LAN interface | `em1` (untagged) |
| LAN IP and gateway | `192.168.10.2/24` |
| LAN DHCP range | `192.168.10.100–192.168.10.200` |

Confirm upstream NAT, public/private addressing, inbound restrictions and actual bandwidth. Verify that the building network does not overlap internal subnets.

## VLAN and DHCP plan

| VLAN | Name | Subnet | Target gateway | DHCP range | Status |
| --- | --- | --- | --- | --- | --- |
| 10 | STAFF | `192.168.10.0/24` | `192.168.10.1` | `.100–.200` | Planned migration |
| 20 | GUEST | `192.168.20.0/24` | `192.168.20.1` | `.100–.220` | VLAN configured; DHCP plan |
| 30 | DEVICES | `192.168.30.0/24` | `192.168.30.1` | `.100–.200` | VLAN configured; DHCP plan |
| 99 | MGMT | `192.168.99.0/24` | `192.168.99.1` | Static only | VLAN configured |

## Infrastructure addresses

| Device | Planned address |
| --- | --- |
| Managed switch | `192.168.99.2` |
| Omada controller | `192.168.99.5` |
| Admin workstation | `192.168.99.10` |
| AP 01 | `192.168.99.11` |
| AP 02 | `192.168.99.12` |
| Printer 1 | `192.168.30.10` |
| Printer 2 | `192.168.30.11` |
| NAS (optional) | `192.168.30.20` |

Keep fixed IP addresses outside DHCP pools. The topology describes the target deployment, not a fully validated production state.
