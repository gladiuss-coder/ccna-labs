# Lab 06 – Network Discovery with CDP & LLDP

**Topics:** CDP (Cisco), LLDP (IEEE 802.1AB), documenting a topology from the CLI
**Tool:** Cisco Packet Tracer

## Objective
Discover and document an unknown topology using only show commands, then harden edge ports.

## Topology
```
 [ R1 ] G0/0 ── Gi0/1 [ SW1 ] Fa0/24 ── Fa0/24 [ SW2 ] Fa0/1 ── PC1
```

## Configuration
CDP is enabled by default. Enable LLDP on all three devices:
```
configure terminal
lldp run
end
```
Security hardening – disable discovery on ports facing end users (SW2):
```
configure terminal
interface fa0/1
 no cdp enable
 no lldp transmit
 no lldp receive
 exit
end
```
Optional timer tuning:
```
cdp timer 30
cdp holdtime 120
```

## Verification
```
show cdp
show cdp neighbors
show cdp neighbors detail
show cdp entry *
show cdp interface
show lldp neighbors
show lldp neighbors detail
```

## Task
From SW1 only, fill this table using `show cdp neighbors detail`:

| Local Interface | Neighbor | Neighbor Interface | Platform | Neighbor IP |
|---|---|---|---|---|
| | | | | |

## Files
- `lab06.pkt`, `screenshots/`
