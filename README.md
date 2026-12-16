# Enterprise-IT-Helpdesk-Lab
End-to-end IT help desk and ticketing system integrating osTicket (Ubuntu Docker) with Windows Server Active Directory (LDAP), SLAs, and multi-site support workflows.




Objective

• To design, deploy, and document an end-to-end enterprise IT Help Desk & Ticketing System integrating osTicket (hosted via Docker on Ubuntu Server) with Windows Server Active Directory via LDAP.
• This lab mirrors multi-site IT support operations—including centralized identity authentication, SLA-driven ticket triage, classroom and office hardware troubleshooting, and clear communication with non-technical end users.

Skills Demonstrated

• Help desk deployment & containerized administration (Docker / MariaDB)
• Active Directory LDAP authentication & cross-platform DNS integration
• Support department routing & Service Level Agreement (SLA) management
• Multi-site endpoint, classroom technology, and peripheral troubleshooting
• Technical root-cause documentation & customer-focused end-user communication

Tools & Technologies

• VMware Workstation (Internal NAT Virtual Network 192.168.198.0/24)
• Windows Server (DC01) — Active Directory Domain Services (AD DS) & DNS
• Ubuntu Server (TICKET01) — Docker & Docker Compose Host
• osTicket & MariaDB — Open-source ticketing platform & relational database
• Windows 10 Pro (CLIENT01) — End-user workstation for ticket submission & testing

🏗 Lab Architecture & Network Topology

VMware NAT Virtual Network (192.168.198.0/24 | Gateway: 192.168.198.2)
│
├── DC01 — Windows Server (192.168.198.10)
│   └── Active Directory (homelab.local) + DNS + LDAP (TCP 389)
│
├── TICKET01 — Ubuntu Server (192.168.198.130)
│   ├── Docker Container: osticket_web (Port 8080)
│   └── Docker Container: osticket_db (MariaDB 10.6)
│
└── CLIENT01 — Windows 10 Pro (192.168.198.133)
    └── End-User Browser Portal & Technician Admin Console

STEP 1: Active Directory Structure & Staff Provisioning (DC01)


Purpose

Organize Active Directory Users and Computers (ADUC) into structured Organizational Units to reflect multi-site staff and IT support roles.

Actions

1. Promoted DC01 (192.168.198.10) as the Domain Controller for homelab.local.
2. Created dedicated Organizational Units: Board_Office, School_Staff, and IT_Support.
3. Provisioned end-user accounts (m.smith — Mary Smith) and IT technician accounts (s.dhungana).
📸
Active Directory Users and Computers — Organizational Units and Staff Accounts

STEP 2: Containerized osTicket Deployment (TICKET01)


Purpose

Deploy osTicket and MariaDB in isolated Docker containers on Ubuntu Server for reliable, reproducible service management.

Actions

1. Configured Ubuntu DNS (192.168.198.10) and verified name resolution to homelab.local using nslookup.
2. Created docker-compose.yml pairing campbellsoftwaresolutions/osticket:latest (mapped to port 8080) with mariadb:10.6.
3. Launched containers via sudo docker-compose up -d and verified container health with sudo docker ps.
📸
Ubuntu Server — osTicket Web and MariaDB Containers Active

STEP 3: Active Directory LDAP Integration


Purpose

Enable domain staff to authenticate into the help desk portal using their existing Windows Active Directory credentials.

Actions

1. Installed and activated the LDAP Authentication and Lookup plugin inside the osTicket Admin Panel.
2. Configured the LDAP instance pointing to DC01 (192.168.198.10) with Search Base DC=homelab,DC=local and schema Microsoft Active Directory.
3. Enabled both Staff Authentication and Client Authentication and verified successful binding.
📸
osTicket Admin Panel — Active Directory LDAP Plugin Configuration Verified

STEP 4: Support Departments & SLA Configuration


Purpose

Establish structured ticket routing and priority response targets to ensure critical classroom and operational outages are handled promptly.

Actions

1. Created priority-based SLA Plans:
	• Priority 1 — Classroom Outage: 2-hour response target
	• Priority 2 — Standard Request: 24-hour response target
2. Configured specialized Departments under Agents -> Departments (Classroom & Hardware Support, Account & Network Access) and linked them to their respective SLA plans.
📸
Support Departments & SLA Response Timers

STEP 5: Simulated End-to-End Ticket Triage & Resolution (CLIENT01)


Purpose

Validate LDAP client single sign-on from CLIENT01 (192.168.198.133) and demonstrate end-to-end ticket triage, technical documentation, and user-friendly communication.

Simulated Support Scenarios

1. Ticket #1 — Classroom Interactive Display "No Signal" (Hardware/Classroom Tech):
	• Reported Issue: Teacher (m.smith) reported "No Signal" on Room 204 smartboard when connecting laptop via HDMI.
	• Resolution: Verified input source, switched Windows display projection mode (Win + P) to Duplicate, updated display adapter drivers, and confirmed AV output.
2. Ticket #2 — Domain Account Lockout Before Class (Account & Access):
	• Reported Issue: Staff member locked out of Windows workstation and Microsoft 365 before morning attendance.
	• Resolution: Verified lockout status in ADUC (DC01), unlocked account, enforced password reset at next logon, and verified sign-in.
3. Ticket #3 — Main Office Network Printer Offline (Networking & Peripherals):
	• Reported Issue: Office laser printer showing Offline with stalled print jobs in queue.
	• Resolution: Verified printer IP reachability, cleared corrupted spool files, restarted Print Spooler service, and confirmed test page output.
📸
Agent Control Panel — Open Ticket Queue & Triage Dashboard

Technical Documentation vs. End-User Communication

Each resolved ticket separates detailed technical root-cause notes (Internal Notes) for the IT team from clear, jargon-free updates (Post Reply) for non-technical end users.
📸
Closed Ticket Thread — Internal Technical Notes and Plain-English End-User Reply

Troubleshooting Notes

• ICMP Firewall Blocking: Enabled inbound ICMPv4-In rules on Windows Server so Ubuntu could verify network reachability via ping before configuring LDAP.
• Cross-Platform DNS Resolution: Configured Ubuntu /etc/resolv.conf to query 192.168.198.10 first so homelab.local resolved reliably for LDAP queries.
• Portal Separation: Distinguished between the Client Support Center (:8080) for LDAP end-user sign-in and the Staff Control Panel (:8080/scp) for technician triage.

Learning Outcomes

After completing this project, I have strengthened my hands-on skills in:
• Deploying and maintaining containerized web applications (osTicket + MariaDB) on Linux
• Integrating Linux-hosted services with Windows Server Active Directory via LDAP and DNS
• Managing ticket queues, priorities, and SLA escalation workflows
• Documenting technical root causes while communicating clearly and empathetically with non-technical staff

Author

Sandip Dhungana
• Diploma: Computer Systems Technician – Networking (Centennial College)
• Certifications: CompTIA A+, Zendesk Customer Service Professional
• GitHub: @startinganitcarrer



