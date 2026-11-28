# Phase 3: Hardening and Attack Defense

## Goal
Restrict administrative access to the FortiGate, apply least privilege to administrators and test basic attack detection from Kali.

## What I did
1. **Baseline**: took a VM snapshot, then scanned the FortiGate from Kali with nmap (ports 22, 23, 80 and 443) and reviewed the Administrators page. The admin account had no trusted hosts configured.
2. **Trusted hosts**: restricted the admin account to 10.0.1.10/32 (Kali). A request from a second source address (10.0.1.11) was tested against the GUI.
3. **Least privilege**: created the admin profile `readonly-audit` with read-only access and a local administrator `auditor` that is also limited to 10.0.1.10/32. Logging in as `auditor` showed that changes cannot be saved.
4. **Local-in policy** on port1:
   - ACCEPT HTTPS, SSH and PING from the address object Kali-Admin (10.0.1.10).
   - DENY HTTPS and SSH from any other source, placed after the ACCEPT rule.
   - Re-tested from 10.0.1.10 (allowed) and 10.0.1.11 (blocked).
5. **DoS policy** `DoS-Trust` on port1 with logging and Block for these anomalies:

| Anomaly | Threshold |
|---|---|
| tcp_syn_flood | 200 |
| tcp_port_scan | 100 |
| icmp_flood | 100 |

6. **Attack test** from Kali against the DMZ server 10.0.2.10 with nmap (SYN scan), hping3 (SYN flood) and hping3 (ICMP flood), then reviewed the anomaly logs.
7. **Before and after**: repeated the scan against 10.0.1.1 and saved the local-in and DoS configuration from the CLI.

## Verification

**26** Baseline nmap against the FortiGate

![26](screenshots/26.png)

**27** Administrators page before hardening

![27](screenshots/27.png)

**28** Admin account with trusted host

![28](screenshots/28.png)

**29** Access test from allowed and non-allowed source addresses

![29](screenshots/29.png)

**30** Admin profile readonly-audit

![30](screenshots/30.png)

**31** auditor account unable to save changes

![31](screenshots/31.png)

**32** Local-in policies

![32](screenshots/32.png)

**33** Access tests after the local-in policies

![33](screenshots/33.png)

**34** DoS policy list

![34](screenshots/34.png)

**35** DoS anomaly settings

![35](screenshots/35.png)

**36** Attack commands from Kali

![36](screenshots/36.png)

**37** Anomaly logs

![37](screenshots/37.png)

**38** Scans from allowed and non-allowed source addresses after hardening

![38](screenshots/38.png)

**39** Local-in and DoS configuration from the CLI

![39](screenshots/39.png)

## Notes and limitations
- Management shares port1 with the Trust zone because the evaluation license allows only 3 interfaces. Trusted hosts and local-in policy are used to compensate.
- The local-in policies did not count against the firewall policy limit of the evaluation license.
- The DoS policy is applied on the Trust interface so it can be tested from Kali. In production it would be applied on the Untrust interface.
- DoS thresholds were lowered on purpose so the detection triggers in a small environment.
- FortiGuard IPS signatures are not available on the evaluation license.
