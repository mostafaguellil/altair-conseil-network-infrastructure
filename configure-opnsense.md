# Configure OPNsense WAN and LAN

Configure the initial WAN and untagged LAN interfaces, DHCP service and web administration before implementing the final VLAN architecture.

## Prerequisites

- OPNsense local console access
- Confirmed building WAN IP, subnet and upstream gateway
- WAN connected to the building handoff and LAN connected to an isolated workstation or switch
- No competing DHCP server on the initial LAN segment

## Procedure

### Step 1 – Assign interfaces

Select console option `1` and enter the following values.

| Console prompt | Response |
| --- | --- |
| Configure LAGGs now? | `n` |
| Configure VLANs now? | `n` |
| WAN interface name | `em0` |
| LAN interface name | `em1` |
| Optional interface 1 | Enter (none) |
| Do you want to proceed? | `y` |

Interface names depend on the hardware. Verify port identification using link status or MAC addresses before assigning WAN and LAN.

### Step 2 – Configure WAN

Select console option `2`, then select WAN.

| Console prompt | Response |
| --- | --- |
| Configure IPv4 via DHCP? | `n` (confirmed static assignment) |
| IPv4 address | `10.10.70.117` |
| Subnet bit count | `24` (confirm) |
| Upstream gateway | `10.10.70.2` |
| Configure IPv6 via DHCP6? | `n` |
| IPv6 address | Enter (none) |
| Change web GUI protocol to HTTP? | `n` |
| Generate a new self-signed certificate? | `n` |
| Restore web GUI access defaults? | `n` |

### Step 3 – Configure LAN

Select console option `2`, then select LAN.

| Console prompt | Response |
| --- | --- |
| Configure IPv4 via DHCP? | `n` |
| IPv4 address | `192.168.10.2` |
| Subnet bit count | `24` |
| Upstream gateway | Enter (none) |
| Configure IPv6 via DHCP6? | `n` |
| IPv6 address | Enter (none) |
| Enable DHCP server on LAN? | `y` |
| Start address | `192.168.10.100` |
| End address | `192.168.10.200` |
| Change web GUI protocol to HTTP? | `n` |
| Generate a new self-signed certificate? | `n` |
| Restore web GUI access defaults? | `n` |

<img width="800" alt="OPNsense console showing assigned WAN and LAN interfaces" src="images/opnsense-console.png">
<br>
<sub><strong>Figure 1.</strong> OPNsense console showing WAN and LAN addresses.</sub>

### Step 4 – Verify connectivity

1. Confirm that WAN (`em0`) displays `10.10.70.117/24` and LAN (`em1`) displays `192.168.10.2/24`.
2. Select console option `7` (**Ping host**) and test `10.10.70.2`, then `8.8.8.8`.
3. Connect a Windows workstation to the LAN and verify its DHCP address, subnet and default gateway.
4. Open `https://192.168.10.2`, verify the initial certificate and authenticate with the authorized root account.

### Step 5 – Configure web administration

Run **System > Wizard** and configure the initial settings.

| Setting | Value |
| --- | --- |
| Hostname | `FW-Altair` |
| Domain | `internal` |
| DNS servers | `1.1.1.1`, `9.9.9.9` |
| Timezone | `Europe/Paris` |
| WAN – Block private networks | Disabled for this private building WAN |
| Administrator password | Change the root password |
| Configuration backup | **System > Configuration > Backups** |

Keep HTTPS enabled and export a protected configuration backup.

<img width="800" alt="OPNsense dashboard showing active WAN gateway and interfaces" src="images/opnsense-dashboard.png">
<br>
<sub><strong>Figure 2.</strong> Dashboard showing active WAN_GW at 10.10.70.2 and WAN, LAN, GUEST, DEVICES and MGMT interfaces.</sub>

## Troubleshooting

- If the WAN gateway is unreachable, verify the building handoff and static parameters.
- If a workstation does not receive an IP address, check LAN link status, DHCP service and competing DHCP servers.
- If the GUI is unreachable, verify the workstation subnet and the LAN interface address from the local console.
- Before moving the LAN to VLAN 10, follow the [VLAN migration requirements](configure-vlans-and-firewall.md).
