# Molcajete — Architecture

> Java-free Apache Guacamole rebuild in Rust/Python.

## 1. Overview & Goals
This project replaces the Java/Tomcat-based `guacamole-client` and C-based `guacd` with a **Java-free**, self-hosted architecture (Rust/Python web & tunnel server + Rust `guacd`).

### Primary Goals
- **No Java / No Tomcat:** Replace `guacamole-client` (Java/WAR) with a lightweight, self-hosted Rust (`axum`/`tokio`) or Python (`FastAPI`/`uvicorn`) web & tunnel server (optionally fronted by Nginx/OpenResty).
- **Multi-Connection Support:** Support multiple concurrent sessions (e.g., `virt-manager` UI, VM consoles similar to Apache CloudStack, SSH, RDP, VNC).
- **Controlled & Auditable Admin Access (Wallix-like Bastion):**
  - Access to managed infrastructure over VPN.
  - **One-Time Administrative Access Passwords (OTAP / JIT):** Ephemeral, single-use credentials or time-bound access tokens issued per session.
  - **Session Recording:** Full graphical/screen recording and terminal typescripts.
  - **Transcription & Audit Logs:** Searchable command/event transcription (log and replayable format).
- **Full Extension Parity (Secondary Priority):** Support all official Guacamole extensions (JDBC, LDAP, SSO, MFA, Vault, Recording, etc.) after the core is operational.

---

## 2. High-Level System Architecture

```
+-------------------------------------------------------------------+
|                        Admin Browser                              |
|         (guacamole-common-js + Web UI + Session Player)           |
+---------------------------------+---------------------------------+
                                  | HTTPS / WSS
                                  v
+-------------------------------------------------------------------+
|              Nginx / OpenResty (Optional Reverse Proxy)           |
|                  TLS Termination / Header Auth                    |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|            Web & Tunnel Server (Rust / Python)                    |
|  - Serves static frontend (guacamole-common-js + UI)              |
|  - REST API (/api/tokens, /api/session/...)                       |
|  - WebSocket Tunnel (/websocket-tunnel)                           |
|  - Auth, RBAC, One-Time Password (OTAP) & Audit Engine            |
|  - Recording & Transcription Sink                                 |
+---------------------------------+---------------------------------+
                                  | Guacamole Protocol (TCP / Unix Socket)
                                  v
+-------------------------------------------------------------------+
|                  guacd Replacement (Rust)                         |
|  - Protocol parser/serializer & session multiplexer               |
|  - Drivers: VNC, RDP, SSH, Telnet, Kubernetes                     |
|  - Connects to targets over VPN (e.g. virt-manager, VMs, hosts)   |
+-------------------------------------------------------------------+
```

---

## 3. Core Components

### 3.1 Web & Tunnel Server ("The Client")
Replaces `guacamole-client` (Tomcat/Java):
- **Frontend:** Serves `guacamole-common-js` and the web UI (or a modernized/lightweight UI).
- **Authentication & Authorization:**
  - Core: Local config / DB / reverse-proxy header auth.
  - **One-Time Password (OTAP) / Bastion Flow:** Generates or validates single-use, time-limited credentials before opening a tunnel; revokes/expires immediately after session start or timeout.
- **WebSocket Tunnel:** Bridges browser WebSocket frames directly to `guacd` over TCP/Unix sockets, enforcing session limits and multiplexing multiple concurrent connections per user.
- **Audit & Recording Pipeline:**
  - Tees Guacamole protocol streams to disk/object storage for **graphical replay** (`.guac` recording).
  - Extracts keystrokes/terminal output (SSH/Telnet) or OCR/event metadata into **searchable, replayable transcriptions** and structured audit logs.

### 3.2 `guacd` Replacement (Rust)
Replaces `guacamole-server` (`guacd` + `libguac`):
- **Protocol Engine:** Parses and serializes Guacamole instructions (`size`, `img`, `mouse`, `key`, `clipboard`, `sync`, `ack`).
- **Concurrency:** Async/multi-threaded session handling to support many simultaneous connections (e.g., multiple `virt-manager` / VNC / RDP / SSH windows).
- **Protocol Drivers:**
  - **VNC / RDP:** Graphical consoles (`virt-manager`, CloudStack-style VM consoles, Windows/Linux desktops).
  - **SSH / Telnet:** Terminal sessions with native typescript/transcription capture.
  - **Kubernetes:** Pod exec/attach.

---

## 4. Security, VPN & Access Model
- **Normal User Access:** Standard users authenticate to the web portal using existing Guacamole authentication mechanics (`sqlite`, `jdbc`, `ldap`, `sso` [OIDC, SAML, CAS, SSL], `header`, `radius`, `json`, etc.) and are granted access to their assigned connections/consoles.
- **Full Administrative Parity on SQLite:** Unlike original Guacamole's read-only `user-mapping.xml`, Molcajete's SQLite backend supports **all** administrative operations (CRUD for users, groups, connections, connection groups, permissions, active sessions, and history/recordings) identically to MySQL/PostgreSQL.
- **Network Isolation:** Only the Web/Tunnel server is exposed to users/admins; `guacd` reaches managed infrastructure exclusively over the **VPN** / private management network.
- **Administrative Bastion Access (Least Privilege & OTAP):** Admins authenticate to the web portal, request access to a target, and receive a **one-time administrative password/token** (or automatic credential injection from a vault) without exposing static root/admin passwords.
- **Full Audit Trail:** Every session is tied to a user/admin identity, timestamp, source IP, target host, recording file, and transcription log.

---

## 5. Extensions Roadmap (Phase 4)
All official Guacamole extensions are planned after the core tunnel and `guacd` are stable:
- **Storage/Auth:** `jdbc` (MySQL/PostgreSQL/SQL Server), `ldap`, `json`, `header`, `quickconnect`
- **SSO:** `openid`, `saml`, `cas`, `ssl`
- **MFA/Security:** `totp`, `duo`, `radius`, `ban`
- **Vault & Recording:** `vault` (secrets injection), `history-recording-storage` (UI playback)

---

## 6. Third Project: `molcajete6072-idgate` (Identity, Vault & Policy Authority)
- **One-Time Passwords (OTAP):** Issues and revokes ephemeral, single-use credentials for both normal users and administrators.
- **Automated Credential Rotation:** Periodically rotates passwords/keys across **Active Directory**, **FreeIPA**, **LDAP**, and **server swarms**.
- **RBAC, Groups & GPO-like Rules:** Enforces fine-grained resource access limits on target servers based on user/group membership and policy rules.
- **Central CA:** Internal Certificate Authority for issuing short-lived SSH certificates, mTLS service certs, and target host trust.

---

## 7. High Availability (HA) & Deployment
- **`molcajete6072-client` (Web/Tunnel):** Stateless horizontal scaling behind Nginx/HAProxy/OpenResty with sticky WebSocket routing (or Redis-backed session state).
- **`molcajete6072-server` (`guacd`):** Active-active pool of `guacd` nodes; client/load-balancer routes new connections by least-load/healthcheck.
- **`molcajete6072-idgate`:** Active-passive or Raft-backed HA cluster with replicated encrypted vault/CA state and PostgreSQL/CockroachDB backend.
- **Deployment Project/Scripts:** Dedicated deployment repo (`molcajete6072-deployer`) with scenarios: `single-server`, `separate-roles`, `ha`, and `multi-tenant`.
- **Multi-Tenant Datacenter Model:** `companies` -> `datacenters` (`company_id`) -> `connections` (`datacenter_id`); `users` scoped by `company_id` with `company_admin` role for per-company administration.
