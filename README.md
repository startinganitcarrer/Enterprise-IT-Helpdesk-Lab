# Enterprise-IT-Helpdesk-Lab
End-to-end IT Help Desk & Ticketing System integrating osTicket (Ubuntu Docker) with Windows Server Active Directory (LDAP), SLAs, and multi-site support workflows.
Enterprise IT Help Desk & Ticketing System Lab





Objective

• Build and document an enterprise help desk system integrating osTicket (on Ubuntu Server via Docker) with Windows Server Active Directory (LDAP).
• Practice multi-site IT operations: centralized login, SLA ticket triage, classroom and office hardware troubleshooting, and clear end-user communication.

Lab Architecture (192.168.198.0/24 VMware NAT Network)

• DC01 — Windows Server (192.168.198.10): Active Directory Domain Services (homelab.local), DNS, and LDAP authentication.
• TICKET01 — Ubuntu Server (192.168.198.130): Docker host running osticket_web (Port 8080) and osticket_db (MariaDB 10.6).
• CLIENT01 — Windows 10 Pro (192.168.198.133): End-user workstation for ticket submission and verification.

Step 1: Active Directory Structure & Staff Accounts (DC01)

1. Configured DC01 as the Domain Controller for homelab.local.
2. Created Organizational Units (Board_Office, School_Staff, and IT_Support) and provisioned user accounts (m.smith and s.dhungana).
[DRAG & DROP SCREENSHOT #1 HERE]

Step 2: Containerized osTicket Deployment (TICKET01)

1. Pointed Ubuntu DNS to 192.168.198.10 and verified homelab.local resolution via nslookup.
2. Deployed osticket_web and osticket_db using docker-compose.yml and verified container health with sudo docker ps.
[DRAG & DROP SCREENSHOT #2 HERE]

Step 3: Active Directory LDAP Integration

1. Enabled the LDAP Authentication and Lookup plugin in the osTicket Admin Panel.
2. Configured LDAP binding to 192.168.198.10 (DC=homelab,DC=local) for both staff and end-user authentication.
[DRAG & DROP SCREENSHOT #3 HERE]

Step 4: Support Departments & SLA Configuration

1. Created priority SLA Plans: Priority 1 — Classroom Outage (2-hour target) and Priority 2 — Standard Request (24-hour target).
2. Configured support Departments (Classroom & Hardware Support, Account & Network Access) linked to those SLA timers.
[DRAG & DROP SCREENSHOT #4 HERE]

Step 5: End-to-End Ticket Triage & Resolution (CLIENT01)

Logged into the Support Center from CLIENT01 as domain user m.smith to submit three realistic tickets, then triaged and resolved them from the Agent Control Panel:
1. Ticket #1 — Classroom Smartboard "No Signal": Checked HDMI/USB-C input source, switched Windows projection mode (Win + P) to Duplicate, and updated graphics drivers.
2. Ticket #2 — Domain Account Lockout: Verified lockout status in ADUC, unlocked the account, and enforced a password reset at next logon.
3. Ticket #3 — Office Network Printer Offline: Verified printer IP reachability, cleared stalled spooler jobs, and restarted the Print Spooler service.
[DRAG & DROP SCREENSHOT #5 HERE]

Technical Root-Cause Notes vs. End-User Reply

Each closed ticket separates detailed technical notes (Internal Notes) from plain-English updates (Post Reply) for non-technical staff.
[DRAG & DROP SCREENSHOT #6 HERE]

Key Takeaways

• Cross-Platform Integration: Bridging Linux Docker containers with Windows Active Directory requires accurate DNS forwarders and LDAP schema configuration.
• User-Focused Support: Separating internal technical logs from clear, jargon-free replies ensures reliable service for non-technical users.

Author

Sandip Dhungana | Computer Systems Technician – Networking (Centennial College) | CompTIA A+ | Zendesk Customer Service Professional
