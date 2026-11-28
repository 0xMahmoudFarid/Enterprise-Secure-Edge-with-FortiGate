# Phase 2: Dynamic Routing with OSPF and eBGP

## Goal
Peer FortiGate with FRRouting on Ubuntu using OSPF and eBGP, then control what the FortiGate accepts with a BGP prefix list.

## Design

| Device | AS | Router ID | Address on Untrust |
|---|---|---|---|
| FortiGate (FGT-Edge) | 65001 | 1.1.1.1 | 192.168.38.20 |
| FRRouting on Ubuntu | 65002 | 2.2.2.2 | 192.168.38.21 |

- Peering segment: 192.168.38.0/24 (port3)
- FRR advertises a dummy network: 172.16.60.0/24 on dummy1
- FortiGate advertises the Trust and DMZ networks: 10.0.1.0/24 and 10.0.2.0/24

## What I did
1. Installed FRRouting 8.4.4 on Ubuntu and enabled the ospfd and bgpd daemons.
2. Created the dummy1 interface with 172.16.60.1/24.
3. **OSPF**:
   - FortiGate: router ID 1.1.1.1, area 0.0.0.0, network 192.168.38.0/24 and redistribution of connected routes, so Trust and DMZ are advertised without running OSPF on those ports.
   - FRR: router ID 2.2.2.2, area 0 for 192.168.38.0/24 and 172.16.60.0/24, with dummy1 set to passive.
4. Tested from Kali with ping and traceroute to 172.16.60.1 through the FortiGate.
5. **eBGP**:
   - FortiGate: local AS 65001, neighbor 192.168.38.21 remote AS 65002, networks 10.0.1.0/24 and 10.0.2.0/24.
   - FRR: neighbor 192.168.38.20 remote AS 65001, network 172.16.60.0/24. I disabled the eBGP policy requirement so routes could be exchanged before the filter was added.
6. **Prefix filtering**: FRR also announced 172.16.61.0/24. On the FortiGate I created the prefix list ALLOW-60-ONLY that permits only 172.16.60.0/24 and applied it inbound on the neighbor, then did a soft reset.

## Verification

**12** FRR version and running services

![12](screenshots/12.png)

**13** dummy1 address on Ubuntu

![13](screenshots/13.png)

**14** OSPF configuration on FortiGate

![14](screenshots/14.png)

**15** OSPF neighbor and routes on FRR

![15](screenshots/15.png)

**16** OSPF neighbor and routing table on FortiGate

![16](screenshots/16.png)

**17** Ping and traceroute from Kali to 172.16.60.1

![17](screenshots/17.png)

**18** FortiGate routing entry for 172.16.60.0/24

![18](screenshots/18.png)

**19** Forward Traffic log for the test

![19](screenshots/19.png)

**20** BGP configuration on FortiGate

![20](screenshots/20.png)

**21** BGP summary on FRR

![21](screenshots/21.png)

**22** BGP summary and routes on FortiGate

![22](screenshots/22.png)

**23** BGP routes before the filter

![23](screenshots/23.png)

**24** Prefix list ALLOW-60-ONLY

![24](screenshots/24.png)

**25** BGP routes and ping results after the filter

![25](screenshots/25.png)

## Notes and limitations
- The dummy1 interface and its addresses are not persistent and must be recreated after an Ubuntu reboot.
- Only one static route (the default route) is configured. All other routes in this phase are learned dynamically.
