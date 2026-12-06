# Lab 09 – IPv4 Static & Default Routing (Riyadh – Medina – Qassim)

**Topics:** Static routes (next-hop & exit-interface), /30 point-to-point links, default route, routing table
**Tool:** Cisco Packet Tracer (three 2911 routers)

## Topology
```
 LAN-M 172.17.20.0/24                          LAN-Q 172.17.40.0/24
     PC-M                                           PC-Q
      |G0/0                                          |G0/0
  [ MEDINA ] G0/1 ── 50.1.1.0/30 ── G0/2 [ RIYADH ] G0/1 ── 50.2.2.0/30 ── G0/1 [ QASSIM ]
                                           |G0/0
                                          PC-R
                                   LAN-R 192.168.0.0/24
```

## Addressing
| Device | Interface | IP Address | Mask |
|---|---|---|---|
| RIYADH | G0/0 | 192.168.0.1 | 255.255.255.0 |
| RIYADH | G0/1 | 50.2.2.1 | 255.255.255.252 |
| RIYADH | G0/2 | 50.1.1.1 | 255.255.255.252 |
| MEDINA | G0/0 | 172.17.20.1 | 255.255.255.0 |
| MEDINA | G0/1 | 50.1.1.2 | 255.255.255.252 |
| QASSIM | G0/0 | 172.17.40.1 | 255.255.255.0 |
| QASSIM | G0/1 | 50.2.2.2 | 255.255.255.252 |
| PC-R | NIC | 192.168.0.2 | GW 192.168.0.1 |
| PC-M | NIC | 172.17.20.2 | GW 172.17.20.1 |
| PC-Q | NIC | 172.17.40.2 | GW 172.17.40.1 |

> In Packet Tracer the 2911 has G0/0–G0/2, so RIYADH can use three Gigabit ports.

## RIYADH
```
enable
configure terminal
hostname RIYADH
interface g0/0
 ip address 192.168.0.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 50.2.2.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 50.1.1.1 255.255.255.252
 no shutdown
 exit
ip route 172.17.20.0 255.255.255.0 50.1.1.2
ip route 172.17.40.0 255.255.255.0 50.2.2.2
end
```

## MEDINA
```
enable
configure terminal
hostname MEDINA
interface g0/0
 ip address 172.17.20.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 50.1.1.2 255.255.255.252
 no shutdown
 exit
ip route 192.168.0.0 255.255.255.0 50.1.1.1
ip route 172.17.40.0 255.255.255.0 50.1.1.1
ip route 50.2.2.0 255.255.255.252 50.1.1.1
end
```

## QASSIM – using a default route instead
QASSIM is a stub (only one way out), so a single default route is enough:
```
enable
configure terminal
hostname QASSIM
interface g0/0
 ip address 172.17.40.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 50.2.2.2 255.255.255.252
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 50.2.2.1
end
```
> Bonus: replace MEDINA's three static routes with `ip route 0.0.0.0 0.0.0.0 50.1.1.1` too.

## Verification
```
show ip route
show ip route static
show ip interface brief
traceroute 172.17.40.2     (from MEDINA)
```
Pings from each PC to the other two PCs must all succeed:
- PC-R → 172.17.20.2 and 172.17.40.2
- PC-M → 192.168.0.2 and 172.17.40.2
- PC-Q → 192.168.0.2 and 172.17.20.2

## Troubleshooting tip
If a ping fails, check both directions – the return route must exist on the far router too.

## Files
- `lab09.pkt`, `screenshots/`
