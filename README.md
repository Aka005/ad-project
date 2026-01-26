# 🏢 Active Directory Security Lab (GOAD)
This project involved deploying and attacking a realistic Active Directory environment using the Game of Active Directory (GOAD) lab. The goal was to understand how attackers exploit misconfigurations in Windows domains and how those weaknesses lead to privilege escalation and domain compromise. This project strengthened my enterprise security, AD enumeration, and offensive security skills.
<br><br>
## 🛠️ Technologies
- Kali Linux (Attacker VM)
- VirtualBox
- Active Directory (GOAD Lab)
- GOAD-DC01 (Domain Controller)
- GOAD-DC02 (Domain Controller)
- GOAD-DC03 (Domain Controller)
- GOAD-SRV02 (Member Server)
- GOAD-SRV03 (Member Server)
- Verdant (GOAD domain)
- SMB / LDAP / Kerberos
- Nmap
- BloodHound
- Impacket
- PowerShell
<br><br>
## ✨ Features
- Multi-DC Active Directory domain (Verdant)
- Realistic enterprise-style Windows servers
- Multiple attack paths across domain controllers and servers
- SMB, LDAP, and Kerberos enumeration
- Safe, isolated lab for offensive security practice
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
nmap -sC -sV <target_ip>
smbclient -L //<target_ip> -U guest
4. Analyze Active Directory
- Enumerate domain users and groups
- Collect AD data from Verdant
- Visualize privilege escalation paths with BloodHound
5. Exploit Misconfigurations
- Weak credentials
- Misconfigured SMB shares
- Kerberos attacks
- ACL and privilege escalation paths
<br><br>
## What I Learned
- 🏢 Active Directory Architecture:
Gained a deep understanding of how enterprise AD environments are structured, including the roles of multiple Domain Controllers (GOAD-DC01, GOAD-DC02, GOAD-DC03), member servers, and how authentication and authorization are centrally managed within the Verdant domain.
- 🔍 SMB Enumeration & Access Control:
Learned how attackers enumerate SMB shares and permissions using tools like smbclient, and how misconfigured share permissions can expose sensitive data or credentials that lead to further compromise.
- 📡 LDAP Enumeration & Domain Reconnaissance:
Practiced querying LDAP to enumerate domain users, groups, service accounts, and policies, understanding how attackers build a full picture of a domain before exploiting it.
- 🔐 Kerberos Authentication Weaknesses:
Learned how Kerberos-based attacks (AS-REP roasting and Kerberoasting) work by abusing service account configurations, and why strong passwords and proper account settings are critical in AD security.
- 🩸 Privilege Escalation with BloodHound:
Used BloodHound to map real-world attack paths, identifying how seemingly low-privilege users can escalate to Domain Admin through ACL misconfigurations, group membership abuse, and delegated permissions.
- 🖥️ Lateral Movement Techniques:
Gained hands-on experience understanding how attackers move laterally between member servers (GOAD-SRV02, GOAD-SRV03) and domain controllers once credentials are obtained.
- ⚙️ Credential Abuse & Trust Relationships:
Learned how credential reuse, weak passwords, and improper trust relationships between systems allow attackers to pivot across multiple hosts in a domain.
- 🛡️ Defensive Security Perspective:
Developed an understanding of how these attacks could be detected and prevented, including least privilege, proper ACL configuration, monitoring authentication logs, and hardening Kerberos settings.
- 🧪 Safe Enterprise Lab Practices:
Learned how to safely build and operate a complex AD lab using VirtualBox Host-only networking, ensuring realistic testing without exposing real networks. 
<br><br>
## 📈 Overall Growth
This project deepened my understanding of Windows enterprise security, improved my structured approach to AD enumeration, and strengthened my ability to analyze realistic attack paths in complex environments.
<br><br>
## 🚀 How Can It Be Improved?
- Add defensive detection and logging
- Practice remediation and hardening steps
- Simulate Blue Team monitoring
- Automate enumeration workflows
<br><br>
## 🎥 Video
Coming soon — GOAD lab walkthrough and BloodHound analysis.
