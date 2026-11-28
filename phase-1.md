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

<img width="1918" height="982" alt="Screenshot 2026-11-28 122427" src="https://github.com/user-attachments/assets/6a57cfc7-8e6e-4e10-98a9-640f79d55a78" />


**02** Interfaces with aliases and addresses

<img width="1190" height="199" alt="1" src="https://github.com/user-attachments/assets/17d6b23a-c92e-44e3-b613-282e69635092" />


**03** Policy limit message

<img width="1652" height="229" alt="5" src="https://github.com/user-attachments/assets/8a0206d3-9df4-4c3d-a92a-96bda3da27d8" />


**04** Default route

<img width="1646" height="195" alt="6" src="https://github.com/user-attachments/assets/744bb2cb-955c-4001-87ea-75feeea9882f" />


**05** Trust-to-Untrust policy

<img width="1662" height="157" alt="8" src="https://github.com/user-attachments/assets/702e8ec8-4585-4879-b67b-2fe37611d9cf" />


**06** Forward Traffic log for Trust-to-Untrust

<img width="1644" height="171" alt="7" src="https://github.com/user-attachments/assets/8e7d2004-ed39-4cee-bcb5-9181f3670a01" />


**07** Trust-to-DMZ policy

<img width="1655" height="241" alt="9" src="https://github.com/user-attachments/assets/6b55961d-749a-4554-8609-3b8f695ad01e" />


**08** Forward Traffic log for Trust-to-DMZ without NAT

<img width="1651" height="109" alt="10" src="https://github.com/user-attachments/assets/4958ce7a-31a1-4448-816e-0bbfe0ddd3d6" />


<img width="1190" height="199" alt="1" src="https://github.com/user-attachments/assets/17c11453-20f0-4369-9c82-6974c6067808" />

<img width="829" height="558" alt="3" src="https://github.com/user-attachments/assets/3120f3b4-69d6-4b64-b077-ce0a928ad7b6" />



## Notes and limitations
- Ubuntu has a second interface in the Untrust segment, so the VIP was tested from the Windows host and not from Ubuntu.
- Trust-to-Untrust is a broad policy because the evaluation license allows only 3 policies in total.
- FortiGuard subscriptions are not available on the evaluation license.
