# Playbook: SSH / Web Login Brute Force (also adaptable to phishing)
**Owner:** SOC analyst  **Review:** every 6 months  **Trigger:** rule 100100 or any burst of auth failures.

1. **Detection:** alert fires; note rule ID, agent, source IP, account, time window.
2. **Triage:** Is the source internal/known? Any success after the failures (Wazuh rule for successful login from same IP)? Is the account privileged? Classify true/false positive and severity.
3. **Containment:** block source IP at firewall; lock or force reset of targeted account; if a login succeeded, isolate the host.
4. **Eradication:** remove attacker persistence (new keys in `authorized_keys`, new users, cron jobs); enforce key-based auth, disable password login and root login.
5. **Recovery:** restore from known-good state if needed; re-enable account with new credentials and MFA; monitor 72 hours.
6. **Lessons learned:** timeline, detection gaps, rule tuning, control improvements fed to the risk register (Project 3).
