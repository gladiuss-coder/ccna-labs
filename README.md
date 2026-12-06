# CCNA 200-301 Hands-On Labs

Practical Cisco networking labs I built and tested while completing an instructor-led CCNA course.
Each lab includes the topology, addressing plan, full device configurations, verification commands, and screenshots of the results.

**Author:** Raed Alnuayri · Computer Science graduate · Jeddah, Saudi Arabia
**🌐 Live site:** https://gladiuss-coder.github.io/ccna-labs/ — interactive Arabic study guide with all labs, a subnet calculator, a binary converter and a 20-question quiz.

**Tools:** Cisco Packet Tracer · Cisco IOS CLI · GNS3 / EVE-NG (for features not in Packet Tracer)

## Skills demonstrated
`VLANs` `802.1Q Trunking` `STP / Rapid PVST+` `EtherChannel` `Static Routing` `OSPFv2` `IPv6` `HSRP/VRRP/GLBP` `ACLs` `NAT/PAT` `DHCP` `DNS` `SSH` `Port Security` `DHCP Snooping` `DAI` `Wireless / WLC`

## Lab index

| # | Lab | Area | Status |
|---|---|---|---|
| 01 | [Basic Switch Configuration & MAC Table](labs/01-basic-switch-config/) | Switching | ⬜ |
| 02 | [VLANs & 802.1Q Trunking](labs/02-vlan-trunking/) | Switching | ⬜ |
| 03 | [Voice VLAN](labs/03-voice-vlan/) | Switching | ⬜ |
| 04 | [Remote Management: Telnet vs SSH](labs/04-telnet-ssh-remote-access/) | Security | ⬜ |
| 05 | [EtherChannel – PAgP & LACP](labs/05-etherchannel/) | Switching | ⬜ |
| 06 | [CDP & LLDP Discovery](labs/06-cdp-lldp/) | Operations | ⬜ |
| 07 | [Spanning Tree – Root, Rapid PVST+, PortFast, BPDU Guard](labs/07-spanning-tree/) | Switching | ⬜ |
| 08 | [Basic Router Config & Password Recovery](labs/08-basic-router-password-recovery/) | Routing | ⬜ |
| 09 | [IPv4 Static & Default Routing](labs/09-static-routing-ipv4/) | Routing | ⬜ |
| 10 | [IPv6 Addressing & Static Routing](labs/10-static-routing-ipv6/) | Routing | ⬜ |
| 11 | [Single-Area OSPFv2](labs/11-ospf-single-area/) | Routing | ⬜ |
| 12 | [Floating Static Route](labs/12-floating-static-route/) | Routing | ⬜ |
| 13 | [First Hop Redundancy – HSRP, VRRP, GLBP](labs/13-fhrp-hsrp-vrrp-glbp/) | Routing | ⬜ |
| 14 | [Port Security](labs/14-port-security/) | Security | ⬜ |
| 15 | [DHCP Snooping & Dynamic ARP Inspection](labs/15-dhcp-snooping-dai/) | Security | ⬜ |
| 16 | [Access Control Lists](labs/16-access-control-lists/) | Security | ⬜ |
| 17 | [NAT – Static, Dynamic, PAT](labs/17-nat-pat/) | IP Services | ⬜ |
| 18 | [DHCP Server, Relay & DNS](labs/18-dhcp-dns-services/) | IP Services | ⬜ |
| 19 | [Wireless LAN with WLC](labs/19-wireless-wlc/) | Wireless | ⬜ |

✅ = completed and verified with screenshots · ⬜ = planned

## Repository structure
```
ccna-labs/
├── README.md
├── CCNA-Summary-AR.md        # course study notes (Arabic)
└── labs/
    └── NN-lab-name/
        ├── README.md         # objective, topology, configs, verification
        ├── labNN.pkt         # Packet Tracer file
        └── screenshots/      # proof of results
```

## Study notes
[CCNA course summary (Arabic)](CCNA-Summary-AR.md)
