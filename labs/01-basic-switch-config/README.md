# Lab 01 – Basic Switch Configuration & MAC Address Table

**Topics:** CLI modes, hostname, passwords, banner, management SVI, saving config, MAC address table
**Tool:** Cisco Packet Tracer

## Objective
Secure a new Cisco switch, give it a management IP, and observe how it learns MAC addresses.

## Topology
```
 PC1 ----Fa0/1-[ SW1 ]-Fa0/2---- PC2
                  |
               Console
                  |
                 PC0 (admin)
```

## Addressing
| Device | Interface | IP Address | Mask | Gateway |
|---|---|---|---|---|
| SW1 | VLAN 1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | NIC | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |

## Configuration – SW1
```
enable
configure terminal
hostname SW1
no ip domain-lookup
enable secret class123
banner motd # Authorized access only! #

line console 0
 password cisco123
 login
 logging synchronous
 exit

line vty 0 15
 password cisco123
 login
 exit

service password-encryption

interface vlan 1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.1.1

! MAC table tuning
mac address-table aging-time 360
end
copy running-config startup-config
```

## Verification
```
show running-config
show ip interface brief
show interfaces status
show mac address-table
show mac address-table dynamic
show mac address-table count
show mac address-table aging-time
```
1. Ping PC1 → PC2, then run `show mac address-table` – both MACs appear on Fa0/1 and Fa0/2.
2. `clear mac address-table dynamic` → table empties → ping again → entries return.
3. Log out and back in to confirm console and enable passwords are required.

## Expected Result
- Passwords are encrypted in `show running-config` (type 7 / type 5 for secret).
- Switch is reachable at 192.168.1.2 from both PCs.
- The MAC table maps each PC MAC to its port.

## Files
- `lab01.pkt` – Packet Tracer file
- `screenshots/` – proof of verification commands
