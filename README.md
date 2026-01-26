# 🏢 Active Directory Security Lab (GOAD)
This project focused on deploying and attacking a realistic enterprise Active Directory environment using the Game of Active Directory (GOAD) lab. I analyzed how attackers exploit Active Directory misconfigurations to move laterally, escalate privileges, and ultimately compromise a domain. The lab strengthened my skills in AD enumeration, Windows enterprise security, and offensive security techniques, while also reinforcing defensive security concepts.
<br><br>
## 🛠️ Technologies
- Kali Linux (Attacker VM)
- VirtualBox
- Active Directory (GOAD Lab)
- GOAD-DC01, GOAD-DC02, GOAD-DC03 (Domain Controllers)
- GOAD-SRV02, GOAD-SRV03 (Member Servers)
- Verdant (GOAD domain)
- SMB / LDAP / Kerberos
- Nmap
- BloodHound
- Impacket
- PowerShell
<br><br>
## ✨ Features
- Multi-DC Active Directory domain (Verdant)
- Realistic enterprise Windows servers and trust relationships
- SMB, LDAP, and Kerberos-based enumeration
- Multiple privilege escalation and lateral movement paths
- Fully isolated lab for safe offensive security testing
<br><br>
## ⌨️ Key Commands
nmap -sC -sV <target_ip>
smbclient -L //<target_ip> -U guest
ldapsearch -x -H ldap://<dc_ip>
bloodhound-python -u user -p pass -d verdant.local -ns <dc_ip>
<br><br>
## ▶️ Running the Project
1. Set Up the Lab
- Import all GOAD VMs into VirtualBox
- Set all machines to Host-only Network
- Start GOAD-DC01 / GOAD-DC02 / GOAD-DC03 first
- Start GOAD-SRV02 and GOAD-SRV03
2. Verify Connectivity (Kali)
ping <dc_ip>
nslookup verdant.local
3. Enumerate the Domain
- Scanned hosts and services with Nmap
- Enumerated SMB shares and permissions
- Queried LDAP for domain objects
4. Analyze Active Directory
- Collected domain data from Verdant
- Mapped relationships and attack paths using BloodHound
5. Exploit Misconfigurations
- Weak credentials
- Misconfigured SMB shares
- Kerberos attacks
- ACL and privilege escalation paths
<br><br>
## What I Learned
- 🏢 Enterprise Active Directory Architecture: How multi-DC environments function, including authentication, authorization, and replication across GOAD-DC01/02/03
- 🔍 SMB Enumeration & Access Control: How insecure share permissions expose sensitive data and enable further compromise
- 📡 LDAP Enumeration: How attackers systematically enumerate users, groups, service accounts, and policies to map a domain
- 🔐 Kerberos Attack Techniques: Hands-on understanding of AS-REP roasting and Kerberoasting, and why service account hygiene matters
- 🩸 Privilege Escalation with BloodHound: Identifying real-world attack paths from low-privilege users to Domain Admin
- 🖥️ Lateral Movement: How attackers pivot between member servers and domain controllers after credential compromise
- ⚙️ Credential Abuse: How weak passwords, credential reuse, and excessive permissions accelerate domain compromise
- 🛡️ Defensive Security Insight: Why least privilege, secure ACLs, Kerberos hardening, and log monitoring are critical
- 🧪 Safe Lab Design: How to build and operate a realistic AD lab using VirtualBox Host-only networking
<br><br>
## 📈 Overall Growth
This project significantly improved my understanding of Windows enterprise security, sharpened my structured approach to Active Directory enumeration, and strengthened my ability to analyze realistic attack paths from both an attacker and defender perspective.
<br><br>
## 🚀 How Can It Be Improved?
- Add detection and logging analysis (Blue Team view)
- Practice remediation and AD hardening techniques
- Integrate SIEM-style monitoring
- Automate enumeration and data collection
<br><br>
## 🎥 Video
Coming soon — GOAD lab walkthrough and BloodHound analysis.
