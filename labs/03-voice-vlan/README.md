# Lab 03 – Voice VLAN

**Topics:** Data vs voice VLAN, IP phone with built-in switch, PoE
**Tool:** Cisco Packet Tracer (2960 switch, IP Phone 7960, PC)

## Objective
Connect a PC through an IP phone to one switch port, keeping PC traffic in VLAN 10 and voice traffic in VLAN 20.

## Topology
```
 PC ── IP Phone ── Fa0/1 [ SW1 ]
 (data VLAN 10)  (voice VLAN 20)
```
> In Packet Tracer, power the phone by connecting the power adapter in the Physical tab, or use a PoE switch.

## Configuration – SW1
```
enable
configure terminal
vlan 10
 name DATA
vlan 20
 name VOICE
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 mls qos trust cos
 spanning-tree portfast
 exit
end
```
> `mls qos trust cos` may not be accepted on every Packet Tracer model – skip it if rejected.

## Verification
```
show interfaces fa0/1 switchport
show vlan brief
```
Expected output in `show interfaces fa0/1 switchport`:
- `Access Mode VLAN: 10 (DATA)`
- `Voice VLAN: 20 (VOICE)`

## Files
- `lab03.pkt`, `screenshots/`
