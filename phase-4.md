# Phase 4: Automation with the FortiOS REST API

## Goal
Automate common firewall operations from Kali with Python and the FortiOS REST API, using a dedicated API account instead of the super admin.

## Scripts

| Script | Purpose |
|---|---|
| fgt_test.py | Checks API access and prints the FortiOS version |
| fgt_backup.py | Downloads the full configuration to a timestamped file |
| fgt_audit.py | Reads the firewall policies and flags risky settings |
| fgt_objects.py | Creates address objects through the API and lists them back |
| fgt_report.py | Writes a short health report (version, OSPF, BGP, policy and object counts) |

Sample outputs are saved in `audit.txt`, `objects.txt` and `report.md`.

## What I did
1. Created the admin profile `api-automation` (read access, plus read/write on Policy & Objects) and a REST API administrator `api-lab` restricted to the trusted host 10.0.1.10/32.
2. Stored the API token in a file with permissions 600 and loaded it into an environment variable. The token is never written in the scripts or committed.
3. Tested access early with curl and Python. The TLS connection worked with certificate verification disabled because the FortiGate uses a self-signed certificate.
4. **Backup**: the first version used GET and returned HTTP 405. On FortiOS v8.0.2 the backup endpoint requires POST, so the script now uses POST.
5. **Audit**: the script flags any-any-ALL, service ALL, missing logging and disabled policies. It correctly flags Trust-to-Untrust, which is intentionally broad because of the 3 policy limit.
6. **Objects**: created API-OSPF-60 and API-DMZ-Web through the API and confirmed them in the GUI.
7. **Report**: collected version, OSPF and BGP neighbor states, policy count and address object count into a Markdown file, then compared two configuration backups with diff.

## Verification

**40** Administrators page showing the REST API administrator

<img width="989" height="817" alt="40" src="https://github.com/user-attachments/assets/24154b02-11bb-4dc3-9c5c-cd68b98cfa81" />


**41** API test with curl and Python

<img width="1170" height="76" alt="41" src="https://github.com/user-attachments/assets/b04c5910-540b-479b-a4b4-142516b12f83" />


**42** Backup script output

<img width="329" height="177" alt="42" src="https://github.com/user-attachments/assets/d96696cf-0c6d-4353-b04c-33ad513a7e67" />


**43** Policy audit output

<img width="427" height="134" alt="43" src="https://github.com/user-attachments/assets/22610fe4-73e0-47d1-8014-935f87252f21" />


**44** Address object creation output

<img width="551" height="235" alt="44" src="https://github.com/user-attachments/assets/2c5623c8-5ecc-4b3a-bf4f-0e145a6570d7" />


**45** Address objects in the GUI

<img width="617" height="182" alt="45" src="https://github.com/user-attachments/assets/4d0c75ea-ae0d-48dc-a549-26701e54642f" />


**46** Health report output

<img width="652" height="499" alt="46" src="https://github.com/user-attachments/assets/65c3fe68-c724-435a-8274-ec03706550e6" />


## Security notes
- Configuration backups are not published because they contain secrets. `*.conf` is in `.gitignore`.
- The API token is not in the repository.
- Certificate verification is disabled in the scripts because of the self-signed certificate. In production the FortiGate certificate would be trusted and verification enabled.
