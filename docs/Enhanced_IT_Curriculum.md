# Enterprise IT Professional Training Program — Enhanced Curriculum

**Format:** Lab-first, project-driven, certification-aligned
**Total length:** ~48 weeks full-time (scales to part-time)
**Outcome track:** Help Desk → Systems / Network Administrator → Cloud / Security
**Pedagogical model:** Every phase = *Learn → Build → Break → Fix → Document*

> **Three things run through every phase, not just their own module:**
> 1. **Security Checkpoint** — a security practice tied to that phase's technology.
> 2. **Documentation Deliverable** — a diagram, runbook, or asset record the student produces (this becomes their job portfolio).
> 3. **Fault Injection** — at least one "broken" scenario the student must diagnose and fix under realistic conditions.

---

## Phase 0 — IT Foundations
**Difficulty:** Beginner · **Duration:** ~3 weeks

**Goal:** Give absolute beginners the mental model and vocabulary the rest of the program assumes.

**Topics & tools**
- PC hardware: components, assembly, POST, BIOS/UEFI, storage types, RAM, peripherals
- Operating system concepts; clean OS install (Windows + a Linux live boot)
- Networking theory: OSI & TCP/IP models, MAC vs IP, ports & protocols
- **IP addressing & subnetting — drilled with repeated practice** (this is the make-or-break skill)
- IPv4 *and* IPv6 fundamentals
- Command-line basics: Windows CMD/PowerShell, Linux shell navigation
- The service-desk mindset: what a ticket is, severity, escalation

**Hands-on project:** Build (or virtually build) a workstation, install an OS, connect it to a small network, and produce an IP addressing plan for a 3-subnet office.

**Security checkpoint:** Strong passwords, password managers, MFA concepts, BIOS/UEFI passwords, full-disk encryption awareness.

**Documentation deliverable:** A subnetting worksheet + a labeled network diagram of the office.

**Certification target:** Begins **CompTIA A+** prep.

---

## Phase 1 — Operating System Support: Windows & Linux
**Difficulty:** Beginner · **Duration:** ~4 weeks

### Windows Client & Server Support
**Install/practice:** Windows 11, Windows 10, Windows Server 2022 (intro)
**Skills:** User account management · Local users & groups · Group Policy basics · Network troubleshooting · Printer troubleshooting · Remote assistance/RDP · BitLocker · Windows Update management · Event Viewer · Task Scheduler · PowerShell basics

### Linux Support
**Install:** Ubuntu Server, Rocky Linux
**Skills:** User & group management · SSH (keys, hardening) · Package management (apt/dnf) · Logs (journalctl, /var/log) · Services (systemd) · Cron jobs · Network configuration · File permissions & ownership · Basic shell scripting intro

**Hands-on project:** Stand up one Windows and one Linux machine; create users on both, configure SSH key auth, set up a shared folder with correct permissions, and schedule an automated task on each.

**Security checkpoint:** Principle of least privilege, disabling root SSH login, BitLocker enablement, removing default accounts.

**Documentation deliverable:** A "new machine build runbook" for both OSes.

**Certification target:** **CompTIA A+** (complete) · begin **Linux+ / LPIC-1**.

---

## Phase 2 — Enterprise Networking
**Difficulty:** Intermediate · **Duration:** ~6 weeks · *(Your strongest area — lead with confidence here)*

### Cisco Lab
**Tools:** Cisco Packet Tracer, Cisco Modeling Labs (CML)
**Practice:** VLANs · Inter-VLAN routing · Static routing · OSPF · DHCP · NAT · ACLs · Port Security · EtherChannel · HSRP · *(add: STP/RSTP, DNS, basic IPv6 routing)*

### MikroTik Lab
**Tools:** MikroTik CHR
**Practice:** NAT · Firewall · VLANs · VPNs (IPsec/WireGuard) · OSPF · QoS · Hotspot · Routing policies · Wireless

### UniFi Lab
**Tools:** UniFi Network Application, UniFi Protect
**Practice:** Site creation · VLANs · Guest WiFi · AP adoption · Switch profiles · Camera integration · User management · Traffic rules

### Firewall Basics (moved here from the old Phase 8)
Intro to perimeter security with **pfSense / OPNsense**: zones, rules, NAT, basic IPsec VPN. (Deep firewall work continues in Phase 6.)

**Reference topology**
```
Internet
   |
Edge Firewall (pfSense)
   |
Core Router (MikroTik)
   |
Core Switch (Cisco)
   |          \
VLAN10        VLAN20
Users         Servers
```

**Hands-on project:** Build the topology above end to end: inter-VLAN routing, DHCP per VLAN, NAT to the internet, a guest WiFi network isolated from internal VLANs, and an OSPF area between two routers.

**Security checkpoint:** Port security, DHCP snooping, management-VLAN segregation, default-deny firewall rules.

**Documentation deliverable:** A full Layer-2/Layer-3 network diagram + VLAN/IP allocation table.

**Certification target:** **CompTIA Network+**, **Cisco CCNA**, **MikroTik MTCNA**.

---

## Phase 3 — Server Administration & Identity
**Difficulty:** Intermediate · **Duration:** ~5 weeks

### Active Directory (with hybrid identity)
**Install:** Windows Server 2022
**Configure:** AD DS · DNS · DHCP · Group Policy · Organizational Units · File shares · Print services
**Projects:** Company users, department OUs, security groups, drive mappings, GPO-based settings
**Modern add — Hybrid:** Connect on-prem AD to **Entra ID** using **Entra Connect** (foundational for Phase 4).

### Virtualization
**Practice:** Hyper-V, VMware ESXi, Proxmox VE
**Skills:** VM deployment · Templates/cloning · Snapshots · Resource allocation · Live migration concepts · Backups

**Hands-on project:** Build a domain with 3 departmental OUs, ~25 users via PowerShell, GPOs for security baselines and drive mappings, a file server with NTFS+share permissions, then sync identities to Entra.

**Security checkpoint:** Tiered admin model, GPO security baselines, LAPS for local admin passwords, audit logging.

**Documentation deliverable:** AD design doc (OU structure, GPO matrix, naming standards).

**Certification target:** **Microsoft AZ-800 / AZ-801** (Windows Server Hybrid Administrator).

---

## Phase 4 — Microsoft 365 & Endpoint Management *(NEW — high job demand)*
**Difficulty:** Intermediate · **Duration:** ~4 weeks

**Tools:** Free **Microsoft 365 Developer tenant** (auto-renewing, full E5 features)
**Practice:**
- **Entra ID** (formerly Azure AD): users, groups, roles, licensing
- **Conditional Access** & MFA
- **Exchange Online** administration (mailboxes, mail flow, anti-spam)
- **Microsoft Teams & SharePoint Online** admin basics
- **Intune**: device enrollment, compliance policies, app deployment, **Windows Autopilot**
- **Microsoft Defender for Office 365** basics

**Hands-on project:** Onboard a fictional company into M365 — provision users, enforce MFA via Conditional Access, deploy a compliance policy and an app through Intune, and configure a shared mailbox + distribution list.

**Security checkpoint:** Conditional Access policies, MFA enforcement, Secure Score review, blocking legacy authentication.

**Documentation deliverable:** M365 onboarding runbook + Conditional Access policy register.

**Certification target:** **MS-900** → **MD-102** (Endpoint Administrator) → **MS-102** (M365 Administrator).

---

## Phase 5 — Cloud Fundamentals
**Difficulty:** Intermediate · **Duration:** ~4 weeks

### Microsoft Azure
**Tools:** Azure Free Account
**Practice:** Virtual Machines · Storage accounts · Virtual Networks & NSGs · **Entra ID** integration · VPN Gateway · Cost Management & budgets · intro to a simple landing-zone layout

### AWS
**Tools:** AWS Free Tier
**Practice:** EC2 · S3 · VPC (subnets, route tables, security groups) · IAM (users, roles, policies) · Billing alarms

**Hands-on project:** Deploy a 2-tier web app environment in Azure (VNet + VM + storage + NSG rules), then replicate the network design in AWS, and set a budget alert in each.

**Security checkpoint:** IAM least privilege, NSG/Security Group hardening, no public S3 buckets, MFA on cloud admin accounts.

**Documentation deliverable:** Cloud network diagram + a cost-control note (what's free-tier vs billable).

**Certification target:** **AZ-900 → AZ-104**; **AWS Cloud Practitioner → Solutions Architect Associate**.

---

## Phase 6 — Cybersecurity Essentials *(repositioned & expanded)*
**Difficulty:** Intermediate–Advanced · **Duration:** ~5 weeks

### Enterprise Firewall Administration
**Tools:** Check Point CloudGuard (eval), pfSense, OPNsense
**Practice:** Security policies · NAT · Site-to-site & remote-access VPN · Identity Awareness · Threat Prevention · IDS/IPS

### Broader Security Discipline
- **Identity & Access Management:** MFA, SSO, conditional access, privileged access
- **Endpoint security / EDR** concepts (Defender for Endpoint, intro to EDR workflow)
- **Vulnerability management:** scanning with Nessus Essentials / OpenVAS, remediation prioritization
- **Patch management** as a process
- **Zero Trust & SASE** concepts
- **Incident Response:** the IR lifecycle (prepare → detect → contain → eradicate → recover → lessons learned)

**Hands-on project:** Harden the Phase 2 network — implement firewall rules with default-deny, stand up a remote-access VPN, run a vulnerability scan against the lab, remediate findings, and write a one-page incident-response runbook.

**Security checkpoint:** This *is* the security phase — emphasis on documenting a defensible posture.

**Documentation deliverable:** Firewall rulebase export + vulnerability remediation report + IR runbook.

**Certification target:** **CompTIA Security+**; **Check Point CCSA** or **Fortinet NSE 1–4**.

---

## Phase 7 — Monitoring & Operations
**Difficulty:** Intermediate · **Duration:** ~3 weeks

### Infrastructure Monitoring
**Tools:** Zabbix, PRTG Network Monitor
**Practice:** SNMP · Alerting & escalation · Dashboards · Availability/uptime monitoring · Capacity trending

### Log Management & Security Monitoring
**Tools:** Graylog, Security Onion
**Practice:** Centralized logging, parsing, alerts, intro to SIEM concepts, basic threat hunting

**Hands-on project:** Monitor the full lab estate — SNMP on switches/routers, agent monitoring on servers, alert when a service goes down, and ship logs to Graylog with one custom alert rule.

**Security checkpoint:** Log retention, tamper-evident logging, alerting on authentication failures.

**Documentation deliverable:** Monitoring coverage map + alert/escalation matrix.

**Certification target:** *(vendor-neutral)* — reinforces Network+/Security+ operational domains.

---

## Phase 8 — IT Service Management & Communications
**Difficulty:** Intermediate · **Duration:** ~3 weeks

### ServiceNow (ITSM)
**Tools:** ServiceNow Personal Developer Instance (free)
**Practice:** Incident · Problem · Change Management · CMDB · Knowledge Base · Service Catalog
**Build:** User-onboarding workflow · Laptop-request workflow · Incident workflow

### VoIP & Communications
**Tools:** 3CX (free trial / SMB tier)
**Practice:** Extensions · IVR · Ring groups · SIP trunks · Softphones · Call queues · call-quality troubleshooting (QoS link back to Phase 2)

### ITIL & Professional Practice
ITIL 4 service-management concepts, ticket etiquette, escalation discipline, SLAs, customer communication.

**Hands-on project:** Model the fictional company in ServiceNow (CMDB populated from the lab estate), build the three workflows, and stand up a 5-extension 3CX system with an IVR and a support queue.

**Security checkpoint:** Role-based access in ServiceNow; SIP/VoIP security (TLS/SRTP, fraud prevention).

**Documentation deliverable:** A populated knowledge base with 3 published articles.

**Certification target:** **ServiceNow CSA**; **ITIL 4 Foundation**.

---

## Phase 9 — Automation & Infrastructure as Code *(NEW)*
**Difficulty:** Advanced · **Duration:** ~5 weeks

**Topics & tools**
- **PowerShell** scripting (functions, modules, AD/M365 automation)
- **Bash** scripting for Linux administration
- **Python** fundamentals for IT (APIs, parsing, simple automation)
- **Ansible** for configuration management
- **Terraform** for infrastructure as code (deploy the Phase 5 cloud env from code)
- **Docker** containers; **intro to Kubernetes** concepts
- Version control with **Git/GitHub**

**Hands-on project:** Re-do earlier manual work *as code* — a PowerShell script that bulk-creates the AD/M365 users, an Ansible playbook that hardens a Linux server, and a Terraform template that deploys the Azure environment.

**Security checkpoint:** Secrets management (no hardcoded credentials), least-privilege service accounts, code review basics.

**Documentation deliverable:** A public GitHub repo of the student's scripts/playbooks/templates (portfolio gold).

**Certification target:** *(optional advanced)* **Red Hat EX294** (Ansible) or **HashiCorp Terraform Associate**.

---

## Phase 10 — Backup, Disaster Recovery & Business Continuity *(NEW)*
**Difficulty:** Intermediate · **Duration:** ~2 weeks

**Topics & tools**
- **Veeam Community Edition**, Windows Server Backup, native cloud backup
- The **3-2-1(-1-0)** rule; immutable / air-gapped backups
- **RTO / RPO** definitions and how they drive design
- Backup testing & restore verification
- DR planning and runbooks

**Hands-on project:** Back up the capstone environment, simulate a "ransomware" event (encrypt/destroy a server), and perform a full documented restore from immutable backup — measuring actual RTO.

**Security checkpoint:** Immutability, offline copies, backup-account isolation (a key ransomware defense).

**Documentation deliverable:** Backup policy + DR runbook with measured RTO/RPO.

**Certification target:** *(vendor)* Veeam VMCE optional.

---

## Phase 11 — Capstone & Job Readiness
**Difficulty:** Advanced · **Duration:** ~4 weeks

### Capstone: Build & Defend the Enterprise
Students build a complete fictional company end to end:
```
Internet
   |
Firewall (Check Point / pfSense)
   |
Core Router (MikroTik)
   |
Core Switch (Cisco)
   |
-----------------------------------
|            |            |        |
Users      Servers       WiFi    VoIP
            |
   AD / DNS / DHCP / Entra Connect
   M365 (Intune-managed endpoints)
   ServiceNow (CMDB)
   Monitoring (Zabbix/Graylog)
   Backups (Veeam)
```

**Fault-injection scenarios (assessed, timed):**
- User cannot log in (AD/Entra) · DNS failure · DHCP scope exhaustion · Switch port down
- VLAN misconfiguration · VoIP call-quality (QoS) issue · WiFi AP adoption failure
- Printer outage · VPN failure · File-server outage · Conditional Access lockout
- A simulated security incident (suspicious login → investigate via logs → contain)

### Job Readiness
- Résumé built around the portfolio artifacts from every phase
- GitHub repo + homelab write-up / blog post
- Mock technical interviews + behavioral interview prep
- Certification exam scheduling and voucher guidance
- LinkedIn profile optimization

**Final deliverable:** A complete portfolio (diagrams, runbooks, scripts, ServiceNow KB, IR report) the student can show employers, plus a graded capstone defense.

**Certification target:** Sit pending exams (Network+, Security+, CCNA, AZ-104, etc.).

---

## Certification Roadmap (summary)

| Track | Entry | Intermediate | Advanced |
|---|---|---|---|
| Core | CompTIA A+ | Network+ | Security+ |
| Networking | MTCNA | CCNA | CCNP (future) |
| Linux | — | Linux+ / LPIC-1 | — |
| Microsoft Server/Identity | — | AZ-800 | AZ-801 |
| Microsoft 365 | MS-900 | MD-102 | MS-102 |
| Cloud (Azure) | AZ-900 | AZ-104 | AZ-305 (future) |
| Cloud (AWS) | CCP | SAA | — |
| Security (vendor) | — | Check Point CCSA / Fortinet NSE | — |
| ITSM | — | ServiceNow CSA / ITIL 4 | — |
| Automation | — | Terraform Associate | Red Hat EX294 |

## Suggested assessment model
- **Knowledge check** quiz at the end of each phase (auto-graded)
- **Graded lab** with a rubric (configuration correctness + documentation quality)
- **Fault-injection challenge** scored on time-to-resolve and method
- **Portfolio review** at Phase 11
