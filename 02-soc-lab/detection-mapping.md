# Detection to MITRE ATT&CK mapping
| Rule ID | Behaviour | Data source | ATT&CK technique | Tested? | False-positive notes |
|---------|-----------|-------------|------------------|---------|----------------------|
| 100100 | Repeated SSH failures | auth.log | T1110.001 Brute Force: Password Guessing | [TODO] | Admin typos; whitelist jump host |
| 100110 | Port scan | Suricata eve.json | T1046 Network Service Discovery | [TODO] | Vulnerability scanners |
| 100120 | Suspicious PowerShell | Sysmon EID 1 | T1059.001 PowerShell | [TODO] | Admin scripts using -enc |
