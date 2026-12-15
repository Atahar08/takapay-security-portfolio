# Setup guide (verify against the current Wazuh docs: versions and URLs change)

1. **Wazuh manager** (Ubuntu): follow the official "Quickstart" at documentation.wazuh.com (all-in-one install script).
2. **Agents:** deploy from the dashboard (Agents -> Deploy new agent) for Windows and the TakaPay server.
3. **Sysmon (Windows, admin PowerShell):** install with a community config (e.g. SwiftOnSecurity `sysmonconfig.xml`):
   `sysmon64.exe -accepteula -i sysmonconfig.xml`
   Add to the agent's `ossec.conf`:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```
4. **Suricata (Ubuntu):** `sudo apt install suricata`, run `sudo suricata-update`, set `af-packet` interface in `/etc/suricata/suricata.yaml`, then add to the manager/agent `ossec.conf`:
   ```xml
   <localfile>
     <log_format>json</log_format>
     <location>/var/log/suricata/eve.json</location>
   </localfile>
   ```
5. **Custom rules:** copy `rules/local_rules.xml` content into `/var/ossec/etc/rules/local_rules.xml` on the manager, then test with `/var/ossec/bin/wazuh-logtest` and `sudo systemctl restart wazuh-manager`.
6. **Attacks to replay:**
   ```bash
   nmap -sS -sV <target>                              # port scan
   hydra -l labuser -P rockyou-small.txt ssh://<target>  # SSH brute force (lab account only)
   ```
   plus a Juice Shop SQL injection via Burp, and on Windows a harmless encoded PowerShell command such as `powershell -enc <base64 of "Write-Output test">`.
