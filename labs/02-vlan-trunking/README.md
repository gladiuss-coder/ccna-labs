# Lab 02 – VLANs & 802.1Q Trunking

**Topics:** VLAN creation, access ports, trunk ports, native VLAN, allowed VLANs
**Tool:** Cisco Packet Tracer (2960 switches)

## Objective
Create HR and IT VLANs on two switches and carry both across a single trunk link.

## Topology
```
 PC1(HR) Fa0/1 ─┐                     ┌─ Fa0/1 PC3(HR)
 PC2(IT) Fa0/3 ─[ SW1 ]─Gi0/1════Gi0/1─[ SW2 ]─ Fa0/3 PC4(IT)
                        802.1Q trunk
```

## VLAN & Addressing Table
| VLAN | Name | Subnet | Ports |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | Fa0/1–2 |
| 20 | IT | 192.168.20.0/24 | Fa0/3–4 |
| 99 | NATIVE | — | trunk native |

| PC | VLAN | IP |
|---|---|---|
| PC1 | 10 | 192.168.10.1 |
| PC3 | 10 | 192.168.10.2 |
| PC2 | 20 | 192.168.20.1 |
| PC4 | 20 | 192.168.20.2 |

## Configuration – SW1 (repeat on SW2 with `hostname SW2`)
```
enable
configure terminal
hostname SW1
vlan 10
 name HR
vlan 20
 name IT
vlan 99
 name NATIVE
 exit

interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
 exit
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
 exit

interface gi0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 exit
end
copy running-config startup-config
```
> On a multilayer switch (3560/3650) add `switchport trunk encapsulation dot1q` **before** `switchport mode trunk`. The 2960 only supports 802.1Q so the command does not exist there.

## Verification
```
show vlan brief
show interfaces trunk
show interfaces gi0/1 switchport
show vlan id 10
show mac address-table
```
- PC1 → PC3 ping ✅ (same VLAN across the trunk)
- PC1 → PC2 ping ❌ (different VLANs need a router – inter-VLAN routing)

## Extra (DTP experiment)
Set SW1 Gi0/1 to `switchport mode dynamic auto` and SW2 Gi0/1 to `dynamic auto` → no trunk forms. Change one side to `dynamic desirable` → trunk forms. Record the result with `show interfaces trunk`.

## Files
- `lab02.pkt`, `screenshots/`
