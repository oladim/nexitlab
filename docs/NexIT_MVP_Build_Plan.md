# NexIT Virtual Lab — MVP Build Plan

**Goal of the MVP (definition of done):**
> A single student logs into the branded NexIT portal, sees a small lab catalog, clicks **Launch lab**, the system **clones a Windows + Linux pod on your local Proxmox host into an isolated network**, and the student gets a **browser-based console** to work in — plus a **Reset** and **End** button. One real student completes the Phase 1 lab end to end.

Everything beyond that (more phases, EVE-NG network labs, fault injection, billing, multi-node cluster) is **post-MVP** and deliberately excluded so we ship the core loop fast.

---

## The build at a glance

```
Stage 0  Decisions & project setup        (planning)
Stage 1  Proxmox host                      ─┐ infrastructure
Stage 2  Golden VM templates               ─┤  (your local box)
Stage 3  Pod networking & isolation        ─┘
Stage 4  Guacamole access gateway          ─┐ access + brains
Stage 5  Orchestration service             ─┤
Stage 6  Backend app (auth + data + API)   ─┘
Stage 7  Wire up the frontend              ─┐ product
Stage 8  Reverse proxy + TLS + deploy      ─┤
Stage 9  Hardening & ops basics            ─┘
Stage 10 Pilot test  →  MVP complete ✅
```
Stages 1→3 must be done in order. Stage 4 can be built in parallel with 2/3. Stages 5→7 depend on everything before them.

**Realistic effort (technical person, part-time):** ~4–7 weeks. We compress it by doing one stage per working session.

---

## Recommended stack (commit to this once, up front)

| Layer | Choice | Why |
|---|---|---|
| Hypervisor | **Proxmox VE 8** | Free, scriptable REST API, ZFS snapshots/linked clones |
| Browser access | **Apache Guacamole** (Docker) | Clientless RDP/SSH/VNC in the browser — no installs for students |
| Orchestration + API | **Python + FastAPI** | Clean async; `proxmoxer` library talks to Proxmox; simple |
| Database | **PostgreSQL** | Users, catalog, pod state, progress |
| Frontend | **Your existing HTML/CSS/JS prototype** | Already built & branded — wire it to the API now, migrate to Next.js post-MVP |
| Reverse proxy / TLS | **Caddy** (or Nginx) | One front door, automatic HTTPS |
| Everything containerized | **Docker + docker-compose** | Reproducible, easy to move/back up |

Keep all configs and code in **one Git repository** from day one.

---

## Minimal hardware for the MVP

You don't need the full 256 GB box yet — that's for scale. For the MVP you only need to run ~2–3 pods:

- CPU with hardware virtualization (Intel **VT-x** / AMD **AMD-V**) — check it's enabled in BIOS
- **64–128 GB RAM** (a Windows pod is the heavy item, ~8–12 GB each)
- **~1 TB NVMe/SSD** (templates + linked clones)
- Gigabit NIC, a UPS, and a stable internet uplink

A refurbished workstation or 1U server is fine to start. We scale the hardware only after the loop works.

---

## Stage 0 — Decisions & project setup
**Goal:** lock the foundations so later stages don't churn.

- [ ] Confirm the host hardware meets the minimum above; enable VT-x/AMD-V in BIOS
- [ ] Pick the portal hostname (e.g. `labs.nexit.io` or an internal name) and sort DNS
- [ ] Reserve an IP/VLAN plan:
  - Management network (Proxmox + services), e.g. `10.0.0.0/24`
  - **Pod VLAN pool**, e.g. VLAN 200–250 → one isolated `/24` per pod
- [ ] Create the Git repo with folders: `/infra` `/templates` `/orchestrator` `/backend` `/frontend` `/deploy`
- [ ] Decide auth for MVP: **local email+password now**, Entra ID SSO later

**Done when:** you have a written network plan and an empty, structured Git repo.
**I can help with:** the network/IP plan and the repo scaffold.

---

## Stage 1 — Proxmox host
**Goal:** a working hypervisor you can drive by API.

- [ ] Install **Proxmox VE 8** on the local box
- [ ] Create a **ZFS** storage pool for VM disks
- [ ] Networking: keep `vmbr0` for management; add a **VLAN-aware bridge** `vmbr1` for pod networks
- [ ] Create an **API token** (dedicated user `automation@pve` + token) with least privilege
- [ ] Lock down: management UI not exposed to the internet; strong root password; updates applied

**Done when:** you can `curl` the Proxmox API with the token and list nodes; a manually created test VM boots.
**I can help with:** the network/bridge config and an API connectivity test script.

---

## Stage 2 — Golden VM templates (your MVP lab content)
**Goal:** clean, clonable base images for the Phase 1 lab.

- [ ] Build **Windows** template: install Windows Server 2022 **Evaluation** (or Win 11), install **QEMU guest agent**, enable **RDP**, set a first-boot/sysprep step, then **convert to template**
- [ ] Build **Ubuntu Server** template: enable **cloud-init**, SSH, guest agent, then **convert to template**
- [ ] Verify **linked clones** work from both (saves huge disk space)

**Done when:** cloning each template by hand produces a VM that boots and is reachable (RDP for Windows, SSH for Linux).
**I can help with:** the cloud-init config, the Windows unattend/first-boot steps, and licensing-clean image guidance.

---

## Stage 3 — Pod networking & isolation
**Goal:** each student pod is sealed off from others but can reach the internet.

- [ ] Define a **pod = VMs on one dedicated VLAN** from your pool
- [ ] Use **Proxmox SDN** (Simple zone + per-pod VNet) **or** a small **pfSense** gateway VM to provide per-pod NAT + DHCP
- [ ] Enforce isolation: pod-to-pod traffic blocked; pod→internet allowed

**Done when:** two test pods can each reach the internet but **cannot** ping each other.
**I can help with:** the Proxmox SDN setup or the pfSense gateway template + rules.

---

## Stage 4 — Guacamole access gateway
**Goal:** reach any pod VM inside a browser tab, no client install.

- [ ] Deploy **Guacamole** via docker-compose: `guacd` + the web app + its Postgres DB
- [ ] Confirm it can route to the pod VLANs
- [ ] Manually create one connection to a cloned VM and open it in a browser

**Done when:** you log into Guacamole and get a working Windows desktop / Linux shell in the browser.
**I can help with:** the docker-compose file and network routing to the pod VLANs.

---

## Stage 5 — Orchestration service (the brains)
**Goal:** one API call provisions a full pod and returns a browser link.

Build a FastAPI service with these operations:
- [ ] **launch(lab_id, user)** → clone templates (Proxmox API), assign a free VLAN, start VMs, wait for guest-agent IP, create the **Guacamole connections** (Guacamole REST API), return the access URL
- [ ] **status(pod_id)** → provisioning progress (drives the UI ring/checklist)
- [ ] **reset(pod_id)** → roll back to the clean snapshot (or redeploy)
- [ ] **teardown(pod_id)** → stop + delete clones, free the VLAN
- [ ] **quota** → cap concurrent pods so you can't oversubscribe the host

**Done when:** `curl POST /launch` spins up a real pod and returns a working Guacamole URL; `teardown` cleans it up fully.
**I can help with:** writing this service (it's the heart of the platform — we'll spend the most time here).

---

## Stage 6 — Backend app (auth + data + API)
**Goal:** users, the catalog, and a clean API the frontend talks to.

- [ ] **DB schema:** `users`, `labs` (catalog), `lab_templates` (which Proxmox templates + Guac config a lab uses), `pods` (live state), `progress`
- [ ] **Auth:** email + password (hashed with argon2/bcrypt), session or JWT
- [ ] **API:** `POST /login`, `GET /labs`, `POST /labs/:id/launch` (calls orchestrator), `GET /sessions/:id`, `POST /sessions/:id/reset`, `POST /sessions/:id/end`
- [ ] Seed the catalog with the **Phase 1** labs only (MVP scope)

**Done when:** you can register/login and the API returns the catalog and drives a real launch.
**I can help with:** the schema, auth, and API code.

---

## Stage 7 — Wire up the frontend
**Goal:** the beautiful prototype becomes the real product.

- [ ] Replace the demo `signIn()` with a real **login** call
- [ ] Load the **catalog** from `GET /labs` instead of the hard-coded array
- [ ] **Launch lab** → call the API, poll `status` to animate the real provisioning ring/checklist, then embed the **Guacamole session** (iframe or redirect)
- [ ] **Reset** / **End** → real API calls
- [ ] Keep all the existing branding, animations, and lab-session layout

**Done when:** clicking "Launch lab" in the NexIT portal actually boots a pod and drops you into it in-browser.
**I can help with:** swapping the mock handlers for fetch calls — mostly a guided edit of the file you already have.

---

## Stage 8 — Reverse proxy, TLS & deploy
**Goal:** one secure front door.

- [ ] Put **Caddy** (or Nginx) in front: portal + API + Guacamole under one domain over **HTTPS**
- [ ] Run all services as **Docker containers** (or systemd) with restart policies
- [ ] Internal-only access to Proxmox API and the database

**Done when:** students reach `https://labs.nexit.io`, log in, and everything works over TLS.
**I can help with:** the Caddyfile/compose stack.

---

## Stage 9 — Hardening & ops basics (MVP-appropriate)
**Goal:** it won't fall over or get popped on day one.

- [ ] **Auto-teardown idle pods** (e.g. after the session timer) so the host doesn't fill up
- [ ] **Backups:** portal DB + Proxmox config + Guacamole DB
- [ ] **Basic monitoring/alert:** host up? guacd up? disk space?
- [ ] **Security:** firewall the management network, no public Proxmox/DB, patched templates, strong admin creds, rate-limit login

**Done when:** you can reboot the host and everything comes back; a forgotten pod cleans itself up.
**I can help with:** the teardown job, backup script, and a hardening checklist.

---

## Stage 10 — Pilot test → MVP complete ✅
**Goal:** prove the loop with a real human.

- [ ] Have one trainee run the **Phase 1 Windows + Linux lab** start to finish
- [ ] Watch where they get stuck (provisioning time, console quirks, instructions)
- [ ] Fix the top 3 friction points

**Done when:** a student you didn't coach can log in, launch, work, reset, and finish — unaided.

---

## After the MVP (the "little by little" continues)
In rough priority once the loop works:
1. Add **Phase 2 networking labs** via **EVE-NG/GNS3** (Cisco/MikroTik/pfSense) on the same host
2. **Entra ID SSO** + cohorts/admin view
3. **Auto-grading / fault-injection** engine
4. **Progress + portfolio** persistence and certificates
5. Scale to a **multi-node Proxmox cluster** + scheduling/reservations
6. Migrate frontend to **Next.js**, add billing/enrollment

---

### How we'll work through this
We take **one stage per session**. You tell me where you are, I produce the exact configs/code/commands for that stage, you run them and report back, we verify the "Done when" test, then move on. Start point depends on your hardware status (Stage 0/1).
