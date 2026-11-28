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

<img width="1919" height="269" alt="12" src="https://github.com/user-attachments/assets/49640085-4b5b-4bf8-b903-bbe87c193bfd" />


**13** dummy1 address on Ubuntu

<img width="854" height="107" alt="13" src="https://github.com/user-attachments/assets/64f54f1a-b38f-4c2d-9426-5fbcbbfe500b" />


**14** OSPF configuration on FortiGate

<img width="1651" height="320" alt="14" src="https://github.com/user-attachments/assets/6ea37a5e-7715-4668-9686-a5ec7ce5d7df" />


**15** OSPF neighbor and routes on FRR

<img width="1619" height="389" alt="15" src="https://github.com/user-attachments/assets/f1994282-c182-4b08-92ba-c6c86213b577" />


**16** OSPF neighbor and routing table on FortiGate

<img width="1856" height="579" alt="16" src="https://github.com/user-attachments/assets/e2514207-50a0-4e12-851a-80c44254e023" />


**17** Ping and traceroute from Kali to 172.16.60.1

<img width="973" height="461" alt="17" src="https://github.com/user-attachments/assets/3fcc0367-b8cf-40a1-b8df-593e3e572912" />


**18** FortiGate routing entry for 172.16.60.0/24

<img width="587" height="274" alt="18" src="https://github.com/user-attachments/assets/76b7a740-3d50-41fd-b5a6-a7d0d9ee7d9e" />


**19** Forward Traffic log for the test

<img width="1662" height="189" alt="19" src="https://github.com/user-attachments/assets/af11fe3f-02cd-4281-a153-30d3ee124177" />


**20** BGP configuration on FortiGate

<img width="1658" height="243" alt="20" src="https://github.com/user-attachments/assets/26e8abc5-7e2b-4630-b80c-5e3e6496d42a" />


**21** BGP summary on FRR

<img width="1174" height="433" alt="21" src="https://github.com/user-attachments/assets/76e4e1c9-e854-420c-b996-b9df169268a4" />


**22** BGP summary and routes on FortiGate

<img width="1226" height="783" alt="22" src="https://github.com/user-attachments/assets/6cd4ed2f-5b03-4d57-8f22-16992197a100" />


**23** BGP routes before the filter

<img width="941" height="393" alt="23" src="https://github.com/user-attachments/assets/b62bdae1-88ef-4dc1-8875-53991acecc9e" />

**24** Prefix list ALLOW-60-ONLY

<img width="1627" height="109" alt="24" src="https://github.com/user-attachments/assets/a295fecd-dcda-4b36-b934-c839bfe17196" />


**25** BGP routes and ping results after the filter

<img width="1125" height="332" alt="25" src="https://github.com/user-attachments/assets/e02ed42d-e896-4446-9dc3-4b2bd3cc705e" />


## Notes and limitations
- The dummy1 interface and its addresses are not persistent and must be recreated after an Ubuntu reboot.
- Only one static route (the default route) is configured. All other routes in this phase are learned dynamically.
