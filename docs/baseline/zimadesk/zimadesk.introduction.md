---
baseline_schema: "3.1.0"
pack: "zimadesk"
document: "introduction"
status: "draft"
updated: "2026-12-06"
code_ref: "a46cdc0"
---

# ZimaDesk: introduction

## Scope

ZimaDesk is a native desktop client, written in Rust with the Slint UI framework, for the user's self-hosted ZimaOS server at `https://<your-zima-host>/`. Its purpose is to replace the ZimaOS web UI completely: every task the user does today in the web UI must be doable in ZimaDesk without opening the web UI (decided, `ZMD-D3` in `zimadesk.hallucination.md`).

In scope: the main ZimaOS web UI (login, dashboard, settings, power, update, backup, migration), the App Store and app grid module, and the three built-in modules Files, PeerDrop and ZVM (virtual machines).

Out of scope: the web UIs of third-party Docker apps installed on the server (each app serves its own UI on its own port); ZimaDesk opens them in the system browser (decided, `ZMD-D15`).

## Current truth (2026-12-06)

### Repository

- The repository is empty: no commits, no code. Nothing is implemented.
- Research evidence is stored in `docs/research/zimaos-1.5.3/`:
  - `A-zimaos-platform.md`: services, auth, message bus, releases, ZimaClient, remote access, upload and logs.
  - `B-rune-ui.md`: what Rune is, widget coverage, comparison, risks.
  - `C-main-ui.md`: main web UI and App Store module, full endpoint catalogue and feature inventory.
  - `D-modules.md`: Files, PeerDrop and ZVM modules.
  - `openapi-tables/`: endpoint tables extracted from IceWhale's published npm API clients.
  - `live-probe/`: the gateway route table and module list captured from the live server. Local only: it is git-ignored because it holds internal service ports.

### Target server (verified live, unauthenticated read-only GETs, 2026-12-06)

- ZimaOS v1.5.3 behind Cloudflare (`Server: cloudflare`, `Via: ZimaOS-Gateway`). Only HTTPS 443 of the domain is reachable from outside.
- The web UI is a Vue 3 + Vite single-page app; every API goes through one gateway that routes path prefixes to local services.
- `GET /v1/users/status` answers `initialized: true` without a token.
- `GET /v2/app_management/web/appgrid` returns the installed app list without a token.
- `GET /v2/message_bus/socket.io/?EIO=4&transport=polling` answers an Engine.IO v4 handshake (ping interval 20 s, upgrades `websocket`, `webtransport`).
- Gateway route table (`GET /v1/gateway/routes`), grouped by service:

| Service | Path prefixes |
|---|---|
| Users | `/v1/users`, `/v2/users`, `/.well-known/jwks.json` |
| Core system | `/v1/sys`, `/v1/other`, `/v1/zt`, `/v2/zimaos` |
| Apps | `/v1/apps`, `/v1/container`, `/v2/app_management`, `/v2/mod_management` |
| Files | `/v2_1/files`, `/v2/file`, `/v2/folder`, `/v2/share`, `/v2/trash`, `/v3/file`, ... |
| Storage | `/v2/local_storage` |
| Message bus | `/v2/message_bus` (REST, WebSocket, Socket.IO) |
| Others | `/v1/gateway`, `/v2/installer`, `/v2/backup`, `/v2/virt_management`, `/v2/files` |

- Web modules listed by `GET /v1/sys/entry`: `icewhale_files`, `icewhale_peerdrop`, `zimaos_zvm`. The App Store and app grid is a fourth module at `/modules/icewhale_app/`.

### ZimaOS platform facts (verified from source or shipped bundles unless marked)

- Most ZimaOS 1.5.x services are closed source. CasaOS (Apache-2.0) is the open ancestor. IceWhale publishes generated TypeScript clients for the closed services on npm, which give endpoint lists; only the app-management client is at 1.5.3, the rest are 1.4.x or 1.5.1.
- Auth:
  - Login is `POST /v1/users/login {username,password}`. The response holds `data.token.{access_token, refresh_token, expires_at}`.
  - Every request sends `Authorization: <access_token>`, the raw token without `Bearer`.
  - On HTTP 401 the web UI calls `POST /v1/users/refresh {refresh_token}` once, stores the rotated tokens and replays the queued requests.
  - Where a header cannot be set, the token goes in the query string (`?token=`): avatar, thumbnails, preview and download (`/v3/file`), container terminal and host SSH WebSockets, PeerDrop signaling.
  - From CasaOS source (unverified on ZimaOS): ES256 JWT, access token 3 h, refresh token 7 days.
- Realtime: Socket.IO at `/v2/message_bus/socket.io/`. The web UI joins rooms with `room:join` (`ysk`, `dashboard`, `backup`, `task`) and listens to bus events such as `casaos:system:utilization`, `task:update`, `app:install-progress`, `local-storage:raid_status`, `backup:progress`, `migration:progress`. Payloads are `{Name, Properties}` where every property is a string and many hold JSON text. The shipped web UI sends no token on the socket.
- API surface used by the web UI:
  - The main UI bundle contains 252 unique API operations, and 103 of them have call sites.
  - The Files module adds about 83 operations under `/v2_1/files`.
  - The App Store module mixes v2 generated calls with legacy `/v1/container` calls.
- Non-REST protocols ZimaDesk must speak:
  - Socket.IO v4 for all live progress.
  - A container terminal WebSocket (`/v1/container/{id}/terminal`).
  - A host SSH WebSocket (`/v1/sys/wsssh`).
  - Chunked multipart upload (`/v2_1/files/file/uploadV2`, 10 MiB chunks, 5 parallel requests).
  - noVNC/RFB over a raw WebSocket on a libvirt port for VM consoles.
  - WebRTC data channels for PeerDrop.
- Features that use extra ports, which Cloudflare does not expose (endpoint model decided in `ZMD-D6`; LAN reach from this PC was not observed on 2026-12-06):
  - VM console on a libvirt WebSocket port.
  - btop on a dynamic ttyd port.
  - The web terminal on port 7681.
  - Installed Docker app UIs on their own ports.
- Application logs have no streaming endpoint in 1.5.3; the web UI polls `GET /v2/app_management/compose/{id}/logs` every 5 s.
- Official prior art: ZimaClient v2.3.2 (closed source, tray app) wraps the web UI and needs ZimaOS 1.7.0 or later for remote access. It does not replace the web UI.
- Security: release 1.5.4 fixes an authentication bypass and a login open redirect present in 1.5.3.

### Slint UI framework (decided, `ZMD-D1`)

- Slint 1.x: `.slint` DSL compiled to Rust, `fluent` style for Windows 11, built-in desktop widgets, virtualized `ListView`, gettext i18n, official agent skill and an embedded MCP server for UI inspection and input.
- Missing: embedded webview, terminal widget, VNC viewer, charts. Not yet built or run on this machine.

### Rune UI framework (rejected in `ZMD-D1`, verified from source at rev `a990f2b9`)

- `github.com/anomalyco/rune`: native GPU-rendered Rust UI (wgpu, winit), MIT, version 0.0.1, no releases, created 2026-10-22, git-only dependency with a 9-crate `[patch.crates-io]` block. A `cargo check` spike compiled on this machine in 4 min 26 s; no window was opened yet.
- Strong: virtualized lists and tables, tree view, menus, multi-window, native file dialogs, OS drag and drop, clipboard, tray, notifications, accessibility.
- Missing: embedded webview, terminal widget, VNC viewer, HTTP image loading on native.
- The user chose Slint instead; the reasons are in `ZMD-D1`.

## Target (planned)

- One Rust desktop application that covers every web UI feature inventoried in `docs/research/zimaos-1.5.3/C-main-ui.md` and `D-modules.md`, organized by the phases in `zimadesk.roadmap.md`.
- All ZimaOS protocol logic sits in UI-independent crates so it can be tested headless against the live server (structure decided in `ZMD-D13`).
- Verified on the user's ZimaOS v1.5.3 server before any later version is considered (decided, `ZMD-D2`).

## Constraints

- Rust plus the Slint UI framework (decided, `ZMD-D1`).
- Target ZimaOS v1.5.3 only; do not build against a newer release first (decided, `ZMD-D2`).
- Full replacement of the web UI (decided, `ZMD-D3`).
- The only test server is the user's production home server, so live verification follows the rules of `ZMD-D12`.
- Credentials never enter the repository, logs or URLs that are logged.
- Toolchain on the development machine: Windows, rustc 1.100.0, cargo 1.100.0.
