# Playbook: Brute-Force Login

**Trigger:** Many failed logins for one account or from one IP in a short time.
**Severity:** Medium (High if a successful login follows the failures)
**MITRE ATT&CK:** T1110 - Brute Force

## 1. Triage
- [ ] Which source IP(s)? Internal or external?
- [ ] Which account(s) were targeted? One account (brute force) or many accounts (password spraying)?
- [ ] Which service? (VPN, RDP, SSH, Office 365, web app)
- [ ] Check the source IP reputation on AbuseIPDB / VirusTotal

## 2. Most important question
> **Was there a successful login after the failures?**

- Windows: look for Event ID **4624** after many **4625** from the same IP
- Linux: look for `Accepted password` after many `Failed password` in `/var/log/auth.log`

## 3. Containment
- [ ] Block the source IP on the firewall
- [ ] If a login succeeded: disable the account, reset the password, revoke sessions
- [ ] If the source is internal: the source machine may be infected - investigate it

## 4. Eradication & Recovery
- [ ] Enable MFA on the targeted service
- [ ] Turn on account lockout policy
- [ ] SSH: disable password login, use keys, set `PermitRootLogin no`
- [ ] Do not expose RDP directly to the internet

## 5. Close the ticket
- [ ] Document IPs, accounts, timeline and actions taken
