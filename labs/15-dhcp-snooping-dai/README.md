# Lab 15 – DHCP Snooping & Dynamic ARP Inspection

**Topics:** Rogue DHCP server, trusted/untrusted ports, binding table, ARP spoofing defense
**Tool:** Cisco Packet Tracer (2960 switch, 2911 router as DHCP server, Server-PT as rogue). DAI support in Packet Tracer is limited – if a command is rejected, run Part B in GNS3/EVE-NG/CML.

## Topology
```
          [ R1 – legit DHCP ]
                 | G0/0 → Fa0/24 (trusted)
   PC1 ── Fa0/1 [ SW1 ] Fa0/10 ── Rogue DHCP server
   PC2 ── Fa0/2
```

## R1 – legitimate DHCP server
```
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 exit
```

## Rogue server (Server-PT)
Services → DHCP → On. Pool: gateway **10.10.10.1**, start IP **10.10.10.50**. Static IP 10.10.10.1/24.

## Step 1 – Show the attack
Set PC1 and PC2 to DHCP several times (`ipconfig /renew`). Some get a 10.10.10.x address from the rogue → they lose network access.

## Part A – DHCP Snooping on SW1
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
interface fa0/24
 ip dhcp snooping trust
 exit
interface range fa0/1-2
 ip dhcp snooping limit rate 10
 exit
end
```
> `no ip dhcp snooping information option` stops the switch from inserting option 82, which IOS DHCP servers reject by default.

Renew the PCs again → they always receive 192.168.1.x from R1. The rogue's Offers on Fa0/10 are dropped.

## Part B – Dynamic ARP Inspection
```
configure terminal
ip arp inspection vlan 1
interface fa0/24
 ip arp inspection trust
 exit
end
```
DAI checks every ARP packet on untrusted ports against the DHCP snooping binding table. A PC with a manually-set IP (not in the table) will have its ARPs dropped.

## Verification
```
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection
show ip arp inspection vlan 1
show ip dhcp binding          (on R1)
```

## Files
- `lab15.pkt`, `screenshots/`
