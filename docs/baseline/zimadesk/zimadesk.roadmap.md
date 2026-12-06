---
baseline_schema: "3.1.0"
pack: "zimadesk"
document: "roadmap"
status: "draft"
updated: "2026-12-06"
code_ref: "uncommitted"
---

# ZimaDesk: roadmap

## Status

| Phase | Subject | Depends on | Status |
|---|---|---|---|
| Phase 0 | Research and plan | - | complete |
| Phase 1 | Rune spike and go/no-go gate | 0 | planned |
| Phase 2 | API core and realtime | 1 | planned |
| Phase 3 | Shell, login, dashboard, power | 2 | planned |
| Phase 4 | Apps: grid, store, lifecycle | 3 | planned |
| Phase 5 | Files | 3 | planned |
| Phase 6 | Settings and storage | 3 | planned |
| Phase 7 | Backup and migration | 5, 6 | planned |
| Phase 8 | Terminals | 4 | planned |
| Phase 9 | Virtual machines (ZVM) | 3, 8 | planned |
| Phase 10 | PeerDrop | 5 | planned |
| Phase 11 | Parity audit and release | 4-10 | planned |

Phases 4, 5 and 6 are independent of each other once Phase 3 is done.

Common verification rule for every feature phase: a feature counts as done only after it was observed working against the user's ZimaOS v1.5.3 server under the live-testing rules of open question `ZMD-Q10` (in `zimadesk.hallucination.md`). A build, unit test or headless render is not proof of live behavior.

## Phase 0: Research and plan

Status: complete (2026-12-06).

- Final evidence: four research reports, endpoint tables and the live probe in `docs/research/zimaos-1.5.3/`; facts summarized in `zimadesk.introduction.md`.
- Live probing was limited to unauthenticated read-only GETs and static web assets; no login was made.

## Phase 1: Rune spike and go/no-go gate

Status: planned. Blocked by `ZMD-Q1` (Rune identity and risk) and `ZMD-Q11` (workspace layout).

Work:
- Create the Cargo workspace, pin Rune at a tested rev with its full `[patch.crates-io]` block, commit `Cargo.lock`.
- Windowed spike app on Windows that exercises the features ZimaDesk depends on most.

Acceptance criteria:
- A Rune window opens and redraws on this Windows machine.
- Vietnamese typed with Telex in a `TextInput` composes and commits correctly.
- Tray icon, a Windows toast notification and a native file dialog work.
- An image downloaded with an HTTP client is shown through Rune's byte loader.
- A virtualized table with 100,000 rows scrolls without visible stutter.
- A tokio runtime on its own thread pushes updates into the UI.
- A text grid with per-cell colors renders fast enough to host a terminal (input for Phase 8).

Verification gate: the user watches the spike run and rules go or no-go on Rune; a no-go reopens the framework choice before Phase 2.

## Phase 2: API core and realtime

Status: planned. Depends on Phase 1.

Work:
- HTTP client: raw `Authorization` header, single-flight refresh on 401 with replay, v1 `{success,message,data}` and v2 envelopes, YAML bodies for compose, `?token=` URL builder that is redacted in logs.
- Session: login, first-run register, status polling, server profiles with one or more endpoints (shape depends on `ZMD-Q3`), tokens stored in the OS keyring.
- Socket.IO v4 client: WebSocket transport, `room:join` re-sent on every reconnect, unlimited reconnect with backoff, lenient decoding of string-map payloads.
- Typed models for every operation the phases below call.

Acceptance criteria:
- Headless contract tests log in, refresh a token, and read device info, utilization, app grid, storages and a file listing from the live server.
- The socket receives `casaos:system:utilization` events continuously for 10 minutes and survives a forced disconnect.

## Phase 3: Shell, login, dashboard, power

Status: planned. Depends on Phase 2.

Work:
- Login, first-run welcome and account creation, sign out, server profile manager.
- Dashboard widgets: clock, CPU and RAM with per-app usage, disks, GPU, network chart, widget visibility saved to `widgets_config`.
- "You should know" cards, update and app-update notices, Plus license activation, news feed.
- Power menu: restart, shut down, scheduled shutdown; blocking screens for reboot, update, migration and port change.
- Wallpaper and avatar where they apply to the desktop app.

Acceptance criteria: every item listed in `C-main-ui.md` sections 4.1 to 4.4 and 4.6 works live.

## Phase 4: Apps: grid, store, lifecycle

Status: planned. Depends on Phase 3.

Work:
- App grid as the union of the app grid, system tiles, link apps and module tiles, with saved order.
- App Store: categories, author filter, recommended list, search, detail, store sources.
- Install from store, custom install form, compose YAML import and editor, settings edit (`PUT /compose/{id}`), export.
- Start, stop, restart, check-and-update, uninstall with data option, rebuild of legacy apps, import of unmanaged containers.
- Logs viewer (polling), launch gate with health check, GPU app switching, opening app web UIs per `ZMD-Q2`.
- Docker disk usage and cleanup.

Acceptance criteria: every item in `C-main-ui.md` section 7 works live; install, update and uninstall are tested on one throwaway app the user picks.

## Phase 5: Files

Status: planned. Depends on Phase 3.

Work:
- Browser with sidebar (favorites, storages, USB, LAN storage, shared, trash), list and grid views, sorting, history navigation, virtualized listing of very large folders.
- Upload by `uploadV2` (files and folders, drag and drop from the OS), download through `/v3/file`, task queue driven by `task:update` (copy, cut, duplicate, decompress, import, migrate), conflict dialog.
- Rename, new folder, trash and restore, favorites, get info, search, Samba shares and members, share links, LAN SMB connect, cloud drives (OAuth in the system browser).
- Previews and editing per `ZMD-Q7`.

Acceptance criteria: every item in `D-modules.md` section 1.4 works live; a 5 GiB upload and download complete with matching checksums.

## Phase 6: Settings and storage

Status: planned. Depends on Phase 3.

Work:
- General: device name, language, time zone, time format, temperature unit, search engine, news feed, power LED, disk standby, WebUI port, UPS, scheduled shutdown, factory reset, legal pages.
- Account: password, avatar; sub-accounts (Samba users) with folder permissions; Samba service and features.
- Developer: SSH, DLNA, HTTPS certificates and CA download, beta channel, file search index.
- Update: OS update flow and walls, app updates.
- Storage: bays, disks, health, RAID and JBOD wizard (create, add, remove, format), single-disk mount and format, storage delete, trash.
- Network: IPv4 and IPv6 per interface, ZeroTier remote ID.
- Apps: move app data, images and user data to another storage.

Acceptance criteria: every item in `C-main-ui.md` section 4.5 works live. RAID, format, factory reset and network changes are verified only by the user in person, per `ZMD-Q10`.

## Phase 7: Backup and migration

Status: planned. Depends on Phases 5 and 6.

Work: backup overview, devices, task wizard (sources ZimaOS, USB, LAN, cloud), schedule and retention, start, stop, delete, subtask edit, live progress; migration dialog and blocking progress.

Acceptance criteria: every item in `C-main-ui.md` sections 4.7 and 4.8 works live with one small test backup task.

## Phase 8: Terminals

Status: planned. Depends on Phase 4. Approach depends on `ZMD-Q4`.

Work: container exec terminal over `/v1/container/{id}/terminal`, host SSH terminal over `/v1/sys/wsssh`, btop access, resize, copy and paste.

Acceptance criteria: an interactive shell in one container and on the host runs `btop`, `vim` and a resize without corruption.

## Phase 9: Virtual machines (ZVM)

Status: planned. Depends on Phases 3 and 8. Console approach depends on `ZMD-Q5`; reachability depends on `ZMD-Q3`.

Work: VM list, power actions, create from catalog image, URL or ISO, OS image downloads with progress, settings edit (title, memory, CPU, CD-ROM, network), delete, console with keyboard helpers and full screen.

Acceptance criteria: every item in `D-modules.md` section 3.4 works live on one throwaway VM.

## Phase 10: PeerDrop

Status: planned. Depends on Phase 5. Priority depends on `ZMD-Q6`.

Work: signaling over `/v2/filedrop/ws`, peer list, WebRTC data-channel transfer compatible with browser peers, send and receive files and text.

Acceptance criteria: files and text move in both directions between ZimaDesk and a browser PeerDrop peer.

## Phase 11: Parity audit and release

Status: planned. Depends on Phases 4 to 10.

Work: walk every feature in the research inventories and mark each as covered or deliberately replaced; packaging for the platforms of `ZMD-Q8`; UI languages per `ZMD-Q9`.

Acceptance criteria: the user completes one week of normal server administration without opening the ZimaOS web UI.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Rune is pre-release, git-only, with patched forks | Breaking changes on every rev bump | Pin rev, mirror repo, UI-independent core crates, Phase 1 gate |
| Rune lacks webview, terminal, VNC | Three visible features need custom work | `ZMD-Q2`, `ZMD-Q4`, `ZMD-Q5` |
| Closed-source APIs, specs older than 1.5.3 | Wrong field names or shapes | Shipped 1.5.3 bundles are the reference; live contract tests |
| Only test server is production | A bad call can lose data or take the server down | Rules of `ZMD-Q10` |
| Extra ports not reachable through Cloudflare | VM console, btop, app UIs unusable remotely | `ZMD-Q3` |
| ZimaOS 1.5.3 auth bypass, server public | Server exposure independent of ZimaDesk | Always send the token; the upgrade decision stays with the user |
| Socket.IO server is a Go fork | Rust client incompatibility | Phase 2 soak test against the live server |

## Next action

The user answers the open questions `ZMD-Q1` to `ZMD-Q11` in `zimadesk.hallucination.md`; Phase 1 starts only after `ZMD-Q1` and `ZMD-Q11` are closed, and its first step is creating the Cargo workspace with the pinned Rune rev.
