# Phishing Incident Response Playbook

Framework: NIST SP 800-61 incident response lifecycle
Related ATT&CK techniques: T1566.001 (Spearphishing Attachment), T1566.002 (Spearphishing Link), T1204 (User Execution), T1078 (Valid Accounts)

## Scope and triggers

Use this playbook when any of the following is observed:

- A user reports a suspicious email, text, or voice message
- An email security tool flags a malicious link or attachment that reached an inbox
- A user says they clicked a link, opened an attachment, or entered credentials
- Several users receive the same unexpected message

## Roles

| Role | Responsibility |
| --- | --- |
| Incident commander | Owns decisions, priorities, and the timeline |
| Technical lead | Directs message analysis, containment, and cleanup |
| Help desk | Supports affected users and resets credentials |
| Communications lead | Sends user warnings and handles external messaging |
| Legal and privacy | Advises if credentials or personal data were exposed |

## 1. Preparation

- Give users one simple way to report suspicious messages
- Require multi-factor authentication for email and remote access
- Enable email authentication controls and attachment and link scanning
- Keep the ability to search for and remove a message from all mailboxes
- Run phishing awareness training and simulated exercises regularly

## 2. Detection and analysis

1. Collect the original message with full headers. Do not forward it in a way that strips them.
2. Open an incident record and start a timeline. Log every action with a time and owner.
3. Analyze the message: sender, reply-to address, links, attachments, and what it asks the reader to do.
4. Open links and attachments only in an isolated analysis environment.
5. Find every recipient of the same message or campaign.
6. Determine who interacted: who clicked, opened, replied, or entered credentials.
7. For users who interacted, check sign-in logs and endpoint alerts for signs of compromise.
8. Classify the outcome: reported only, clicked, credentials entered, or malware executed.

## 3. Containment, eradication, and recovery

### Containment

1. Remove the message from all mailboxes that received it.
2. Block the sender, domain, links, and attachment hashes.
3. For users who entered credentials, reset passwords and revoke active sessions at once.
4. For users who ran an attachment, isolate the device from the network.

### Eradication

1. Scan and clean, or rebuild, any device where malware executed.
2. Remove unauthorized inbox rules, forwarding, or application access on affected accounts.
3. Confirm no further copies of the message remain in quarantine releases or shared mailboxes.

### Recovery

1. Return accounts and devices to users once confirmed clean.
2. Monitor affected accounts and devices for at least 14 days.
3. Thank the users who reported. Reporting is the behavior you want repeated.

## 4. Post-incident activity

- Record how the message got past existing controls and how long it took to detect
- Track time from first delivery to report, and from report to removal
- Tune email filtering and detections based on what was learned
- Use the real message, with sensitive details removed, in future awareness training

## Escalation

Hand off to another playbook when the incident grows:

- Payment fraud or a hijacked mailbox: use the business email compromise playbook
- Encryption or ransom demand: use the ransomware playbook

## Communication

- Warn all recipients quickly with a short description of the message and what to do
- Tell users who interacted exactly what steps to take, without blame
- Route any external notification through the communications lead and legal

## Related detections

See the [detection rules library](https://github.com/LarryWarren/detection-rules): Office Application Launching a Command Shell and Suspicious Encoded PowerShell Command.