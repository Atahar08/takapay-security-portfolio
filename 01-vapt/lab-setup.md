# Lab setup (commands to run; record your own versions and results)

1. VirtualBox: create a **host-only/internal network** (e.g. `10.10.10.0/24`).
2. VMs: Kali (attacker), Ubuntu Server (target + later Wazuh), Windows eval (used in Project 2).
3. Target app on Ubuntu:
   ```bash
   sudo apt update && sudo apt install -y docker.io
   sudo docker run -d --restart unless-stopped -p 3000:3000 bkimminich/juice-shop
   ```
4. Deliberate weaknesses on the Ubuntu server (lab only), e.g. create a user `labuser` with a weak password, leave `PasswordAuthentication yes` and `PermitRootLogin yes` in `/etc/ssh/sshd_config`, install an outdated service of your choice. Document each in the report as "seeded weakness".

## Recon and scanning
```bash
nmap -sV -sC -p- -oA evidence/nmap_full <target-ip>
nikto -h http://<target-ip>:3000 -output evidence/nikto.txt
```
Verify every Nikto finding by hand before listing it.

## Server checks
```bash
ssh -v <user>@<target-ip>             # inspect offered auth methods
sudo sshd -T | egrep 'permitrootlogin|passwordauthentication|maxauthtries'
find / -xdev -perm -0002 -type f 2>/dev/null   # world-writable files
sudo ss -tulpn                         # listening services
```

## Web testing checklist (Burp Suite Community; pick at least 5)
A01 Broken Access Control, A02 Cryptographic Failures, A03 Injection, A05 Security Misconfiguration, A07 Identification and Authentication Failures, XSS. Check the current OWASP Top 10 edition and use its numbering in the report.

For each finding save: request/response, screenshot (redacted), steps to reproduce.
