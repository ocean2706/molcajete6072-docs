# Molcajete — Dependency Mapping

Mapping of original Apache Guacamole dependencies (`guacamole-server-main` and `guacamole-client-main`) to their Java-free replacements in **Molcajete**.

---

## 1. `guacamole-server-main` (`guacd` & `libguac` — C)

| Dependency | Description | What Will Be Used Instead |
| :--- | :--- | :--- |
| **Java / JNI** | Not used in `guacd` (C), but `guacd` is coupled to Java client expectations | Pure **Rust** (`tokio` async runtime) |
| **libcairo** (`cairo`) | 2D graphics rendering for terminal/drawing | Rust `tiny-skia` / `raqote` or raw RGBA framebuffer |
| **libpng** / **libjpeg-turbo** / **libwebp** | Image encoding for display updates | Rust `image`, `png`, `jpeg-encoder`, `webp` crates |
| **pango** / **pangocairo** | Text layout & font rendering for SSH/Telnet | Rust `cosmic-text` / `fontdue` |
| **OpenSSL** (`libssl`, `libcrypto`) | TLS encryption for `guacd` <-> client & protocols | Rust `rustls` / `tokio-rustls` |
| **libuuid** / **ossp-uuid** | Connection/session UUID generation | Rust `uuid` crate |
| **libvncclient** (`libvncserver`) | VNC protocol client | Rust `vnc-rs` (or `libvncclient` FFI initially) |
| **FreeRDP** (`freerdp2` / `freerdp3`, `winpr`) | RDP protocol client | Rust `ironrdp` (or `freerdp` FFI initially) |
| **libssh2** | SSH2 protocol & SFTP client | Rust `russh` / `russh-sftp` |
| **libtelnet** | Telnet protocol client | Rust `tokio` TCP + Telnet IAC state machine |
| **spice-client-glib-2.0** / **libphodav** | SPICE protocol & WebDAV folder sharing | Rust SPICE/WebDAV or `spice-client` FFI (if needed) |
| **libwebsockets** | WebSocket client (used by Kubernetes driver) | Rust `tokio-tungstenite` |
| **FFmpeg** (`libavcodec`, `libavformat`, `libavutil`, `libswscale`) | `guacenc` video encoding | Rust `ffmpeg-next` or CLI `ffmpeg` for MP4 export |
| **libogg** / **libvorbis** / **libpulse** | Audio encoding & PulseAudio | Rust `lewton`/`vorbis_rs` (or Opus/WebAudio) |
| **pthreads** / **librt** / **libdl** | POSIX threads, timers, dynamic plugin loading | Rust `tokio` tasks + static/trait-based drivers |

---

## 2. `guacamole-client-main` (Web App & Extensions — Java / Tomcat)

| Dependency | Description | What Will Be Used Instead |
| :--- | :--- | :--- |
| **Apache Tomcat / Servlet API** | Java web container & HTTP/WebSocket host | **Rust (`axum` + `tokio`)** or **Python (`FastAPI` + `uvicorn`)**, optionally behind **Nginx / OpenResty** |
| **Maven** (`pom.xml`, `maven-*` plugins) | Java build & packaging toolchain | **Cargo** (Rust) / **uv / pip** (Python) |
| **Google Guice** / **Jersey (HK2)** | Java Dependency Injection & JAX-RS REST framework | Native `axum` routers/state (Rust) or `FastAPI` DI (Python) |
| **Jackson** (`jackson-databind`, `jackson-dataformat-yaml`) | JSON & YAML serialization | Rust `serde` / `serde_json` / `serde_yaml` (or Python `pydantic`) |
| **Google Guava** | Java utility collections/caching | Rust `std` / `dashmap` / `moka` |
| **JDBC Drivers** (MySQL, PostgreSQL, SQL Server) | Database connectivity for `guacamole-auth-jdbc` | **SQLite** (WAL mode, full CRUD parity) first; Rust `sqlx` (Postgres/MySQL) for HA |
| **LDAP** (Java JNDI / Apache Directory) | LDAP/AD authentication & directory lookup | Rust `ldap3` crate (or Python `ldap3`) |
| **SSO** (OIDC / SAML 2.0 / CAS / SSL) | Federated authentication | Rust `openidconnect`, `samael` (SAML), Nginx `ssl_client_certificate` |
| **MFA** (TOTP / Duo / RADIUS) | Second-factor authentication | Rust `totp-rs`, HTTP client (Duo), `radius` crate |
| **Vaults** (Keeper Secrets Manager, etc.) | Secret retrieval & credential injection | Rust/Python HTTP/SDK client + internal OTAP vault |
| **AngularJS / `guacamole-common-js`** | Frontend UI & Guacamole JS protocol client | **Clean ES6+ rewrite** (`molcajete-client.js`) served from Rust/Python/OpenResty |
