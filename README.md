# Incident Response Playbooks

Practical incident response playbooks structured on the NIST SP 800-61 lifecycle: preparation; detection and analysis; containment, eradication, and recovery; and post-incident activity. Each playbook lists its triggers, roles, step-by-step actions, communication guidance, and related MITRE ATT&CK techniques.

## Playbooks

| Playbook | Key ATT&CK techniques |
| --- | --- |
| [Ransomware](playbooks/ransomware.md) | T1486, T1490, T1070.001 |
| [Business email compromise](playbooks/business_email_compromise.md) | T1566, T1078, T1114.003, T1534 |
| [Phishing](playbooks/phishing.md) | T1566.001, T1566.002, T1204, T1078 |
| [Insider threat](playbooks/insider_threat.md) | T1078, T1567, T1052, T1485 |

## How to use

Adapt each playbook to your organization's tools, contacts, and legal obligations before relying on it. These are starting points, not a substitute for your own tested plan.

## License

Free to use and adapt under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Larry Warren.

## About

Built by Larry Warren, an incident response and cyber crisis management professional. Detections that pair with these playbooks are in the [detection rules library](https://github.com/LarryWarren/detection-rules).