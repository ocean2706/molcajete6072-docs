# Molcajete — TODO

> **Goal:** Replace Apache Tomcat / Java (`guacamole-client`) with a self-hosted Rust or Python web/tunnel server (or Nginx/OpenResty module), and rewrite `guacd` in Rust (or Python / hybrid) without any Java dependencies.

---

## Phase 1: Source Inspection & Architecture
- [x] Locate/import `guacamole-server` and `guacamole-client` source trees into the workspace
- [x] Index `guacamole-server-main` & `guacamole-client-main` into `guacamole_kb.duckdb` (`index_guacamole.py`)
- [x] Audit `guacamole-common-js` and `guacamole/src/main/frontend/` to determine what the web server must serve
- [x] Document the Guacamole WebSocket/HTTP tunnel protocol (`guacamole-common` <-> `guacd`)
- [x] Choose primary stack for the web/tunnel server:
  - [x] Rust (`axum` / `tokio`) or Python (`FastAPI` / `uvicorn`) or Nginx/OpenResty
- [x] Choose strategy for `guacd`:
  - [x] Pure Rust `guacd` implementation (`molcajete6072-server`)

## Phase 2: Core Web & Tunnel Server (No Java / No Tomcat)
- [x] Draft rewritten JS client (`molcajete-client.js`) and static test UI (`web/index.html`)
- [x] Implement REST API endpoints expected by the Guacamole frontend (`/api/tokens`, `/api/session`, `/api/languages`, `/api/session/data/sqlite/connections`)
- [x] Draft WebSocket tunnel (`/websocket-tunnel`) proxying Guacamole protocol frames to/from `guacd` (`bindings/python/app.py`)
- [x] Implement SQLite-based user/connection configuration (`auth.py` + `setup_cli.py`) for initial end-to-end testing
- [x] Implement full administrative CRUD parity on SQLite (users, groups, connections, connection groups, permissions, active sessions, history) matching MySQL/PostgreSQL

## Phase 3: `guacd` Replacement (Rust / Python)
- [x] Implement core Guacamole protocol parser/serializer (`molcajete-protocol` + `molcajete-daemon` TCP listener)
- [x] Implement connection & session lifecycle management (`SessionRegistry`, `select`->`args`->`connect`->`ready`)
- [x] Implement protocol drivers (handshake & driver registry scaffold; wire-up to backend protocol crates pending):
  - [x] SSH
  - [x] VNC
  - [x] RDP
  - [x] Telnet
  - [x] Kubernetes

## Phase 4: Extensions (All Official Extensions — Secondary Priority)
> All extensions must be implemented, after the core tunnel and `guacd` are working.

### Authentication & Storage
- [ ] `guacamole-auth-jdbc` (MySQL/MariaDB, PostgreSQL, SQL Server)
- [ ] `guacamole-auth-ldap` (LDAP / Active Directory auth & connection config)
- [ ] `guacamole-auth-json` (Encrypted/signed JSON auth)
- [ ] `guacamole-auth-header` (Reverse-proxy HTTP header auth, e.g. `REMOTE_USER`)
- [ ] `guacamole-auth-quickconnect` (Ad-hoc URI connections)

### Single Sign-On (SSO)
- [ ] `guacamole-auth-sso` — OpenID Connect (OIDC)
- [ ] `guacamole-auth-sso` — SAML 2.0
- [ ] `guacamole-auth-sso` — CAS
- [ ] `guacamole-auth-sso` — SSL/TLS Client Certificate

### MFA & Security
- [ ] `guacamole-auth-totp` (TOTP 2FA)
- [ ] `guacamole-auth-duo` (Duo Security MFA)
- [ ] `guacamole-auth-radius` (RADIUS auth)
- [ ] `guacamole-auth-ban` (Brute-force protection / IP banning)

### Vaults & Recording
- [x] `guacamole-vault` (Secret/credential retrieval & injection via `molcajete6072-idgate` `/api/v1/vault/secrets`)
- [x] `guacamole-history-recording-storage` (Session recording `.guac` storage & playback via `recording.py` + `/api/session/data/sqlite/history/recordings`)

## Phase 5: Setup, Packaging & HA Deployment
- [x] `molcajete setup` CLI (SQLite WAL init, admin creation, mandatory TOTP provisioning)
- [x] Wire `auth.py` (SQLite + TOTP) into `molcajete6072-client` `/api/tokens` & `/websocket-tunnel`
- [ ] End-to-end tests (Web UI -> Tunnel -> `guacd` -> SSH/VNC/RDP)
- [x] Deployment scenarios scaffolded in `molcajete6072-deployer/scenarios/` (`single-server`, `separate-roles`, `ha`, `multi-tenant`)
- [x] Implement multi-tenant datacenter schema & scoping (`companies` -> `datacenters` -> `connections`, `company_admin` role) in `auth.py`, `app.py`, and `molcajete6072-idgate`
- [x] Draft NetBox & open-source asset management (Snipe-IT, GLPI) interconnectors in `molcajete6072-client` and `molcajete6072-idgate`
- [x] Draft SIEM exporter (CEF/Syslog & JSON for Wazuh, Graylog, OpenSearch) in `molcajete6072-idgate/integrations/siem_exporter.py`
- [ ] HA / Multi-node cluster (PostgreSQL or rqlite/LiteFS, Keepalived/LB + 2+ OpenResty, stateless `molcajete6072-client`, active-active `molcajete6072-server` pool, Raft/HA `molcajete6072-idgate`)

## RDTP & Enterprise Proxy Roadmap
- [x] Binary `/ws-rdtp` WebSocket + `createImageBitmap()` canvas client
- [x] `/ws-terminal` text stream + structured non-TTY audit logging
- [x] Localhost Unix-socket fast path (`/tmp/rdtp-server.sock`)
- [x] `molcajete6072-idgate` PAM `/auth/login` endpoint
- [ ] Multi-hop proxy chains & gateways for deep segmented networks
- [ ] Hardware H.264 / WebCodecs / WebRTC video stream
- [ ] Web proxy `<iframe>` endpoint
