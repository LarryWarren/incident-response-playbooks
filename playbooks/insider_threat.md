# Insider Threat Incident Response Playbook

Framework: NIST SP 800-61 incident response lifecycle
Related ATT&CK techniques: T1078 (Valid Accounts), T1567 (Exfiltration Over Web Service), T1052 (Exfiltration Over Physical Medium), T1485 (Data Destruction)

## Scope and triggers

Use this playbook when a current or former employee, contractor, or partner is suspected of misusing authorized access. Triggers include:

- Large or unusual downloads, uploads to personal cloud storage, or use of removable media
- Access to data or systems outside a person's role, or at unusual hours
- Activity by an account that belongs to someone who has resigned or been terminated
- A report from a manager, coworker, or HR about concerning behavior tied to data or systems
- Deletion or sabotage of data, code, or infrastructure

## Roles

| Role | Responsibility |
| --- | --- |
| Incident commander | Owns decisions, priorities, and the timeline |
| HR lead | Owns employment actions and employee communication |
| Legal counsel | Directs the investigation's legal limits and evidence handling |
| Technical lead | Collects and analyzes evidence, applies access controls |
| Executive sponsor | Approves actions with business or legal impact |

## Handling principles

- Limit knowledge of the case to those who need it. Do not alert the person under review.
- Treat the matter as unproven until evidence is confirmed. Unusual activity often has an innocent explanation.
- Involve HR and legal before any monitoring beyond normal practice or any action against the person.
- Follow company policy and applicable privacy and employment law at every step.

## 1. Preparation

- Define acceptable use and monitoring in policy, and have staff acknowledge it
- Apply least privilege and review access regularly
- Log access to sensitive data, file transfers, and removable media use
- Link HR offboarding to prompt removal of all access
- Agree in advance how HR, legal, and security will work together on these cases

## 2. Detection and analysis

1. Open a restricted incident record and start a timeline. Log every action with a time and owner.
2. Brief HR and legal, and agree on the scope of the investigation.
3. Confirm the facts: which account, what data or systems, when, and how much.
4. Check whether the activity fits the person's role and normal work pattern.
5. Rule out a compromised account. An outside attacker using stolen credentials looks similar.
6. Preserve evidence with a documented chain of custody: logs, device images, and email records.
7. Assess impact: what data left, where it went, and who is affected.

## 3. Containment, eradication, and recovery

### Containment

1. Agree on timing with HR and legal before restricting access, so evidence is not lost and the person is not tipped off early.
2. Reduce or suspend the account's access to sensitive systems when approved.
3. Secure company devices and block transfers to personal storage or removable media.
4. For sabotage in progress, act at once to protect systems, then inform HR and legal.

### Eradication

1. Remove all access for the person when directed: accounts, tokens, keys, remote access, and physical badges.
2. Change shared passwords and secrets the person knew.
3. Look for anything left behind, such as extra accounts, scheduled jobs, or forwarding rules.

### Recovery

1. Restore deleted or altered data from backup and verify its integrity.
2. Pursue return or deletion of company data through legal channels.
3. Monitor related accounts and systems for at least 30 days.

## 4. Post-incident activity

- Hold a restricted lessons-learned review with HR, legal, and security
- Record how the activity was detected and how long it went unnoticed
- Fix the access, logging, or offboarding gap that allowed it
- Update policy, training, and detections based on findings

## Communication

- Keep all communication need-to-know and in approved channels
- HR leads any conversation with the person involved
- Legal decides on law enforcement contact and any regulatory or customer notification
- Do not discuss the case with coworkers or in general team channels

## Related detections

See the [detection rules library](https://github.com/LarryWarren/detection-rules): New Local User Account Created, Scheduled Task Created From Command Line, and Windows Event Log Cleared With Wevtutil.