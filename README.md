# Azure-Security-Labs
Labs that demonstate Azure AD Entra, Sentinel, PowerShell scripts. 


# Hi, I'm Christian Arens 👋
**Aspiring Cloud Security & Tier 1 SOC Analyst | Microsoft Azure & SC-200 Focus | Pensacola, FL**

Pivoting from regulated banking, fraud support, and IT help desk operations into **Azure cloud security, SIEM detection, and SOC operations**. I combine hands-on identity/access and compliance instincts from financial services with practical lab work across **Microsoft Sentinel**, **Entra ID**, **Active Directory**, **Linux**, and **PowerShell**.

- 🔗 LinkedIn: [linkedin.com/in/christianarens01](https://www.linkedin.com/in/christianarens01)
- 🛡️ Focus Areas: Alert Triage, KQL Threat Hunting, Hybrid Identity (AD + Entra ID), Cloud Network Hardening

---

## Credentials & Foundations
- **CompTIA Security+** (CE cycle active through Feb 2027)
- **TryHackMe** — Hands-on SOC & offensive/defensive rooms
- **FINRA SIE, Series 7 & Series 63** — Background in regulated workflows, risk controls, and audit-ready documentation
- **In Progress:** Microsoft **SC-200** (Security Operations Analyst) & Azure lab portfolio
- **In Progress:** Microsoft **AZ-104** Azure Administrator
- **In Progress:** AWS Cloud Practioner

---

## Featured Home Lab Portfolio (`10.10.20.0/24` NAT Network + Azure)
> All labs run in isolated VirtualBox VMs (`lab-dc-01`, `lab-win-01`, `lab-linux-01`, and scoped `lab-kali-01` exercises) paired with Azure telemetry.

1. **Hybrid Identity & Entra ID Detections** *(In Progress)*
   - Windows Server 2022 DC (`lab.local`) with OU/GPO structure synced to Microsoft Entra ID.
   - Focus: Conditional Access concepts, authentication auditing (`4624`, `4625`, `4720`, `4728`), and KQL sign-in triage.
2. **Microsoft Sentinel + Linux Telemetry** *(In Progress)*
   - Ubuntu Server LTS (`sshd`, firewall/hardening checks) forwarding auth and system logs for detection engineering.
   - Focus: Brute-force and privilege-escalation rules mapped to MITRE ATT&CK.
3. **Purple-Team Validation & Triage Notes** *(Planned)*
   - Controlled attack-and-detect walkthroughs documenting raw telemetry, detection logic, false-positive tuning, and ticket-style incident summaries.
4. **PowerShell Automation & Hardening Scripts**
   - Scripts for AD provisioning/reporting (`manage-ad.ps1`), Windows posture checks (`audit-windows-hardening.ps1`), and Security log reviews.
  
<img src="https://github.com/ChrisDoesCyber/Azure-Security-Labs/blob/main/Lab-Picture.jpeg" alt="Lab">

---

## Why Banking + IT Support Translates to the SOC
- **Fraud & Account Takeover Lens:** Experience supporting members through fraud, identity checks, and account recovery maps directly to investigating anomalous sign-ins and credential abuse.
- **Documentation & SLAs:** Track record writing technical guides, managing tickets (Zoho/Salesforce), and operating inside strict compliance boundaries.
- **Data & Reporting:** Practical use of Excel and Power BI for spotting patterns and summarizing operational findings.

---

## Repo Hygiene Note
Screenshots and queries in this account are sanitized—no real tenant IDs, subscription IDs, credentials, or VM disk images are committed.
