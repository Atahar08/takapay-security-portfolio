<div align="center">

# 🛡️ TakaPay Security Portfolio

**Break it. Catch it. Govern it.**

Three linked cybersecurity projects built around one *fictional* mobile money startup.

![Attack](https://img.shields.io/badge/Project%201-Attack%20(VAPT)-B42E25?style=for-the-badge)
![Defend](https://img.shields.io/badge/Project%202-Defend%20(SOC)-17669E?style=for-the-badge)
![Govern](https://img.shields.io/badge/Project%203-Govern%20(GRC)-8F6208?style=for-the-badge)

![Nmap](https://img.shields.io/badge/Nmap-4682B4?logo=nmap&logoColor=white)
![Burp](https://img.shields.io/badge/Burp%20Suite-FF6633?logo=burpsuite&logoColor=white)
![Kali](https://img.shields.io/badge/Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-000000)
![NIST](https://img.shields.io/badge/NIST%20CSF%202.0-0B6B4F)

**Author:** Atahar Hossain  |  **Live page:** enable GitHub Pages (Settings, Pages, branch `main`, folder `/docs`)

</div>

---

## The story in one picture

```mermaid
flowchart LR
    A["🔴 Project 1<br/>Pen test<br/><i>find weaknesses</i>"] -->|"attacks to replay"| B["🔵 Project 2<br/>SOC lab<br/><i>detect and respond</i>"]
    A -->|"findings become risks"| C["🟡 Project 3<br/>Compliance pack<br/><i>govern and report</i>"]
    B -->|"detective controls as evidence"| C
    C -->|"roadmap: fix, re-test"| A
    style A fill:#B42E25,color:#fff,stroke:#B42E25
    style B fill:#17669E,color:#fff,stroke:#17669E
    style C fill:#8F6208,color:#fff,stroke:#8F6208
```

## Lab architecture

```mermaid
flowchart TB
    subgraph LAB["Isolated lab network (host-only)"]
        K["Kali Linux<br/>Nmap, Nikto, Burp"]
        S["TakaPay server (Ubuntu)<br/>Juice Shop + SSH"]
        W["Windows endpoint<br/>Sysmon + Wazuh agent"]
        D["Wazuh manager + Suricata<br/>alerts and dashboard"]
    end
    K -- "scan, brute force, web attacks" --> S
    K -- "malicious script test" --> W
    S -- "logs" --> D
    W -- "logs" --> D
    D --> G["Compliance pack<br/>risk register, KPIs"]
```

## Pick a project

| | Project | What it proves | Start here |
|---|---|---|---|
| 🔴 | **Vulnerability Assessment & Pen Test** | Recon, OWASP Top 10 testing, risk rating, report writing | [`01-vapt`](01-vapt) |
| 🔵 | **SOC & Incident Response Lab** | SIEM, IDS, detection rules, MITRE ATT&CK, incident handling | [`02-soc-lab`](02-soc-lab) |
| 🟡 | **Compliance Pack** | Gap assessment, risk register, policies, PDPA readiness, KPIs | [`03-grc-compliance`](03-grc-compliance) |

## Detection coverage

```mermaid
flowchart LR
    T1["T1110.001<br/>Password guessing"] --> R1["Rule 100100<br/>SSH brute force"]
    T2["T1046<br/>Network service discovery"] --> R2["Rule 100110<br/>Port scan (Suricata)"]
    T3["T1059.001<br/>PowerShell"] --> R3["Rule 100120<br/>Suspicious PowerShell"]
```

## 12-week plan

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  Week %W
    section Setup
    Lab, GitHub, reading           :a1, 2027-01-04, 7d
    section Project 1
    Pen test and report            :a2, after a1, 21d
    section Project 2
    SOC lab, incidents, playbook   :a3, after a2, 28d
    section Project 3
    Compliance pack                :a4, after a3, 21d
    section Wrap-up
    Polish, demo, apply            :a5, after a4, 7d
```
*Dates are an example start. Begin applying in week 4, once Project 1 is public.*

## Progress

| Project | Template ready | Lab work and evidence |
|---|:---:|:---:|
| 1. Pen test | ✅ | ⬜ to do |
| 2. SOC lab | ✅ | ⬜ to do |
| 3. Compliance pack | ✅ | ⬜ to do (add real clause citations) |

Only finished, evidenced work is claimed. Replace the ⬜ with ✅ as you complete each part.

## Repository map

```text
takapay-security-portfolio/
├── docs/index.html          interactive portfolio page (GitHub Pages)
├── 01-vapt/                 rules of engagement, lab guide, report template, findings tracker
├── 02-soc-lab/              setup guide, Wazuh rules, ATT&CK mapping, playbook, incident template
└── 03-grc-compliance/       policies, PDPA readiness, board summary, compliance workbook
```

## Safety and legality

- All testing is on machines I built myself, in an isolated lab.
- Fictional names and fake data only. No real customer data, IP addresses or credentials.
