Self-Hosted Multi-Node Home Lab Architecture
Overview & Engineering Goals
This repository documents the architecture and configuration patterns of a two-node Linux home lab environment combining a dedicated Debian compute server and a Network-Attached Storage (NAS) appliance. The project focuses on practical systems engineering concepts:
Single-Entrypoint HTTPS Routing: Multiplexing multiple self-hosted services behind a single public TCP port (443) using Server Name Indication (SNI) inspection and reverse proxying.

Service Isolation & Reproducibility: Organizing application workloads into isolated Docker bridge networks with declarative docker-compose definitions.

Automated TLS Lifecycle Management: Provisioning and renewing Let's Encrypt X.509 certificates automatically via ACME challenges and scheduled cron workflows.

Defense-in-Depth Administration: Enforcing localhost-only service bindings (127.0.0.1), least-privilege container mounts, and kernel-level TCP congestion tuning (BBR).
Traffic & Routing Workflow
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
