# NexIT — Virtual Lab Platform

Browser-based, hands-on enterprise IT training labs. Students log in, launch isolated lab "pods"
on a Proxmox host, and work inside them in the browser via Apache Guacamole — no installs, no VPN.

## Stack
- **Hypervisor:** Proxmox VE 8 (running in VirtualBox during the lab/build phase)
- **Browser access:** Apache Guacamole (clientless RDP/SSH/VNC)
- **Orchestration + API:** Python + FastAPI (`proxmoxer` → Proxmox API, Guacamole REST API)
- **Database:** PostgreSQL
- **Frontend:** branded HTML/CSS/JS portal (→ Next.js post-MVP)
- **Reverse proxy / TLS:** Caddy
- **Packaging:** Docker + docker-compose

## Repo layout
| Folder | Purpose | Build stage |
|---|---|---|
| `infra/` | Proxmox + VirtualBox setup notes & scripts | 0–1, 3 |
| `templates/` | Golden VM template build scripts | 2 |
| `orchestrator/` | Pod provisioning service | 5 |
| `backend/` | Auth, catalog, API | 6 |
| `frontend/` | NexIT portal (`nexit-portal.html`) | 7 |
| `deploy/` | docker-compose, reverse proxy, TLS | 8 |
| `docs/` | Curriculum, architecture, build plan | — |

## Build order
See `docs/NexIT_MVP_Build_Plan.md`. We build **one stage per session**, each ending in a testable result.
Currently at: **Stage 0** (`infra/STAGE0-proxmox-on-virtualbox.md`).

## Brand
Primary `#4561EC` (NexIT indigo) · Accent `#FFC83D` (yellow, ~10% use).
