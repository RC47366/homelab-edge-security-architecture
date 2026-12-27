# Self-Hosted Multi-Node Home Lab Architecture

## Overview & Engineering Goals

This repository documents the architecture and configuration patterns of a two-node Linux home lab environment combining a dedicated **Debian compute server** and a **Network-Attached Storage (NAS) appliance**. The project focuses on practical systems engineering concepts:

- **Single-Entrypoint HTTPS Routing:** Multiplexing multiple self-hosted services behind a single public TCP port (`443`) using Server Name Indication (SNI) inspection and reverse proxying.
- **Service Isolation & Reproducibility:** Organizing application workloads into isolated Docker bridge networks with declarative `docker-compose` definitions.
- **Automated TLS Lifecycle Management:** Provisioning and renewing Let's Encrypt X.509 certificates automatically via ACME challenges and scheduled cron workflows.
- **Defense-in-Depth Administration:** Enforcing localhost-only service bindings (`127.0.0.1`), least-privilege container mounts, and kernel-level TCP congestion tuning (`BBR`).

---

## Traffic & Routing Workflow

```mermaid
flowchart LR
    Client["External Client<br/>(HTTPS :443)"] --> Router["Edge Router<br/>Port Forwarding (:443)"]
    Router --> Proxy["Nginx Reverse Proxy & SNI Router<br/>(Compute Node - 192.168.1.10)"]

    Proxy -- "app.example.com" --> DockerNet["Docker Internal Network"]
    Proxy -- "vpn.example.com" --> Gateway["Remote Access Gateway<br/>(127.0.0.1:8443)"]
    Proxy -- "storage.example.com" --> NAS["NAS Storage Appliance<br/>(192.168.1.20:5001)"]

    subgraph Compute_Node ["Linux Compute Server (192.168.1.10)"]
        Proxy
        Gateway
        subgraph DockerNet ["Isolated Docker Bridge"]
            SvcA["service-a<br/>(Web Application)"]
            SvcB["service-b<br/>(Internal Service)"]
        end
    end
```

---

## Core Software Stack

| Layer | Technology | Role in Architecture |
|---|---|---|
| **Host OS** | Debian GNU/Linux & NAS OS | Primary compute host (`192.168.1.10`) for containerized workloads and dedicated storage node (`192.168.1.20`) for file/media services. |
| **Container Tool** | Docker Engine & Docker Compose | Declarative orchestration, resource isolation, and private bridge networking between application services. |
| **Reverse Proxy / Routing** | Nginx (`http` & `stream` modules) | Layer 4 TLS SNI routing (`ssl_preread`) and Layer 7 HTTPS reverse proxying across local containers and LAN hosts. |
| **Access Management** | WireGuard / TLS Tunnel & `acme.sh` | Encrypted remote LAN access and automated X.509 TLS certificate issuance and renewal via Let's Encrypt. |

---

## Repository Structure

```text
.
├── docker-compose.yml      # Declarative container & internal bridge network template
├── nginx/
│   └── nginx.conf          # Layer 4 SNI stream router & Layer 7 HTTPS reverse proxy
└── README.md               # Architecture overview & routing documentation
```
