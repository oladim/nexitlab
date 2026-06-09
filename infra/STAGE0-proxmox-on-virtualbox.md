# Stage 0 — Foundations: Proxmox inside VirtualBox

**Goal of this stage:** prepare everything so that, by the end, your VirtualBox VM powers on to the **Proxmox installer screen**, the project repo exists, and the network/auth decisions are made. (Actually *installing* Proxmox is Stage 1.)

> **Why VirtualBox now:** it lets us build and prove the full software loop (portal → orchestrator → Guacamole → pod) cheaply. The stack is identical to bare metal, so it migrates later with no rewrite. The trade-off is **performance** — see expectations at the bottom.

---

## 0.1 — Host readiness check

- [ ] Host CPU is **Intel (VT-x)** or **AMD (AMD-V)** — *not Apple Silicon* (VirtualBox can't nest on M-series)
- [ ] Virtualization is **enabled in BIOS/UEFI** (look for "Intel VT-x / Virtualization Technology" or "AMD SVM")
- [ ] Host RAM: **16 GB minimum**, 32 GB comfortable (the Proxmox VM takes a big slice)
- [ ] Free disk: **~150 GB**
- [ ] **VirtualBox 7.x** installed (better nested-virt support than 6.x)

### Windows hosts only — free up the virtualization extensions
VirtualBox can't pass through nested virtualization while Hyper-V owns it. If the "Enable Nested VT-x/AMD-V" box is greyed out, or VirtualBox shows a green turtle icon (slow Hyper-V mode), do all of these, then reboot:

1. **Turn off Windows features** (Control Panel → Programs → Turn Windows features on/off): uncheck **Hyper-V**, **Windows Hypervisor Platform**, **Virtual Machine Platform**, **Windows Subsystem for Linux**.
2. **Disable Core Isolation:** Windows Security → Device Security → Core Isolation → turn **Memory Integrity** off.
3. **Disable the hypervisor at boot** (Admin PowerShell):
   ```
   bcdedit /set hypervisorlaunchtype off
   ```
4. **Reboot.**

*(macOS Intel and Linux hosts: no equivalent step needed — nested virt is available directly.)*

---

## 0.2 — Download what you need

- [ ] **Proxmox VE 8** ISO — from proxmox.com (the "Proxmox VE" installer ISO)
- [ ] Confirm VirtualBox 7.x is installed

---

## 0.3 — Create & configure the Proxmox VirtualBox VM (don't install yet)

**GUI path (VirtualBox → New):**
- **Name:** `nexit-proxmox`
- **Type/Version:** Linux / **Debian (64-bit)** (Proxmox is Debian-based)
- **Memory (RAM):** **8192 MB** minimum (use 12–16 GB if your host has 32 GB)
- **CPUs:** 4 (or as many as you can spare); leave at least 2 for the host
- **Disk:** create a new **VDI**, **120–150 GB**, *dynamically allocated*

Then open the VM's **Settings** and set these critical options:
- **System → Processor → ✅ Enable Nested VT-x/AMD-V** *(this is the make-or-break setting)*
- **System → Processor → ✅ Enable PAE/NX**
- **System → Acceleration → Paravirtualization: Default; ✅ VT-x/AMD-V; ✅ Nested Paging**
- **Network → Adapter 1 → Attached to: Bridged Adapter** (pick your real NIC)
  - **Advanced → Promiscuous Mode → Allow All** *(required, or nested-VM traffic gets dropped)*
- **Storage → attach the Proxmox VE ISO** to the virtual optical drive
- **System → Boot Order →** optical disk first

**CLI equivalent (optional, run in a terminal):**
```bash
VBoxManage modifyvm "nexit-proxmox" --nested-hw-virt on
VBoxManage modifyvm "nexit-proxmox" --paravirtprovider default --nestedpaging on
VBoxManage modifyvm "nexit-proxmox" --nictype1 82540EM --nicpromisc1 allow-all
```

> **If "Bridged" isn't allowed on your network** (some corporate/locked-down WiFi blocks it), use **Host-only Adapter** for host↔Proxmox access **plus** a second **NAT** adapter for internet. Bridged is simpler when it's available.

- [ ] VM created with the settings above, ISO attached, **not yet powered on**

---

## 0.4 — Network & IP plan (simplified for the VirtualBox lab)

With Proxmox bridged onto your home LAN, the plan is much simpler than the bare-metal VLAN design — **pod isolation happens *inside* Proxmox (SDN), not on a physical switch.**

- [ ] **Find your LAN subnet/gateway** on the host: `ipconfig` (Windows) or `ip a` / `ifconfig` (Mac/Linux). Note your subnet (e.g. `192.168.1.0/24`) and router IP (e.g. `192.168.1.1`).
- [ ] **Pick a static management IP** for Proxmox outside your router's DHCP range, e.g. `192.168.1.50`. You'll enter this during install (Stage 1).
- [ ] **Reserve an internal pod range** (used by Proxmox SDN in Stage 3, fully virtual): `10.10.0.0/24`.
- [ ] **Reserve service ports** (the Docker stack we add in Stages 4–6): portal/HTTPS `443`, Guacamole `8080`, API `8000`, Postgres `5432` (internal only). Service placement (a small Ubuntu VM vs the host) is decided in Stage 4 — nothing to do now.

| Item | Value (fill in yours) |
|---|---|
| LAN subnet | `192.168.1.0/24` |
| Router / gateway | `192.168.1.1` |
| Proxmox mgmt IP | `192.168.1.50` |
| Proxmox UI (Stage 1) | `https://192.168.1.50:8006` |
| Internal pod range | `10.10.0.0/24` |

---

## 0.5 — Project repository

- [ ] `git init` this scaffold and commit it. Structure:
  - `infra/` — Proxmox + VirtualBox setup notes and scripts (this file lives here)
  - `templates/` — golden VM template build scripts (Stage 2)
  - `orchestrator/` — the pod provisioning service (Stage 5)
  - `backend/` — auth, catalog, API (Stage 6)
  - `frontend/` — the NexIT portal (already built — `nexit-portal.html` is here)
  - `deploy/` — docker-compose, reverse proxy, TLS (Stage 8)
  - `docs/` — curriculum, architecture, this build plan

---

## 0.6 — Auth decision (MVP)

- [ ] **Local email + password** for the MVP (hashed with argon2). Microsoft **Entra ID SSO** is a post-MVP upgrade. Nothing to build now — just the decision.

---

## ✅ Done when
Your `nexit-proxmox` VirtualBox VM **powers on and reaches the Proxmox VE installer welcome screen**, and the repo is committed. Then we move to **Stage 1: install & configure Proxmox + create the API token.**

---

## Performance expectations (be realistic)
This nested setup is for **building and learning**, not production load:
- Give Proxmox as much RAM as you safely can; a **Windows** pod needs ~4–8 GB, a **Linux** pod ~1–2 GB.
- On 16 GB host RAM, expect to run **one small pod at a time** (Linux comfortable, Windows sluggish). On 32 GB you can run a Windows + Linux pod together.
- It will feel slow vs bare metal — that's expected and fine. When the loop works here, moving to a real host is a clean lift-and-shift.
- **Storage note for Stage 1:** inside VirtualBox, skip ZFS — use Proxmox's default **LVM-thin** (`local-lvm`) on the single virtual disk.
