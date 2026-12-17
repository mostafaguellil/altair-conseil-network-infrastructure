# Altaïr Conseil – Network Infrastructure

An operational network infrastructure project for a single-floor consulting office with approximately 15 users, covering WAN connectivity, wired LAN, VLAN segmentation, OPNsense firewall, and TP-Link Omada Wi-Fi.

## Project contents

- `network-topology.md`: network architecture, IP addressing and VLAN plan.
- `configure-opnsense.md`: initial WAN, LAN, DHCP and web administration procedure.
- `configure-vlans-and-firewall.md`: VLAN configuration, migration, security policies and firewall hardening.
- `configure-switch-and-omada.md`: managed switch port profiles and wireless deployment requirements.
- `verify-network.md`: Windows client testing and network acceptance criteria.
- `images/`: topology and configuration screenshots (to be uploaded).

## Quick start

1. Review the [network topology and IP addressing plan](network-topology.md).
2. Connect the building RJ45 handoff to the OPNsense WAN port and the LAN port to the switch or an isolated workstation.
3. Configure the WAN, LAN and DHCP using the [OPNsense configuration procedure](configure-opnsense.md).
4. Review the [VLAN and firewall configuration](configure-vlans-and-firewall.md) before migrating the untagged STAFF network.
5. Follow the [switch and Omada requirements](configure-switch-and-omada.md) for the target segmented architecture.
6. Run the [network verification procedure](verify-network.md) and record the results.

## How the network works

OPNsense provides routing, DHCP, firewall enforcement and the internet boundary. A managed PoE switch connects wired devices and two TP-Link access points. The target architecture separates staff, guests, shared devices and management into four VLANs.

<img width="800" alt="Target network topology showing OPNsense, managed switch, two access points and VLANs" src="images/network-topology.png">
<br>
<sub><strong>Figure 1.</strong> Target segmented network architecture.</sub>

## Deployment status

The WAN and untagged LAN are configured. VLANs 20, 30 and 99 are present on the firewall. Windows client evidence confirms DHCP allocation, DNS resolution and external IPv4 reachability on the existing LAN.

VLAN 10 STAFF is a planned migration. The existing LAN gateway is `192.168.10.2`; the proposed VLAN 10 gateway is `192.168.10.1`. Switch and wireless deployment, guest isolation and the remaining acceptance tests are not established by the available evidence.

## Security and validation

- Keep management access restricted to authorized administrators and maintain HTTPS.
- Back up configurations before changing interface assignments or firewall rules.
- Verify addressing, DNS, internet access and isolation before accepting the target configuration.

## Author

Mostafa GUELLIL
