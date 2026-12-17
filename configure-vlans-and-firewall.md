# Configure VLANs and Firewall Rules

Document the existing OPNsense VLAN configuration and the security requirements for the target segmented network.

## Prerequisites

- Working WAN and LAN configuration
- Protected firewall configuration backup and local console access
- Managed switch supporting VLAN tagging
- [VLAN and IP addressing plan](network-topology.md)

## Configured VLAN devices

| Parent | VLAN tag | Interface | Status |
| --- | --- | --- | --- |
| `em1` | 20 | GUEST | Configured |
| `em1` | 30 | DEVICES | Configured |
| `em1` | 99 | MGMT | Configured |
| `em1` | 10 | STAFF | Planned |

<img width="800" alt="OPNsense VLAN device list showing tags 20, 30 and 99" src="images/opnsense-vlans.png">
<br>
<sub><strong>Figure 1.</strong> Existing VLAN devices on parent em1; hardware address redacted.</sub>

## Target configuration procedure

1. Verify the existing VLAN devices and interface assignments. The STAFF network currently uses the untagged parent `em1` at `192.168.10.2/24`.
2. Prepare VLAN 10 and the target switch profiles, maintaining local console or separate management access throughout the migration.
3. During a maintenance window, migrate the existing STAFF subnet to VLAN 10. Do not assign `192.168.10.0/24` simultaneously to both the parent LAN and the new VLAN. Transfer DHCP and change the STAFF gateway to `192.168.10.1` in the coordinated cutover; remove the obsolete parent IP and DHCP service as part of the migration. Retain a rollback path.
4. Configure DHCP for STAFF, GUEST and DEVICES using the [addressing plan](network-topology.md). Distribute the corresponding gateway and local DNS. Keep MGMT static.
5. Configure outbound NAT, Unbound DNS, encrypted upstream DNS, malware filtering and NTP according to the requirements.
6. Create aliases for internal networks, printer IPs, authorized admin workstations and TCP print ports `631`, `9100` and `515`.
7. Apply the security policy below and validate connectivity and isolation.

## Firewall policy requirements

| Source | Allowed | Denied / restricted |
| --- | --- | --- |
| STAFF | Internet; approved printing; DNS/NTP | GUEST, MGMT, other internal services |
| GUEST | Internet; local DNS/NTP as needed | All internal and management access |
| DEVICES | DNS/NTP; approved updates | New connections to internal networks |
| MGMT | Authorized admin access; required updates | Other access unless explicitly approved |
| WAN | Established replies; approved VPN if needed | Unsolicited inbound traffic |

Apply explicit service permits first, then internal and firewall-management blocks, then approved internet access. Include upstream private networks and equivalent IPv6 restrictions, or disable unused IPv6. Stateful replies are permitted; same-VLAN traffic requires switch/AP controls.

## Firewall hardening

- Restrict the firewall GUI to authorized MGMT hosts, enforce HTTPS, configure named administrators and TOTP. Verify recovery access before disabling default management access.
- Disable SSH unless required; use key authentication and restrict source addresses if enabled.
- Back up firewall, switch and controller configurations to encrypted off-device storage. Apply updates in a maintenance window.

## Validation

The VLAN device list proves that tags 20, 30 and 99 exist. It does not prove that the DHCP services, isolation rules, NAT, hardening or VLAN 10 migration have been completed. Run the [verification procedure](verify-network.md) before acceptance.
