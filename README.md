# Enterprise Secure Edge with FortiGate NGFW

Hands-on project on FortiGate-VM (FortiOS v8.0.2, evaluation license) on VMware Workstation: perimeter security, dynamic routing, hardening and REST API automation.


<img width="1672" height="941" alt="file_0000000075048246b4e4e9a7cfad433f" src="https://github.com/user-attachments/assets/e1501d94-2216-4794-9233-16d93f45a822" />


## Topology
| Interface | Zone | Network |
|---|---|---|
| port1 | Trust | 10.0.1.0/24 (FortiGate 10.0.1.1, Kali 10.0.1.10) |
| port2 | DMZ | 10.0.2.0/24 (Ubuntu web server 10.0.2.10) |
| port3 | Untrust | 192.168.38.0/24 (FortiGate .20, Ubuntu FRRouting .21) |

## Phases
| Phase | Topic | Folder |
|---|---|---|
| 1 | Perimeter, NAT, DMZ and VIP | phase1-perimeter-dmz |
| 2 | OSPF and eBGP with FRRouting, prefix filtering | phase2-dynamic-routing |
| 3 | Admin hardening, local-in policy, DoS policy | phase3-hardening |
| 4 | REST API automation with Python | phase4-automation |

## Results
- OSPF Full and eBGP Established between FortiGate and FRRouting
- VIP publishing the DMZ web server on 192.168.38.20:8080, tested from the Windows host
- Python scripts for config backup, policy audit, address object creation and a health report

## Limitations
- Evaluation license: 3 interfaces, 3 firewall policies, 1 vCPU and 2 GB RAM
- Management shares port1 with the Trust zone because of the 3 interface limit
- Trust-to-Untrust policy is any-any-ALL to fit the 3 policy limit
- FortiGuard subscriptions are not available on the evaluation license
- DoS thresholds were lowered for demonstration
- dummy1 on Ubuntu is not persistent after reboot
- Config backups are not published because they contain secrets
