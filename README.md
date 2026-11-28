# Phase 1: Perimeter, NAT, DMZ and VIP

## Goal
Build a three-zone perimeter on FortiGate-VM (FortiOS v8.0.2, evaluation license) with source NAT, a DMZ web server and a virtual IP that publishes it to the Untrust side.

## Design

| Port | Zone | VMnet | Address |
|---|---|---|---|
| port1 | TRUST | VMnet2 | 10.0.1.1/24 |
| port2 | DMZ | VMnet3 | 10.0.2.1/24 |
| port3 | UNTRUST | VMnet8 | 192.168.38.20/24 |

| Host | Address | Role |
|---|---|---|
| Kali Linux | 10.0.1.10 | Admin workstation in Trust |
| Ubuntu (ens33) | 10.0.2.10 | Apache web server in DMZ |
| Ubuntu (ens37) | 192.168.38.21 | Untrust side peer (used for routing in Phase 2) |
| Windows host | 192.168.38.1 | Client used to test the VIP |

The evaluation license allows only 3 interfaces, so management shares port1 with the Trust zone.

## What I did
1. Set the VM to 1 vCPU and 2 GB RAM with 3 adapters mapped to VMnet2, VMnet3 and VMnet8.
2. Booted the VM, set the admin password, configured port1 from the console and opened the GUI from Kali at https://10.0.1.1. Set the hostname to FGT-Edge.
3. Configured port2 and port3 and added the aliases TRUST, DMZ and UNTRUST.
4. Tested the license limit on firewall policies. The GUI refused to create a policy beyond the limit and showed a "maximum number reached" message. I removed the test policies afterwards.
5. Added a default route 0.0.0.0/0 via 192.168.38.2 on port3 and set DNS to 8.8.8.8 and 1.1.1.1.
6. Created the three firewall policies:
   - **Trust-to-Untrust**: ACCEPT, NAT using the outgoing interface address, all sessions logged.
   - **Trust-to-DMZ**: ACCEPT for PING, HTTP, HTTPS and SSH, NAT off.
   - **Untrust-to-DMZ-Web**: ACCEPT with destination VIP-Web, NAT off.
7. Created **VIP-Web** on port3: external 192.168.38.20:8080 mapped to 10.0.2.10:80 (TCP, static NAT).

## Verification

**01** Dashboard showing FGT-Edge and v8.0.2

![01](screenshots/01.png)

**02** Interfaces with aliases and addresses

![02](screenshots/02.png)

**03** Policy limit message

![03](screenshots/03.png)

**04** Default route

![04](screenshots/04.png)

**05** Trust-to-Untrust policy

![05](screenshots/05.png)

**06** Forward Traffic log for Trust-to-Untrust

![06](screenshots/06.png)

**07** Trust-to-DMZ policy

![07](screenshots/07.png)

**08** Forward Traffic log for Trust-to-DMZ without NAT

![08](screenshots/08.png)

**09** VIP-Web configuration

![09](screenshots/09.png)

**10** The three firewall policies

![10](screenshots/10.png)

**11** DMZ web page opened through the VIP from the Windows host, with the matching log

![11](screenshots/11.png)

## Notes and limitations
- Ubuntu has a second interface in the Untrust segment, so the VIP was tested from the Windows host and not from Ubuntu.
- Trust-to-Untrust is a broad policy because the evaluation license allows only 3 policies in total.
- FortiGuard subscriptions are not available on the evaluation license.
