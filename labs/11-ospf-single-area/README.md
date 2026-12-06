# Lab 11 – Single-Area OSPFv2

**Topics:** OSPF process, router-ID, wildcard masks, area 0, neighbor states, passive interfaces, DR/BDR
**Tool:** Cisco Packet Tracer (same topology & IPs as Lab 09 – remove the static routes first)

## Topology
```
  [ MEDINA ] ── 50.1.1.0/30 ── [ RIYADH ] ── 50.2.2.0/30 ── [ QASSIM ]
  172.17.20.0/24            192.168.0.0/24              172.17.40.0/24
```
Interface IPs: see [Lab 09](../09-static-routing-ipv4/README.md).

## Clean up from Lab 09
```
no ip route 172.17.20.0 255.255.255.0 50.1.1.2      (RIYADH)
no ip route 172.17.40.0 255.255.255.0 50.2.2.2      (RIYADH)
no ip route 0.0.0.0 0.0.0.0 ...                      (MEDINA / QASSIM)
```

## RIYADH
```
router ospf 100
 router-id 1.1.1.1
 network 192.168.0.0 0.0.0.255 area 0
 network 50.1.1.0 0.0.0.3 area 0
 network 50.2.2.0 0.0.0.3 area 0
 passive-interface g0/0
 exit
```

## MEDINA
```
router ospf 100
 router-id 2.2.2.2
 network 172.17.20.0 0.0.0.255 area 0
 network 50.1.1.0 0.0.0.3 area 0
 passive-interface g0/0
 exit
```

## QASSIM
```
router ospf 100
 router-id 3.3.3.3
 network 172.17.40.0 0.0.0.255 area 0
 network 50.2.2.0 0.0.0.3 area 0
 passive-interface g0/0
 exit
```
> Wildcard = 255.255.255.255 − subnet mask. /24 → 0.0.0.255, /30 → 0.0.0.3.
> `passive-interface` stops sending Hellos toward the PCs (security + less noise) but still advertises the LAN.
> The OSPF process ID is locally significant – neighbors can use different IDs, but the **area** must match.

## Verification
```
show ip ospf neighbor            → state FULL
show ip route ospf               → routes marked "O"
show ip ospf database
show ip ospf interface brief
show ip protocols
```
All PCs ping each other ✅

## Extra experiments
1. **Hello/Dead mismatch:** on MEDINA G0/1 set `ip ospf hello-interval 5` → neighbor drops after 40 s. Fix it and watch it return.
2. **Cost:** `ip ospf cost 50` on an interface, then check the metric in `show ip route`.
3. **DR/BDR:** put three routers on one switch (broadcast network), set `ip ospf priority 255` on one and check `show ip ospf neighbor`.
4. **Default route propagation:** on RIYADH add `ip route 0.0.0.0 0.0.0.0 null0` and `default-information originate` under OSPF → MEDINA/QASSIM learn `O*E2`.

## Files
- `lab11.pkt`, `screenshots/`
