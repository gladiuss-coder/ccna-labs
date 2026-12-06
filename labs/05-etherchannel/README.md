# Lab 05 – EtherChannel (PAgP, LACP, Layer 2 & Layer 3)

**Topics:** Link aggregation, PAgP desirable/auto, LACP active/passive, routed port-channel
**Tool:** Cisco Packet Tracer (Part A: two 2960 · Part B: two 3560)

## Topology
```
        Fa0/1 ═══ Fa0/1
 [SW1]  Fa0/2 ═══ Fa0/2  [SW2]
        Fa0/3 ═══ Fa0/3
        Fa0/4 ═══ Fa0/4
        (Port-channel 1)
```

## Part A – Layer 2 EtherChannel with PAgP (trunk)
**SW1**
```
enable
configure terminal
hostname SW1
interface range fa0/1-4
 shutdown
 switchport mode trunk
 channel-group 1 mode desirable
 no shutdown
 exit
interface port-channel 1
 switchport mode trunk
 exit
end
```
**SW2** – same commands with `hostname SW2` and `channel-group 1 mode auto`.

## Part B – Layer 3 EtherChannel with LACP (3560 multilayer switches)
**SW1**
```
enable
configure terminal
hostname SW1
interface range fa0/1-4
 shutdown
 no switchport
 channel-group 1 mode active
 exit
interface port-channel 1
 no switchport
 ip address 10.1.1.1 255.255.255.252
 no shutdown
 exit
interface range fa0/1-4
 no shutdown
 exit
end
```
**SW2** – same with `hostname SW2`, `channel-group 1 mode passive`, IP `10.1.1.2 255.255.255.252`.

## Verification
```
show etherchannel summary
show etherchannel port-channel
show interfaces port-channel 1
show interfaces trunk          (Part A)
ping 10.1.1.2                  (Part B, from SW1)
```
Look for `Po1(SU)` (Layer 2, in use) or `Po1(RU)` (Layer 3, in use) and member ports flagged `(P)`.

## Test
Shut down one member link (`interface fa0/1` → `shutdown`) and keep pinging – traffic continues over the remaining links.

## Notes
- All members need identical speed, duplex, mode and VLAN settings, otherwise ports show `(s)` suspended.
- `auto + auto` (PAgP) or `passive + passive` (LACP) will **not** form a channel.

## Files
- `lab05.pkt`, `screenshots/`
