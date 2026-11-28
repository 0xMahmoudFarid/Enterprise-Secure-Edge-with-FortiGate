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

<img width="1648" height="330" alt="26" src="https://github.com/user-attachments/assets/1dcff4fc-db07-45e1-9996-5e2d50c456c4" />

**27** Administrators page before hardening

<img width="1252" height="79" alt="27" src="https://github.com/user-attachments/assets/92b65232-9692-4419-bb40-c620ab6cb0cd" />


**28** Admin account with trusted host

<img width="1094" height="730" alt="28" src="https://github.com/user-attachments/assets/7d1792dd-5907-43de-8256-cb2758a061df" />


**29** Access test from allowed and non-allowed source addresses

<img width="1658" height="112" alt="29" src="https://github.com/user-attachments/assets/c2bfcf8c-499b-4232-a840-a000d26d6bb1" />


**30** Admin profile readonly-audit

<img width="1031" height="436" alt="30" src="https://github.com/user-attachments/assets/5b5c854c-9382-450d-ba2e-93488513f420" />


**31** auditor account unable to save changes

<img width="1919" height="926" alt="31" src="https://github.com/user-attachments/assets/224c38b1-3067-4033-b802-6b165a1e62b8" />


**32** Local-in policies

<img width="1539" height="874" alt="32" src="https://github.com/user-attachments/assets/b098f90d-754e-49f6-aafa-c449ffcf5bc1" />

**33** Access tests after the local-in policies

<img width="1672" height="190" alt="33" src="https://github.com/user-attachments/assets/b3243e60-a6a2-4870-8d5f-6873e4b740b4" />


**34** DoS policy list

<img width="1837" height="373" alt="34" src="https://github.com/user-attachments/assets/87f98bea-a792-4dd4-8bfe-45f665f386ca" />


**35** DoS anomaly settings

<img width="1666" height="100" alt="35" src="https://github.com/user-attachments/assets/da9cb916-0d15-4638-a52d-0c052ce44943" />


**36** Attack commands from Kali

<img width="1463" height="849" alt="36" src="https://github.com/user-attachments/assets/6988a404-5a90-46a6-ab9c-7fd888953c64" />


**37** Anomaly logs

<img width="1135" height="866" alt="37" src="https://github.com/user-attachments/assets/84aead8e-7b5c-4e2c-b184-f4066ec85076" />


**38** Scans from allowed and non-allowed source addresses after hardening

<img width="1655" height="333" alt="38" src="https://github.com/user-attachments/assets/b8515733-9bcf-4149-af59-b73b4f4393ec" />


**39** Local-in and DoS configuration from the CLI

<img width="1127" height="587" alt="39" src="https://github.com/user-attachments/assets/a0b13512-f578-4d50-94f9-9c9db8c9951f" />


## Notes and limitations
- Management shares port1 with the Trust zone because the evaluation license allows only 3 interfaces. Trusted hosts and local-in policy are used to compensate.
- The local-in policies did not count against the firewall policy limit of the evaluation license.
- The DoS policy is applied on the Trust interface so it can be tested from Kali. In production it would be applied on the Untrust interface.
- DoS thresholds were lowered on purpose so the detection triggers in a small environment.
- FortiGuard IPS signatures are not available on the evaluation license.
