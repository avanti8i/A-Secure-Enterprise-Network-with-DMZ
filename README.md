# A-Secure-Enterprise-Network-with-DMZ

A CCNA-level project: a segmented enterprise network with a DMZ, Internet access, and layered security.

## Features
- 5 VLANs: Staff (10), HR (20), Guest (30), DMZ (50), Management (99)
- Inter-VLAN routing (router-on-a-stick) on a Cisco 2811
- DHCP pools on the edge router
- PAT for Internet access and static NAT for a DMZ web server
- Extended ACLs: guest isolation, HR-to-DMZ restriction, inbound Internet filtering
- Port security (sticky MAC) and SSH v2 with Telnet disabled

## IP Plan
| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Guest | 192.168.30.0/24 | 192.168.30.1 |
| 50 | DMZ | 10.10.50.0/24 | 10.10.50.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

## Devices
2 × Cisco 2811 routers, 4 × Cisco 2960 switches, PCs, a laptop, and 2 servers.

## Screenshot of the Topology 

<img width="702" height="605" alt="Screenshot 2026-12-28 144305" src="https://github.com/user-attachments/assets/469d41a0-cafa-4c30-84ee-878603939f70" />

## Author
[Avantika] – [linkedin.com/in/avanti8i]
