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

![40](screenshots/40.png)

**41** API test with curl and Python

![41](screenshots/41.png)

**42** Backup script output

![42](screenshots/42.png)

**43** Policy audit output

![43](screenshots/43.png)

**44** Address object creation output

![44](screenshots/44.png)

**45** Address objects in the GUI

![45](screenshots/45.png)

**46** Health report output

![46](screenshots/46.png)

**47** Configuration diff showing the new objects

![47](screenshots/47.png)

## Security notes
- Configuration backups are not published because they contain secrets. `*.conf` is in `.gitignore`.
- The API token is not in the repository.
- Certificate verification is disabled in the scripts because of the self-signed certificate. In production the FortiGate certificate would be trusted and verification enabled.
