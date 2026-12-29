# Nexus Solutions – Multi-Site Enterprise Network

A small company network with a headquarters in Riyadh and a branch in Dubai, built in **Cisco Packet Tracer** as part of my CCNA preparation. The two sites are connected with a site-to-site IPsec VPN over a simulated Internet.

> **ملخص:** مشروع شبكة لشركة بمقرين (الرياض ودبي) على Cisco Packet Tracer، ضمن تحضيري لشهادة CCNA.

![Topology](screenshots/1_topology.png)

## Devices

| Site | Devices |
|---|---|
| Riyadh (HQ) | 1× 2911 router, 1× 2960 switch, 3× PCs, 1× server, 1× printer |
| Dubai (Branch) | 1× 2911 router, 1× 2960 switch, 2× PCs, 1× printer |
| Internet | 1× 2911 router acting as the ISP |

## Addressing

| VLAN | Name | Riyadh | Dubai |
|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.110.0/24 |
| 20 | IT | 192.168.20.0/24 | 192.168.120.0/24 |
| 30 | STAFF | 192.168.30.0/24 | 192.168.130.0/24 |
| 40 | SERVERS | 192.168.40.0/24 | 192.168.140.0/24 |
| 50 | PRINTERS | 192.168.50.0/24 | 192.168.150.0/24 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.199.0/24 |

Gateways use `.1`. WAN links: `203.0.113.0/30` (Riyadh–ISP) and `198.51.100.0/30` (Dubai–ISP).

## Technologies and why

| Technology | Purpose |
|---|---|
| VLANs | Separate departments and reduce broadcast domains |
| 802.1Q trunk, Router-on-a-Stick | Inter-VLAN routing over one router interface |
| DHCP + DHCP Relay | One server in Riyadh serves both sites |
| DNS, HTTP | Internal intranet reachable by name |
| NAT/PAT | Internet access through one public address per site |
| IPsec site-to-site VPN | Encrypted traffic between the sites |
| SSH v2 | Encrypted device management instead of Telnet |
| ACLs | Management limited to IT, staff restricted from sensitive networks |
| Port Security | Protect switch access ports |

All configuration commands are in [COMMANDS.md](COMMANDS.md).

## Verification

| Check | Expected result |
|---|---|
| PCs in both sites use DHCP | Address from the correct VLAN pool |
| `http://intranet.nexus.local` | Intranet page opens |
| `ping 8.8.8.8` | Reply from the simulated Internet |
| `show crypto ipsec sa` | Encaps and decaps counters increase |
| SSH from an IT PC | Login succeeds |
| Telnet, or SSH from a staff PC | Refused |
| Staff PC pings the management VLAN | Blocked by ACL |

### IPsec VPN
![IPsec](screenshots/2_ipsec_vpn.png)

### DHCP Relay: Dubai client served from Riyadh
![DHCP Relay](screenshots/3_dhcp_relay_dubai.png)

### DHCP pools
![DHCP pools](screenshots/4_dhcp_pools.png)

### SSH works, Telnet is closed
![SSH](screenshots/5_ssh.png)

### ACL: staff reach the printer but not management
![ACL](screenshots/6_acl.png)

More configuration screenshots are in [screenshots/config](screenshots/config).

## Lab limitations

- The Internet is simulated, and printers are tested with ping only.
- The VPN ACL uses broad `/16` ranges for simplicity. A production network should list exact subnets.
- DH group 5 is used for the lab. Use group 14 or higher in production.
