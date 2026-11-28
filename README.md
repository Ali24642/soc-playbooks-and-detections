# SOC Playbooks & Detection Rules

A beginner collection of **incident response playbooks** and **Sigma detection rules** for common SOC alerts.

A playbook is a step-by-step guide that tells a SOC analyst what to do when a certain alert fires. A detection rule tells the SIEM *when* to fire that alert. This repo connects both.

## Playbooks

| Playbook | Alert type | Severity |
|----------|-----------|----------|
| [Phishing Email](playbooks/01-phishing.md) | User reported / mail gateway | Medium |
| [Brute-Force Login](playbooks/02-brute-force.md) | Many failed logins | Medium -> High |
| [Malware on Endpoint](playbooks/03-malware-endpoint.md) | EDR / antivirus alert | High |

Every playbook follows the same flow (based on the NIST incident response lifecycle):

```
Detection -> Triage -> Containment -> Eradication -> Recovery -> Lessons learned
```

## Sigma rules

[Sigma](https://github.com/SigmaHQ/sigma) is a generic format for detection rules. You write the rule once and convert it to Splunk, Elastic, Microsoft Sentinel, etc.

| Rule | Detects | MITRE ATT&CK |
|------|---------|--------------|
| [win_bruteforce_failed_logons.yml](sigma-rules/win_bruteforce_failed_logons.yml) | Many failed Windows logons (Event ID 4625) | T1110 |
| [win_new_local_admin.yml](sigma-rules/win_new_local_admin.yml) | User added to local Administrators (Event ID 4732) | T1098 |
| [win_encoded_powershell.yml](sigma-rules/win_encoded_powershell.yml) | PowerShell started with `-EncodedCommand` | T1059.001 |
| [win_security_log_cleared.yml](sigma-rules/win_security_log_cleared.yml) | Security event log was cleared (Event ID 1102) | T1070.001 |

### Convert a rule to Splunk (example)

```bash
pip install sigma-cli
sigma plugin install splunk
sigma convert -t splunk -p splunk_windows sigma-rules/win_encoded_powershell.yml
```

## Important Windows Event IDs (cheat sheet)

| Event ID | Meaning |
|----------|---------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Logon with admin privileges |
| 4720 | User account created |
| 4732 | User added to a local group |
| 4688 | New process created |
| 1102 | Security log cleared |

## What I learned

- How a SOC handles an alert from start to finish
- The NIST incident response phases
- Writing detection rules in Sigma format and mapping them to MITRE ATT&CK
