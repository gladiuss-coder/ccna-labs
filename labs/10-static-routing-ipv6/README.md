# Lab 10 – IPv6 Addressing & Static Routing

**Topics:** Global unicast, link-local, EUI-64, `ipv6 unicast-routing`, IPv6 static & default routes
**Tool:** Cisco Packet Tracer (three 2911 routers – same layout as Lab 09)

## Topology
```
 LAN-M 2001:DB8:A2::/64                          LAN-Q 2001:DB8:A3::/64
  [ MEDINA ] G0/1 ── 2001:DB8:B1::/64 ── G0/2 [ RIYADH ] G0/1 ── 2001:DB8:B2::/64 ── G0/1 [ QASSIM ]
                                           |G0/0
                                    LAN-R 2001:DB8:A1::/64
```
> `2001:DB8::/32` is the documentation prefix – safe for labs.

## Addressing
| Device | Interface | IPv6 Address |
|---|---|---|
| RIYADH | G0/0 | 2001:DB8:A1::1/64 |
| RIYADH | G0/2 | 2001:DB8:B1::1/64 |
| RIYADH | G0/1 | 2001:DB8:B2::1/64 |
| MEDINA | G0/0 | 2001:DB8:A2::1/64 |
| MEDINA | G0/1 | 2001:DB8:B1::2/64 |
| QASSIM | G0/0 | 2001:DB8:A3::1/64 |
| QASSIM | G0/1 | 2001:DB8:B2::2/64 |
| PCs | NIC | Auto config (SLAAC) or ::10 in their LAN, GW = FE80::1 |

## RIYADH
```
enable
configure terminal
hostname RIYADH
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:DB8:A1::1/64
 ipv6 address FE80::1 link-local
 no shutdown
interface g0/2
 ipv6 address 2001:DB8:B1::1/64
 no shutdown
interface g0/1
 ipv6 address 2001:DB8:B2::1/64
 no shutdown
 exit
ipv6 route 2001:DB8:A2::/64 2001:DB8:B1::2
ipv6 route 2001:DB8:A3::/64 2001:DB8:B2::2
end
```

## MEDINA
```
enable
configure terminal
hostname MEDINA
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:DB8:A2::1/64
 ipv6 address FE80::1 link-local
 no shutdown
interface g0/1
 ipv6 address 2001:DB8:B1::2/64
 no shutdown
 exit
ipv6 route ::/0 2001:DB8:B1::1
end
```

## QASSIM
```
enable
configure terminal
hostname QASSIM
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:DB8:A3::1/64
 ipv6 address FE80::1 link-local
 no shutdown
interface g0/1
 ipv6 address 2001:DB8:B2::2/64
 no shutdown
 exit
ipv6 route ::/0 2001:DB8:B2::1
end
```

## Bonus – EUI-64
On MEDINA G0/0 add `ipv6 address 2001:DB8:A2::/64 eui-64` and compare the generated interface ID with the interface MAC (`show interfaces g0/0`).

## Verification
```
show ipv6 interface brief
show ipv6 route
show ipv6 neighbors
ping 2001:DB8:A3::1
```
- PCs set to **Auto Config** should receive a 2001:DB8:A?::/64 address via SLAAC.
- All PCs ping each other ✅

## Files
- `lab10.pkt`, `screenshots/`
