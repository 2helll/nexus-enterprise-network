# Configuration Commands

Run `enable` and `configure terminal` before each block, then `end` and `write memory` after it.
Replace `<ADMIN_PASSWORD>`, `<ENABLE_PASSWORD>` and `<VPN_KEY>` with your own values.

## 1. WAN addressing and routing

**R-HQ**
```
hostname R-HQ
interface g0/1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
interface g0/0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**R-DXB**
```
hostname R-DXB
interface g0/1
 ip address 198.51.100.2 255.255.255.252
 no shutdown
interface g0/0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

**ISP**
```
hostname ISP
interface g0/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
interface g0/1
 ip address 198.51.100.1 255.255.255.252
 no shutdown
interface loopback0
 ip address 8.8.8.8 255.255.255.255
```

## 2. VLANs and trunk

**Both switches**
```
vlan 10
 name ADMIN
vlan 20
 name IT
vlan 30
 name STAFF
vlan 40
 name SERVERS
vlan 50
 name PRINTERS
vlan 99
 name MANAGEMENT
interface g0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,99
```

**SW-HQ access ports**
```
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 30
interface fa0/4
 switchport mode access
 switchport access vlan 40
interface fa0/5
 switchport mode access
 switchport access vlan 50
```

**SW-DXB access ports**
```
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 30
interface fa0/5
 switchport mode access
 switchport access vlan 50
```

## 3. Router-on-a-Stick

**R-HQ**
```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface g0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
interface g0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface g0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
```

**R-DXB**
```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.110.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.120.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.130.1 255.255.255.0
interface g0/0.40
 encapsulation dot1Q 40
 ip address 192.168.140.1 255.255.255.0
interface g0/0.50
 encapsulation dot1Q 50
 ip address 192.168.150.1 255.255.255.0
interface g0/0.99
 encapsulation dot1Q 99
 ip address 192.168.199.1 255.255.255.0
```

**SW-HQ management**
```
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
```

**SW-DXB management**
```
interface vlan 99
 ip address 192.168.199.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.199.1
```

## 4. Server services (GUI)

Static addresses: server `192.168.40.10`, printers `192.168.50.10` and `192.168.150.10`.

DHCP pools (mask /24, DNS `192.168.40.10`, 50 users, start address `.100`): HQ-ADMIN, HQ-IT, HQ-STAFF, DXB-IT, DXB-STAFF.

DNS A records: `intranet.nexus.local`, `printer-hq.nexus.local`, `printer-dxb.nexus.local`. HTTP is enabled for the intranet page.

## 5. DHCP Relay

**R-HQ**
```
interface g0/0.10
 ip helper-address 192.168.40.10
interface g0/0.20
 ip helper-address 192.168.40.10
interface g0/0.30
 ip helper-address 192.168.40.10
```

**R-DXB**
```
interface g0/0.20
 ip helper-address 192.168.40.10
interface g0/0.30
 ip helper-address 192.168.40.10
```

## 6. NAT/PAT

**Both routers** (the extra `deny ip host` line is for R-HQ only)
```
ip access-list extended NAT-ACL
 deny ip 192.168.0.0 0.0.255.255 192.168.0.0 0.0.255.255
 deny ip host 192.168.40.10 host 198.51.100.2
 permit ip 192.168.0.0 0.0.255.255 any
exit
ip nat inside source list NAT-ACL interface g0/1 overload
interface g0/1
 ip nat outside
interface g0/0.10
 ip nat inside
interface g0/0.20
 ip nat inside
interface g0/0.30
 ip nat inside
interface g0/0.40
 ip nat inside
interface g0/0.50
 ip nat inside
```

## 7. IPsec VPN

First, on R-HQ and R-DXB, enable the security license, accept it, save and reload:
```
license boot module c2900 technology-package securityk9
```

**R-HQ**
```
ip access-list extended VPN-ACL
 permit ip 192.168.0.0 0.0.255.255 192.168.0.0 0.0.255.255
 permit ip host 192.168.40.10 host 198.51.100.2
exit
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 5
exit
crypto isakmp key <VPN_KEY> address 198.51.100.2
crypto ipsec transform-set NEXUS-SET esp-aes 256 esp-sha-hmac
crypto map NEXUS-MAP 10 ipsec-isakmp
 set peer 198.51.100.2
 set transform-set NEXUS-SET
 match address VPN-ACL
exit
interface g0/1
 crypto map NEXUS-MAP
```

**R-DXB**
```
ip access-list extended VPN-ACL
 permit ip 192.168.0.0 0.0.255.255 192.168.0.0 0.0.255.255
 permit ip host 198.51.100.2 host 192.168.40.10
exit
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 5
exit
crypto isakmp key <VPN_KEY> address 203.0.113.2
crypto ipsec transform-set NEXUS-SET esp-aes 256 esp-sha-hmac
crypto map NEXUS-MAP 10 ipsec-isakmp
 set peer 203.0.113.2
 set transform-set NEXUS-SET
 match address VPN-ACL
exit
interface g0/1
 crypto map NEXUS-MAP
```

## 8. SSH

**Routers and switches**
```
ip domain-name nexus.local
username admin privilege 15 secret <ADMIN_PASSWORD>
enable secret <ENABLE_PASSWORD>
crypto key generate rsa
```
Enter `2048` when asked for the key size, then:
```
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
```

## 9. ACLs

**Routers and switches: SSH from IT only**
```
ip access-list standard SSH-ONLY-IT
 permit 192.168.20.0 0.0.0.255
 permit 192.168.120.0 0.0.0.255
exit
line vty 0 15
 access-class SSH-ONLY-IT in
```

**R-HQ**
```
ip access-list extended STAFF-IN
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.110.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.199.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.150.0 0.0.0.255
 permit ip any any
exit
interface g0/0.30
 ip access-group STAFF-IN in
```

**R-DXB**
```
ip access-list extended STAFF-IN
 deny ip 192.168.130.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.130.0 0.0.0.255 192.168.110.0 0.0.0.255
 deny ip 192.168.130.0 0.0.0.255 192.168.99.0 0.0.0.255
 deny ip 192.168.130.0 0.0.0.255 192.168.199.0 0.0.0.255
 deny ip 192.168.130.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip any any
exit
interface g0/0.30
 ip access-group STAFF-IN in
```

## 10. Port Security

**SW-HQ**
```
interface range fa0/1 - 5
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface range fa0/6 - 24
 shutdown
interface g0/2
 shutdown
```

**SW-DXB**
```
interface range fa0/2 - 3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface fa0/5
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
interface fa0/1
 shutdown
interface fa0/4
 shutdown
interface range fa0/6 - 24
 shutdown
interface g0/2
 shutdown
```
