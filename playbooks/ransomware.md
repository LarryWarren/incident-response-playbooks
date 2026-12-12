# Ransomware Incident Response Playbook

Framework: NIST SP 800-61 incident response lifecycle
Related ATT&CK techniques: T1486 (Data Encrypted for Impact), T1490 (Inhibit System Recovery), T1070.001 (Clear Windows Event Logs)

## Scope and triggers

Use this playbook when any of the following is observed:

- Files renamed with an unfamiliar extension, or a ransom note found on a system
- Volume shadow copies deleted or backups tampered with
- Endpoint or SIEM alerts for mass file modification
- A user reports they cannot open files

## Roles

| Role | Responsibility |
| --- | --- |
| Incident commander | Owns decisions, priorities, and the timeline |
| Technical lead | Directs containment, analysis, and recovery |
| Communications lead | Handles internal and external messaging |
| Legal and privacy | Advises on notification duties and law enforcement contact |
| Executive sponsor | Approves business-impact decisions |

## 1. Preparation

- Keep offline, tested backups of critical systems
- Maintain an out-of-band communication channel in case email and chat are unavailable
- Keep an up-to-date asset inventory and a list of critical business services
- Run a ransomware tabletop exercise at least once a year

## 2. Detection and analysis

1. Confirm the incident: identify the ransom note, file extension, and affected hosts.
2. Open an incident record and start a timeline. Log every action with a time and owner.
3. Determine scope: which hosts, accounts, and file shares are affected.
4. Identify the initial access method, such as phishing, exposed remote access, or stolen credentials.
5. Preserve evidence before making changes: memory image, disk image, and relevant logs.
6. Check for data theft. Many ransomware groups steal data before encrypting.
7. Assign a severity level and brief the incident commander.

## 3. Containment, eradication, and recovery

### Containment

1. Isolate affected hosts from the network. Do not power them off, because memory evidence would be lost.
2. Disable compromised accounts and reset credentials, starting with privileged accounts.
3. Block known malicious addresses, domains, and file hashes.
4. Protect backups: disconnect them from the network and confirm they are intact.

### Eradication

1. Remove persistence such as scheduled tasks, new services, and unauthorized accounts.
2. Close the initial access path. Patch the vulnerability or disable the exposed service.
3. Rebuild affected systems from known-good images. Do not clean them in place.

### Recovery

1. Restore data from the most recent clean backup. Scan it before reconnecting.
2. Bring systems back in order of business priority.
3. Monitor restored systems closely for at least 30 days for signs of return.

## 4. Post-incident activity

- Hold a lessons-learned review within two weeks
- Record root cause, timeline, impact, and what worked or failed
- Update detections, this playbook, and backup procedures based on findings
- Track every improvement action to completion with a named owner

## Communication

- Use the out-of-band channel until normal systems are confirmed clean
- Give leadership updates on a fixed schedule, such as every four hours
- Route all external statements through the communications lead and legal
- Assess regulatory, contractual, and customer notification duties early

## Decision point: ransom payment

Payment is a business and legal decision for executives and counsel. It does not guarantee recovery, and it may be restricted by sanctions law. Involve law enforcement and legal counsel before any contact with the attacker.

## Related detections

See the [detection rules library](https://github.com/LarryWarren/detection-rules): Volume Shadow Copies Deleted, Windows Event Log Cleared With Wevtutil, and Remote Execution With PsExec.