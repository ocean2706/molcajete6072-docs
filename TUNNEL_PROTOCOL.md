# Guacamole WebSocket / HTTP Tunnel Protocol

Specification of the wire protocol and tunnel framing between `molcajete6072-client` (browser <-> web server) and `molcajete6072-server` (`guacd`).

---

## 1. Wire Instruction Format
Every message is a sequence of UTF-8 instructions:
```
<len>.<opcode>,<len>.<arg1>,<len>.<arg2>,...;
```
- `<len>` is the **Unicode codepoint count** (`chars().count()`), not byte length.
- Elements are separated by `,` and terminated by `;`.
- Example: `6.select,3.rdp;`

---

## 2. Connection Handshake (`client` <-> `guacd`)
1. **Client -> `guacd`:** `select,<protocol>;` (e.g., `6.select,3.rdp;`) or `select,<connection_id>;` to join an existing session.
2. **`guacd` -> Client:** `args,<version>,<param1>,<param2>,...;` — lists the protocol version (e.g. `VERSION_1_5_0`) and expected connection parameter names.
3. **Client -> `guacd`:**
   - `size,<width>,<height>,<dpi>;`
   - `audio,<mimetype1>,...;`
   - `video,<mimetype1>,...;`
   - `image,<mimetype1>,...;`
   - `connect,<val1>,<val2>,...;` — values matching the `args` list in order.
4. **`guacd` -> Client:** `ready,<connection_id>;` — session is active.

---

## 3. Active Session Instructions
- **Keepalive / Sync:** `guacd` sends `sync,<timestamp>;`; client replies `sync,<timestamp>;`.
- **Display:** `size`, `img`, `copy`, `rect`, `cfill`, `dispose`, `cursor`.
- **Input (Client -> `guacd`):** `key,<keysym>,<pressed>;`, `mouse,<x>,<y>,<button_mask>;`, `clipboard`.
- **Streams:** `blob,<stream>,<base64>;`, `ack,<stream>,<msg>,<status>;`, `end,<stream>;`.
- **Teardown:** `disconnect;` or `error,<message>,<status>;`.

---

## 4. Transport Modes
- **WebSocket (`/websocket-tunnel`):** Full-duplex text frames carrying raw Guacamole instructions directly between browser and `guacd`.
- **HTTP Tunnel (Fallback):** `POST /tunnel?connect`, `GET /tunnel?read:<uuid>:<index>`, `POST /tunnel?write:<uuid>` (chunked HTTP streaming when WebSockets are blocked).
