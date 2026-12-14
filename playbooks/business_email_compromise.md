# Business Email Compromise Incident Response Playbook

Framework: NIST SP 800-61 incident response lifecycle
Related ATT&CK techniques: T1566 (Phishing), T1078 (Valid Accounts), T1114.003 (Email Forwarding Rule), T1534 (Internal Spearphishing)

## Scope and triggers

Use this playbook when any of the following is observed:

- A request to change payment or bank details that was not verified by phone
- A user reports an email they did not send, or replies to messages they never wrote
- Sign-ins to a mailbox from an unusual location or device
- New inbox rules that forward, hide, or delete messages
- A payment sent to an account later found to be fraudulent

## Roles

| Role | Responsibility |
| --- | --- |
| Incident commander | Owns decisions, priorities, and the timeline |
| Technical lead | Directs mailbox investigation and account recovery |
| Finance lead | Contacts the bank and halts or recalls payments |
| Communications lead | Handles internal and external messaging |
| Legal and privacy | Advises on notification duties and law enforcement contact |

## 1. Preparation

- Require multi-factor authentication on all mailboxes
- Require phone verification, using a known number, for any change to payment details
- Enable and retain mailbox audit and sign-in logs
- Keep bank fraud contacts and the payment recall procedure easy to find
- Train finance and executive assistants to recognize payment fraud

## 2. Detection and analysis

1. Confirm the incident: identify the affected mailbox, the suspicious messages, and any payment involved.
2. Open an incident record and start a timeline. Log every action with a time and owner.
3. If money was sent, tell the finance lead at once. Speed decides whether funds can be recovered.
4. Review sign-in logs for the account: locations, devices, and times that do not match the user.
5. Review mailbox rules, forwarding settings, and delegated access for changes the user did not make.
6. Identify what the attacker read or sent, and which contacts received messages from the account.
7. Determine how the account was compromised, such as phishing, password reuse, or a stolen session.
8. Check whether other accounts received the same phishing message or show similar sign-ins.

## 3. Containment, eradication, and recovery

### Containment

1. Reset the account password and revoke all active sessions and tokens.
2. Remove malicious inbox rules, forwarding addresses, and unauthorized delegates.
3. Ask the bank to recall or freeze any fraudulent payment, and report it to law enforcement.
4. Block the sender addresses, domains, and links used in the attack.

### Eradication

1. Re-register multi-factor authentication for the account and remove unknown devices.
2. Remove phishing messages from all other mailboxes that received them.
3. Review and remove any applications the attacker granted access to the account.

### Recovery

1. Return the account to the user once it is confirmed clean.
2. Warn contacts who received messages from the compromised account.
3. Monitor the account and related accounts for at least 30 days.

## 4. Post-incident activity

- Hold a lessons-learned review within two weeks
- Record root cause, timeline, financial impact, and what worked or failed
- Fix the control gap that allowed the compromise or the payment
- Update payment verification procedures and user training based on findings

## Communication

- Notify finance leadership and executives early if money or sensitive data is involved
- Tell affected vendors or customers through a verified channel, not by replying to the suspicious thread
- Route all external statements through the communications lead and legal
- Assess regulatory, contractual, and insurance notification duties early

## Related detections

See the [detection rules library](https://github.com/LarryWarren/detection-rules) for endpoint detections that pair with this playbook.