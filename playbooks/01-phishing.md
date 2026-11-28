# Playbook: Phishing Email

**Trigger:** A user reports a suspicious email, or the mail gateway flags one.
**Severity:** Medium (High if a user clicked the link or entered a password)
**MITRE ATT&CK:** T1566 - Phishing

## 1. Triage
- [ ] Get the original email as `.eml` (not a forward or a screenshot)
- [ ] Check sender, Reply-To and Return-Path - do the domains match?
- [ ] Check SPF / DKIM / DMARC results in the headers
- [ ] Extract links and attachments **without opening them**
- [ ] Check URLs, domains and file hashes on VirusTotal / urlscan.io

## 2. Scope
- [ ] Search the mail gateway: who else got this email? (same sender, subject, or URL)
- [ ] Check proxy/DNS logs: did anyone visit the link?
- [ ] Ask the user: did you click, download, or type a password?

## 3. Containment
- [ ] Delete the email from all mailboxes
- [ ] Block the sender domain and the URLs on the mail gateway and proxy
- [ ] If a password was entered: **reset the password and revoke active sessions**
- [ ] If an attachment was opened: isolate the computer and follow the [malware playbook](03-malware-endpoint.md)

## 4. Recovery
- [ ] Check the account's sign-in logs for logins from unknown places
- [ ] Check for new mailbox rules (attackers often add auto-forward rules)

## 5. Close the ticket
- [ ] Write a short summary: what happened, who was affected, what was done
- [ ] Thank the user for reporting
- [ ] Add the IOCs to the block list / threat intel platform
