# Virtual Training Lab — Architecture & Build Plan

This is the engineering design for the platform that *delivers* the curriculum: a multi-tenant, browser-accessible virtual lab where each student gets isolated, resettable lab environments on demand, plus the web application that orchestrates it.

---

## 1. Design goals

| Goal | Why it matters |
|---|---|
| **Browser-only access** for students | No VPN clients, no firewall headaches, works on any laptop/Chromebook |
| **Per-student isolation** | One student's mistakes never affect another's lab |
| **One-click provision & reset** | Students can break things and reset to clean — core to the teaching model |
| **Resource efficiency** | RAM is the cost driver; design must maximize students-per-server |
| **Scheduling/quota** | You can't run every pod at once on finite hardware |
| **Legally clean images** | Especially Cisco — a training business must stay licensed |
| **Brandable, single front door** | One portal (your logo/colors) for catalog, launch, progress |

---

## 2. Reference architecture

```
                          STUDENTS (any browser)
                                  |
                          [ Your Web App / Portal ]   ← branding, catalog, scheduling, progress
                                  |
              ----------------------------------------------
              |                    |                        |
     [ Apache Guacamole ]   [ Orchestration API ]    [ Identity / SSO ]
     clientless RDP/SSH/VNC   (Proxmox + Terraform     (Entra ID or Keycloak)
              |                + Ansible + cloud-init)
              |                    |
      ------------------------------------------------------------
      |                                                          |
[ Hypervisor layer: PROXMOX VE cluster ]            [ Network emulation: EVE-NG / GNS3 ]
  - Windows/Linux/Server VMs                          - Cisco IOS (via CML), MikroTik CHR,
  - per-student "pods" (isolated VLAN/VXLAN)            pfSense, Check Point eval, FortiGate eval
  - ZFS storage, linked clones, snapshots
```

### Layer-by-layer

**Hypervisor — Proxmox VE (recommended).**
Free, open-source, enterprise-grade, KVM-based, with a strong REST API for automation, ZFS for snapshots/linked clones, VLAN/VXLAN networking, and clustering. *Why over the alternatives:* VMware ESXi licensing became expensive and restrictive after the Broadcom acquisition; pure public cloud is poor value for always-needed virtualization because nested-virtualization VMs are billed by the hour and get costly fast. Proxmox on dedicated hardware gives the best cost-per-student by a wide margin.

**Network emulation — EVE-NG (Pro) or GNS3.**
For the Cisco/MikroTik/firewall labs you need real network OS images, not just VMs. EVE-NG runs them as nodes with full topology drawing and is the industry standard for this kind of training. **Cisco CML** supplies *licensed* IOS/IOS-XE images (see licensing below). MikroTik CHR, pfSense, OPNsense, Check Point and FortiGate evals all import cleanly.

**Access layer — Apache Guacamole.**
This is the piece that makes it "browser-only." Guacamole is a clientless remote-desktop gateway: it serves RDP, SSH, and VNC sessions inside a web browser over HTTPS. The student clicks "Launch lab" and lands on their Windows desktop or router console in a browser tab — nothing to install. (Offer an optional WireGuard VPN for advanced students who want native tools.)

**Per-student "pod" model.**
Each lab session = a *pod*: a set of cloned VMs/nodes on a dedicated VLAN/VXLAN segment so pods can't see each other. Pods are built from **golden templates** using **linked clones** (clones share the base disk → huge storage savings) and configured at boot via **cloud-init** (Linux) and **Ansible** (post-boot config). Lifecycle: `provision → run → snapshot → reset-to-clean → teardown`.

**Orchestration.**
The web app calls the **Proxmox API** to clone/start/stop pods, **Terraform** to define pod templates as code, **Ansible** for in-guest configuration, and the **Guacamole API** to create the per-session connection the student clicks into. All scriptable, all automatable.

**Identity / SSO.**
Use **Entra ID** (ties into the curriculum nicely) or self-hosted **Keycloak** for student login, mapped through to Guacamole and the portal.

---

## 3. Hardware sizing (the part that decides your budget)

RAM is the binding constraint. Rough per-pod memory by phase:

| Lab type | Typical pod RAM | Notes |
|---|---|---|
| OS support (1–2 desktops) | 6–10 GB | Windows is the heavy one |
| Networking (Packet Tracer) | ~2 GB | Packet Tracer is light; runs almost anywhere |
| Networking (EVE-NG real images) | 8–16 GB | Several router/switch/firewall nodes |
| AD / Server (DC + members) | 12–20 GB | Windows Server VMs are RAM-hungry |
| Full capstone pod | 24–40 GB | Multiple servers + network + endpoints |

**Key planning lever: concurrency, not headcount.** You size for *simultaneous* pods, and use scheduling so not everyone runs at once.

**Starter spec (≈8–12 concurrent intermediate pods):**
- 1 × dedicated server, **256 GB RAM**, dual modern CPU (e.g., EPYC/Xeon, 32+ cores), 2 × NVMe (ZFS mirror) + bulk SSD, 10 GbE NIC.
- Cost-effective sources: a dedicated box from **Hetzner / OVH** (often the best price/performance for this), a colocated server you own, or refurbished enterprise hardware in a rack.

**Scale spec:** a small **Proxmox cluster** (3 nodes) gives you HA, rolling maintenance, and ~30–40+ concurrent pods. Add nodes as enrollment grows.

**Storage trick:** linked clones + ZFS deduplication mean 30 students cloning the same 60 GB Windows template do *not* consume 1.8 TB — they share the base and only store deltas.

---

## 4. Hosting options

| Option | Pros | Cons | Best for |
|---|---|---|---|
| **Dedicated server (Hetzner/OVH)** ✅ *recommended start* | Best $/RAM, predictable monthly cost, full control | You manage it | Launching lean |
| **Colocation (own hardware)** | Cheapest long-run, full ownership | Upfront capital, rack/space | Scaling profitably |
| **Public cloud (Azure/AWS)** | Elastic, no hardware | Nested-virt VMs are expensive hourly; bill can spike | Bursting, or cloud-native labs only |
| **On-prem in your office** | Cheap, hands-on | Power/cooling/uptime/internet risk | Pure testing |

**Recommendation:** start on a single dedicated server, validate demand, then move to a colocated 3-node Proxmox cluster as you grow. Keep the *cloud* labs (Phase 4/5) on real Azure/AWS free tiers — don't try to emulate those.

---

## 5. Licensing & legality (read this before you build)

A training business must use legitimately licensed images. Honest guidance:

- **Cisco IOS images:** Do **not** download/redistribute IOS from unofficial sources — it's a copyright/contract violation and a real legal risk for a business. Use **Cisco Packet Tracer** (free, official, covers most CCNA topics) and **Cisco Modeling Labs (CML)** with a paid CML license for real IOS-XE in EVE-NG/CML. This keeps you clean.
- **Windows / Windows Server:** Microsoft **evaluation editions** (Server eval = 180 days, re-armable) are fine for training. For a commercial program at scale, look at appropriate Microsoft licensing/education programs.
- **VMware ESXi:** licensing changed post-Broadcom; if you teach it, use current eval terms — or lean on Proxmox/Hyper-V, which are licensing-friendly.
- **MikroTik CHR:** free trial license is generous for labs; covers the curriculum.
- **UniFi controller:** the software is **free**; you only need (virtual or physical) gear to adopt.
- **3CX:** has free/SMB tiers suitable for labs.
- **ServiceNow:** **Personal Developer Instances are free** — perfect.
- **Check Point / FortiGate:** use vendor **evaluation** images and time-boxed labs.
- **M365:** the **Developer tenant** is free and auto-renews — ideal.

I'll bake these compliant sources into the template library so the platform is legal by default.

---

## 6. The application (LMS + Lab Manager)

This is what you'll send branding for. It's the single front door.

**Student-facing features**
- Branded login (SSO) and dashboard
- **Lab catalog** mapped to the 12 curriculum phases
- **Launch lab** → provisions a pod → opens it in-browser (Guacamole)
- Live **session timer / quota** + scheduling/reservations
- **Lab guide pane** (step-by-step instructions beside the live lab)
- **Progress tracking**, knowledge-check quizzes, completion badges
- **Reset to clean** button; **submit work** for grading
- Portfolio export (their diagrams/scripts/runbooks)

**Instructor / admin features**
- Manage students, cohorts, enrollment
- Manage **lab templates** (define pods as Terraform/Ansible)
- Live **resource dashboard** (RAM/CPU/pods running) + concurrency caps
- Inject faults for assessments; review/grade submissions
- Reset/teardown any pod; usage reporting

**Suggested tech stack**
- Frontend: **Next.js / React** (clean, brandable, mobile-friendly)
- Backend: **Node.js or Python (FastAPI)** + **PostgreSQL** + **Redis** (queues/sessions)
- Integrations: **Proxmox API**, **Guacamole API**, **Terraform**, **Ansible**
- Auth: **Entra ID / Keycloak (OIDC)**
- Deploy: containerized (Docker), reverse proxy (Traefik/Nginx), HTTPS via Let's Encrypt

---

## 7. Build roadmap (phased, realistic)

Building the full platform at once is the wrong move. Stage it:

**MVP (weeks 1–4) — prove the core loop**
Branded portal + login + a *small* lab catalog (e.g., the Windows + Linux Phase 1 pods) + Guacamole browser access + manual/scripted Proxmox provisioning. One student can log in, launch a lab, work in-browser, reset.

**V1 (weeks 5–10) — automate & scale to the program**
Full template library across phases, automated provision/reset via Proxmox API, scheduling/quotas, progress tracking + quizzes, basic admin dashboard. Onboard your first cohort.

**V2 (weeks 11+) — assessment & polish**
Fault-injection engine, automated grading/rubrics, portfolio export, billing/enrollment integration, resource analytics, multi-node Proxmox cluster + HA.

**Rough infrastructure budget to start:** one dedicated 256 GB server (monthly rental) + a small VPS for the web app/Guacamole + domain/SSL. Modest and predictable; scales with revenue.

---

## 8. What I need from you to start building the app

1. **Branding** — logo file(s) and primary/secondary brand colors (hex). (You mentioned you'll provide these.)
2. **Hosting decision** — comfortable starting on a rented dedicated server (recommended), or do you already have hardware/colo?
3. **Target market** — primarily **MSP/SMB techs** or **enterprise/corporate IT**? (Tweaks tooling emphasis, e.g., ServiceNow vs an MSP PSA.)
4. **Expected concurrent students** at launch (drives the first server spec).
5. **Business name** for the portal.

Send those and I'll start with the **MVP build**: a branded student portal + lab catalog + browser-access flow you can click through.
