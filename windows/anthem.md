# Anthem

- *Platform:* TryHackMe
- *Category:* Windows / Web Enumeration / RDP
- *Difficulty:* Easy
- *Topics:* Web Source Inspection, Robots.txt, Umbraco CMS, Username Pattern, RDP, Windows File Permissions

---

## 🎯 Objective
Enumerate the Anthem blog, discover hidden flags in HTML source and robots.txt, find valid credentials for Umbraco/RDP, access the Windows machine, and retrieve the user and root flags.

---

## 🔍 1. Enumeration

### Nmap Scan
bash
nmap -Pn -sV -p 80,3389 <TARGET_IP>


*Open Ports:*
- 80/tcp — HTTP (Anthem blog)
- 3389/tcp — Microsoft Terminal Services (RDP)

### Web Source & robots.txt
- Viewing page source (Ctrl+U) revealed hidden flag: <REDACTED>
- robots.txt disclosed Umbraco CMS paths and password hint:
  text
  UmbracoIsTheBest!
  Disallow: /umbraco/
  Disallow: /umbraco_client/
  

---

## 💥 2. Credentials & Access

### Blog Post Clues
- Post 1 ("We are hiring") source/meta leaked a flag and referenced user *Jane Doe* (JD@anthem.com).
- Post 2 ("A cheers to our IT department") source/meta leaked another flag and author *Solomon Grundy*.
- Following the initials pattern (JD@anthem.com → SG), the admin username is *sg* / *SG@anthem.com*.

### RDP Login
bash
xfreerdp /v:<TARGET_IP> /u:sg /p:'UmbracoIsTheBest!' /cert:ignore


- Read user flag from Desktop user.txt: <REDACTED>

---

## 👑 3. Privilege Escalation / Administrator Flag

- Access to C:\backup\restore.txt was denied under default permissions.
- Modified file permissions (Properties → Security → Edit → Add Users/sg with Read) or used elevated PowerShell to read it.
- Recovered Administrator password: <REDACTED>
- Opened an RDP session as Administrator:
  bash
  xfreerdp /v:<TARGET_IP> /u:Administrator /p:'<ADMIN_PASSWORD>' /cert:ignore
  
- Read root flag from C:\Users\Administrator\Desktop\root.txt: <REDACTED>

---

## 🛡️ 4. Remediation
- Never leave comments/flags or credentials in HTML source, meta tags, or robots.txt.
- Enforce strong, unique passwords and MFA for RDP/Umbraco accounts.
- Restrict RDP access via firewall/VPN and implement least privilege on backup files (C:\backup).
- Disable directory listing / sensitive path disclosure in robots.txt.

---

## 🧠 Key Takeaways
- Always check page source (Ctrl+U), robots.txt, and blog author metadata.
- Username patterns often reuse initials + domain (JD@anthem.com → SG).
- Windows UAC and NTFS file permissions can block even admin accounts until an elevated shell or permission change is applied.
