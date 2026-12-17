# Configure the Managed Switch and Omada Wi-Fi

Define the switch port profiles, management network, controller deployment and wireless networks for the target architecture. These are deployment requirements; the source evidence does not establish completion.

## Prerequisites

- Managed PoE switch with VLAN and RSTP support
- Two compatible TP-Link Omada APs
- Supported x86-64 Ubuntu controller host
- [VLAN and IP addressing plan](network-topology.md)
- OPNsense VLAN interfaces and coordinated migration plan

## Switch port profiles

| Port / device | Untagged VLAN | Tagged VLANs |
| --- | --- | --- |
| Firewall uplink | None | 10, 20, 30, 99 |
| AP 01 / AP 02 | 99 | 10, 20 |
| Printers / NAS | 30 | None |
| Controller / admin | 99 | None |
| Wired staff | 10 | None |

These profiles describe the target state. Do not apply a tagged-only firewall uplink before the current untagged LAN has been safely migrated.

## Procedure

1. Configure the switch management address `192.168.99.2` and assign VLAN membership and PVIDs according to the port profiles.
2. Enable RSTP, disable unused ports, verify PoE capacity and validate LAN cabling and wired link speeds.
3. Confirm AP models support the required VLAN and wireless security features. Test AP adoption before changing management VLANs.
4. Deploy the Omada Software Controller on a supported x86-64 Ubuntu host using the existing Omada deployment procedure (not included in the source PDF). Set the controller management address to `192.168.99.5`.
5. Create the Altaïr Conseil site and adopt both APs. Set device names to `ALT-AP-01` and `ALT-AP-02`, with planned addresses `192.168.99.11` and `192.168.99.12` respectively.
6. Configure the wireless networks below.
7. Limit controller access to authorized administrators and required AP traffic. Export a protected controller backup.

## Wireless networks

| SSID | VLAN | Security / access |
| --- | --- | --- |
| `Altair-Staff` | 10 | WPA2/WPA3; approved resources |
| `Altair-Guest` | 20 | Separate credentials; client isolation |

## Verification

- Verify AP adoption and correct SSID-to-VLAN mapping.
- Check staff and guest DHCP allocation and internet access.
- Confirm guest isolation from internal networks, management services and other guests.
- Validate coverage, channel selection, roaming and guest bandwidth limits based on a site survey.
