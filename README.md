# Hi, I'm Omar Swoope

**IT student at Kennesaw State University** building toward a career in **IT support, systems administration, and network administration**.

I learn by building: I set up virtual networks and servers, break and fix them, and document everything, from Active Directory and Group Policy to subnet plans, IDS rules, and security policies. Each project below includes a plain-English summary, so you don't need to be technical to follow it.

- 🎓 **B.A.S. in Information Technology**, Kennesaw State University (expected 2028)
- 🎓 **A.S. in Cybersecurity**, Chattahoochee Technical College
- ☁️ **AWS Certified Cloud Practitioner**
- 📚 **Cisco CCNA** in progress (exam expected March 2027)
- 🛠️ **Former IT apprentice, Hacking the Workforce** (2024–2026): networking labs, ticket workflows, log analysis
- 🎯 **Seeking:** Summer 2027 internship in network administration, systems administration, or IT support
- 📍 Atlanta, GA

---

## Featured projects

### 🖥️ [Windows Server Active Directory Lab](https://github.com/oma576/windows-server-ad-lab)
*I built a small company's IT setup from scratch, then logged in as two employees to prove each one could only access what their job allowed.*
- Built a **Windows Server 2022 domain controller** running Active Directory, DNS, DHCP, file sharing, and Group Policy, plus a **domain-joined Windows 11** laptop
- Set up **least-privilege file permissions** and proved them: the IT user could edit files, while the HR user was **blocked**
- Fixed a **Group Policy precedence conflict** and tracked a blank-wallpaper bug to a hidden `.jpg.jpg` file extension
- Documented **25 real troubleshooting cases**, monitored with `dcdiag` and Event Viewer, and took a System State backup

`Windows Server 2022` `Active Directory` `Group Policy` `DNS` `DHCP` `NTFS permissions` `PowerShell` `Windows 11`

### 🎫 [IT Help Desk Ticket System](https://github.com/oma576/it-helpdesk-ticket-system)
*A program that tracks IT support requests from "my printer is broken" to "fixed," the same way a real help desk does.*
- Python command-line tool to **create, prioritize, assign, search, and resolve** support tickets, with saved data in JSON
- **Help desk report** showing resolution rate, unassigned tickets, and open workload per technician
- Input validation, so bad input gets a clear message instead of crashing the program

`Python` `OOP` `JSON` `ticketing` `ITSM workflow`

### 🚨 [Suricata IDS Home Lab](https://github.com/oma576/suricata-ids-homelab)
*I built a virtual network with an attacker, a victim, and a security "alarm system," then attacked it to see if the alarm caught it.*
- Deployed **Suricata** to monitor a 3-VM network (Kali, Metasploitable 2, Ubuntu) in promiscuous mode
- Wrote and tuned custom detection rules, **cutting duplicate alerts from hundreds per scan to one**
- Diagnosed an **IP address conflict** by comparing MAC addresses in Nmap output, and fixed it with static addressing via Netplan

`Suricata` `VirtualBox` `Nmap` `Kali Linux` `Netplan` `Ubuntu Server`

### 🌐 [Network Security & GRC Labs](https://github.com/oma576/Network-security-grc-labs)
*Five labs learning how networks work from the cables up, each paired with a security policy for a small organization.*
- Designed a **VLSM/VLAN-segmented network** in Cisco Packet Tracer and verified isolation between VLANs
- Investigated a **duplicate IP conflict** with ARP evidence and `arping`, then documented the root cause and fix
- Audited open services with `ss` + `nmap` and traced NAT, TCP handshakes, and ARP with `tcpdump`
- Wrote **5 security policies** and a capstone network audit report

`Packet Tracer` `Cisco IOS` `VLSM` `VLANs` `tcpdump` `nmap` `arping`

### 📜 [Linux Log Monitoring & Integrity Checking](https://github.com/oma576/linux-log-monitoring)
*I set up tools that record what happens on a Linux server, detect tampered files, and scan for hidden malware, then fixed the two that failed.*
- Analyzed authentication and system logs to find failed login attempts
- Configured **Tripwire** file integrity monitoring and **rkhunter** rootkit scans on a schedule with cron
- Root-caused both failures: a missing integrity baseline, and a service that was never restarted

`Linux` `rsyslog` `Tripwire` `rkhunter` `cron` `systemctl`

### 🍎 [macOS System Audit](https://github.com/oma576/Lab-02-System-Audit)
*A security review of a Mac: what's inside it, how it controls access, and which running programs carry risk.*
- Documented the hardware inventory and the access control model (DAC with MAC layers)
- Assessed three running processes for risk and recommended mitigations

`macOS` `access control` `least privilege` `risk assessment`

---

## Skills

| Area | Skills & tools |
|---|---|
| **Windows administration** | Windows Server 2022, Active Directory (users, groups, OUs), Group Policy, DNS, DHCP, NTFS & share permissions, Windows 11, PowerShell |
| **Networking** | TCP/IP, subnetting & VLSM, VLANs, routing tables, DHCP, DNS, NAT, ARP, CDP/LLDP |
| **Network tools** | Cisco Packet Tracer, Cisco IOS CLI, `tcpdump`, `nmap`, `ss`, `arping`, `ip`, `ethtool` |
| **Security** | Suricata IDS (rule writing & tuning), least privilege, network segmentation, service hardening, log analysis, file integrity monitoring |
| **Systems** | Linux (Ubuntu Server), Netplan, `systemctl`, cron, VirtualBox, macOS |
| **Monitoring & backup** | Event Viewer, `dcdiag`, rsyslog, Windows Server Backup (`wbadmin`) |
| **Cloud** | AWS fundamentals (AWS Certified Cloud Practitioner) |
| **Documentation & GRC** | Security policies, network audit reports, troubleshooting logs, knowledge base docs |
| **Other** | ServiceNow, Microsoft 365, Python (coursework) |

---

## What I'm working on next

- Adding a **second domain controller** to my Active Directory lab to practice replication
- Sending security logs and Suricata alerts to a **SIEM** (Wazuh or the Elastic Stack) for dashboards and correlation
- Building out **inter-VLAN routing and ACLs** on Cisco devices
- Automating Windows Server builds with **PowerShell**

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Omar_Swoope-0A66C2?logo=linkedin)](https://www.linkedin.com/in/omarswoope) [![Email](https://img.shields.io/badge/Email-swoopeo%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:swoopeo@gmail.com)
