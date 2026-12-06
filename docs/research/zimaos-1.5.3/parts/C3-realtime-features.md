
#### Non-generated and non-HTTP endpoints seen in the UI (Verified unless noted)

| Method | Path | Used by |
|---|---|---|
| WS (socket.io v4) | `/v2/message_bus/socket.io` | whole UI, see section 3 |
| GET | `https://<host>:<port from POST /v2/zimaos/tty/btop>` | Cpu and Network widgets (opens btop in a new tab; `Home-BQCNuRpV.js @823141`, `rt.txt`) |
| GET | `http://<host>:7681` | SSHAccess "Web-based terminal" button (ttyd; `Home-BQCNuRpV.js @559376`) |
| GET | `/modules/icewhale_files/#/files/<storage>`, `#/trash`, `#/files/Gallery` | storage tiles, trash tile, welcome page (opens the Files module) |
| GET | `/modules/icewhale_app/` | app grid / app store micro-frontend (section 7) |
| GET | RSS URL `https://.../announcements/15.rss` through `/v1/sys/proxy` | Footer news feed (`Home-BQCNuRpV.js @1174756`; the proxy call itself is inferred from the `&url=` suffix and the proxy contract) |

---

## 3. Realtime (socket.io)

### 3.1 Connection (Verified, `index-CpZ-UcSq.js`, definition of `Vr`)
- `io({transports:["websocket","polling"], path:"/v2/message_bus/socket.io", multiplex:true, reconnection:true, reconnectionAttempts:5, reconnectionDelay:1000, reconnectionDelayMax:5000, randomizationFactor:0.5, timeout:20000, autoConnect:true})` on the page origin.
- No auth payload and no token is sent in the main UI connection (the reference source of the app module does send `token`, see 7.4).
- On `connect` the client emits `room:join` three times, payload is the plain string: `"ysk"`, `"dashboard"`, `"backup"`. `disconnect` only logs.
- Message shape: every handler reads `msg.Properties` (map of string to string). Structured values are JSON text inside a property and must be `JSON.parse`d. Message name (`msg.Name`) is also used by one handler (`local-storage:disk:added`).

### 3.2 Events and payload property names (Verified, `work\rt.txt`, bundle context re-read)

| Event | Room (inference) | Handler | `Properties` keys (all strings; JSON where noted) |
|---|---|---|---|
| `casaos:system:utilization` | dashboard | Clock, Cpu, Disks, Gpu, Network widgets (`Home-BQCNuRpV.js @743821, 823074, 830891, 834512, 840367`) | `sys_cpu` JSON `{percent, power, temperature, model}`; `sys_mem` JSON `{total, usedPercent}`; `sys_disk` JSON `{size, used, health}` (health may be the string `"true"`); `sys_usb` JSON array of disks `{model,size,avail,...}`; `sys_net` JSON array of `{name, state, bytesSent, bytesRecv, time}` per NIC; `sys_gpu` JSON array `{name, memory_total, memory_used, power_draw, power_limit, temperature}`; `sys_time` JSON `{unixtime, offset}` (Clock uses it, else browser time). Initial values come from `GET /v1/sys/utilization` (`data.data` stored as `hardwareInfo`, same field names). |
| `ysk:card:upsert` | ysk | YouShouldKnowContainer | `card:body` JSON card: `{id, content:{bodyList, footerActions, titleIcon, titleText, bodyProgress}, ...}`. Existing card (same `id`) gets those content fields replaced, otherwise the card is prepended. |
| `ysk:card:delete` | ysk | YouShouldKnowContainer | handler `r` (property key not re-read; Inference: `card:id`). |
| `local-storage:raid_status` | dashboard | StorageSystemDisk (`@495622`) | `path` (RAID device path), `raid_status`, `percentage` (number string), `finish_time` (number string). Enum values for `raid_status`: `work\enums.txt` (`ok, degraded, rebuilding, resyncing, reshape, recovering, fail, urge, inactive, creating`). |
| `local-storage:storage_status` | dashboard | FormatDisk (`@2746`) | `data` JSON text containing `action`; `"ADDED"` moves the format wizard to its done step. |
| `local-storage:disk:added` | dashboard | TaskCreator (backup wizard), and the index store | `mount_point`, `tran` (`"usb"` is what is acted on). Mount path is rewritten `/DATA/.media` or `/var/lib/casaos_data/.media` -> `/media`. |
| `casaos:file:recover` | backup | TaskCreator | `mount_point` JSON text (a mount record) for a newly connected LAN storage. |
| `backup:status_change` | backup | BackupDialog -> store `updateBackupTaskStatus` | `data` JSON `{task_id, ...task fields}` (full shape: `work\ops_list.txt` BackupTask). |
| `backup:progress` | backup | BackupDialog -> store `updateBackupProgress` | `data` JSON `{id, status, progress, last_backup_time, total_files, total_size, subtasks:[{id, status, progress, speed, xferred_size, xferred_files, updated_at}]}` (`index-CpZ-UcSq.js`). |
| `disk:space:change` | backup | BackupDialog | no property read; triggers `GET /v2/backup/storages/almost_full`. |
| `migration:progress` | (global) | App (`index-CpZ-UcSq.js @3283592`) | `migration:label`, `migration:copied`, `migration:progress` (number string). Label starting with `rollback` is accepted only when progress is not above current. |
| `migration:end`, `migration:error` | (global) | App | none read; navigates to Home and opens the migration result dialog when store state is `success` or `error`. |
| `casaos-ui:app:mircoapp_communicate` | (global) | App, YouShouldKnowCard | `action` (`open`), `name` (module name, e.g. `icewhale_settings`, `icewhale_backup`), `routerPath` (`/migration`, `/storage`, `/network`). Also emitted by the UI itself (via `POST` publish) when opening modules (`ye.emit(...)` in Welcome). |
| `casaos-ui:topbar:dashboardsetting_language` | (global) | app module only | `casaos_lang` (Verified in the app module, section 7.4). |

Additional YSK action handling (`Home-BQCNuRpV.js @931409`): a card footer action carries a `messageBus` object `{name, properties}`; `name` containing `casaos-ui:open_files` opens `<origin>/<url>`; names containing `mircoapp_communicate` open the settings module at a route.

### 3.3 Event names declared but not subscribed by this UI (Inference)
`GET /v2/message_bus/event_type`, `GET /v2/message_bus/ysk` and `POST /v2/message_bus/event/{source_id}/{name}` exist in the spec; the UI calls only `GET /v2/message_bus/ysk` (initial cards) and `DELETE /v2/message_bus/ysk/{id}` (dismiss). `POST .../event/casaos-ui/<name>` is used by the app module to publish UI events (7.4).

---

## 4. Feature inventory

Format per area: what the user sees (English strings from `work\en_US.json` / `work\components.txt`), then the calls. "Component" names are Vue components of `Home-BQCNuRpV.js` unless stated.

### 4.1 Login / welcome / first run
- **Login** (`Login-D41JLX8l.js`): username + password, device name shown from `GET /v2/zimaos/device/info`; on success stores `access_token`, `refresh_token`, `expires_at` and routes Home. Calls: `POST /v1/users/login`.
- **Welcome** (`Welcome-Bc_Zz3nj.js`): Section1 (title "Welcome to <device>", `GET /v2/zimaos/device/info`), Section2 (create admin: username, password, `key` field; `POST /v1/users/register`, then `POST /v1/users/current/custom/system` with language/timezone defaults; `GET /v2/zimaos/zt/info` shows remote access ID text), Section3 cards 1-4 (Combine hard drives, Manage assets and data, Access anytime/where, Merge own Apps), final step routes Home or opens `/modules/icewhale_files/#/files/ZimaOS-HD/Gallery`. Welcome pushes route `Login` when the server reports `initialized` (`Welcome-Bc_Zz3nj.js @16143` region, `k.initialized&&o.push({name:"Login"})`). The guard that sends an uninitialized box to Welcome was not read (Inference).
- **Guide checks**: `GET /v2/users/check-init?scene=isOpenedClientGuide` (Wallpaper module) decides whether the "Install Zima Client" guide shows (`GuideToUseDesktopApp`).
- **Sign out**: confirmation string "Are you sure you want to sign out of this account?" exists; no server call found, so the client presumably just clears the three localStorage keys (Inference).

### 4.2 Dashboard (Home)
- **Wallpaper**: `GET /v1/users/current/custom/wallpaper`; ChangeWallpaper dialog with built-ins ("Bright silk", "Dark ink") and Upload (`POST /v1/users/current/custom/wallpaper` for a choice, `POST /v1/users/current/image/wallpaper` multipart for a file).
- **Widgets** (`WidgetsContainer`, initial `GET /v1/sys/utilization`; visibility per widget `settings.<name>.show`, saved with `POST /v1/users/current/custom/widgets_config`, loaded with `GET .../widgets_config`):
  - Clock (time format `HH:MM` or 12/24h, timezone from user custom config; `sys_time` from the socket, with a "timezone differs" marker).
  - CPU / RAM (Cpu): CPU percent, RAM usedPercent and total, temperature (C/F toggle stored in `temperatureFormat`), power draw in W for Intel; per-app top-8 usage list from `GET /v1/container/usage` every 1 s while the card is expanded (CPU from `cpu_stats` deltas, memory = `usage - inactive_file|cache|total_inactive_file`); "open btop" button -> `POST /v2/zimaos/tty/btop`, then opens `https://<host>:<port>`.
  - Disks / Storage widget: system disk size, used, health ("Healthy"/"Damage"), USB disks list; click opens Files module or the Storage settings tab.
  - GPU (one card per GPU in `hardwareInfo.gpu`): memory, power vs limit, temperature, name. GPU presence also from `GET /v2/zimaos/gpu/status` (Home).
  - Network: per-NIC Up/Down chart (bytes delta over `time`), NIC picker (`networkId` in localStorage), btop link.
- **Header strip**: "You should know" swiper (YSK cards: progress, list, icon+text, footer actions; `GET /v2/message_bus/ysk`, dismiss `DELETE /v2/message_bus/ysk/{id}`; live updates via socket).
- **Search bar** (`SearchBar`): web search using `custom.searchEngine` (default `https://duckduckgo.com/?q=`), hidden when the value is `off`; opens in a new tab. This is separate from the Settings "Search" (file indexing) toggle.
- **App area**: App Store panel (`AppStorePanel`) hosts the wujie micro-frontend `/modules/icewhale_app/`; the Files, PeerDrop and ZVM tiles are module entries from `probe\entry.json`.
- **Footer** (`Footer`): news feed (RSS via `/v1/sys/proxy`), contact support (`mailto:support@icewhale.org`), community (`https://icewhale.community`), FollowUs dialog.
- **Plus/creator dialogs**: `ZimaOSPlusWelcomeDialog`, `CreatorPackDialog`; `POST /v1/sys/license {license}` activates "ZimaOS Plus" (error "Failed to activate ZimaOS Plus").

### 4.3 Notices
- `GET /v2/installer/web/notice` (ZexNConfigProvider) returns the update/notice banner info; `GET /v2/installer/release/latest` and `GET /v2/app_management/apps/upgradable` feed "ZimaOS {releaseVersion} is available" and "Apps update" badges. `UpdateHeader` ("The update is ready.") and `UpdateFooter` ("Update") appear in settings. Beta users: `GET/PUT /v2/installer/beta-subscription`. YSK cards are the third notice channel (4.2). Unused generated: `GET /v2/installer/background`.
- Toasts: PrimeVue toast with `severity` and `life:3000` throughout (not a protocol concern).
- Disk-full and backup-disk warnings: `GET /v2/backup/storages/almost_full` (DiskFull component) plus the `disk:space:change` event.

### 4.4 Search
- Web search bar (4.2) and the file-search service toggle. File search: `GET /v2_1/files/file/search` returns status (`enabled|disabled`), `PUT /v2_1/files/file/search?status=enable|disable` (Settings > Search; text "What is Zima AI search"). No server-side search results call from the UI itself (the generated `GET /v1/other/search` exists but is not called).

### 4.5 Settings dialog (`SettingsDialog`, 107 KB; tabs persisted by `e.module.key`)
Tabs in the string table: General, Account, Storage, Network, Update, Apps (migration/docker), Developer mode.
- **General** (`General`):
  - Device info card (`DeviceInfo`) from `GET /v2/zimaos/device/info`; rename `PUT /v2/zimaos/device/info {device_name}` (rule: no special characters).
  - Language, TimeZone, Time format (12/24h), Temperature (C/F), Search Engine, News feed switch, Power LED (body keys `lang, timezone, search_engine, rss_switch, power_led` are Verified); "USB auto-mount" exists as a string but its endpoint was not found. These settings are saved through `system` custom blob `POST /v1/users/current/custom/system`.
  - Disk Standby: `GET /v2/local_storage/disk/sleep` / `PUT /v2/local_storage/disk/sleep {level}`.
  - WebUI Port: `PUT /v1/gateway/port {port}` (validated >80, <65535), after success the page is reopened on the new port (`window.open(...,"_self")`). Read with `GET /v1/gateway/port`.
  - Power loss protection (UPS): `GET /v2/zimaos/ups/config|status|devices`, `PUT /v2/zimaos/ups/config` (UPS dialog: type, device list, "Custom time", auto shutdown at 15%); disable sends `{status:"disabled"}`; enums `UPSConfigStatus`, `shutdown_mode` `battery_low|time_delay`.
  - Scheduled shutdown: `GET/PUT /v2/zimaos/scheduledoff {hour, minute, weekdays[SUN..SAT]}`; reset body `{hour:0,minute:0,weekdays:[]}`.
  - Privacy policy, EULA, Open source statement, About ZimaOS (static text).
  - Factory reset (`FactoryReset`): password prompt, `POST /v2/zimaos/system/restore {password}`; error text "Factory reset failed".
  - Change wallpaper shortcut; "Developer mode" link.
- **Account** (`Account`, `ChangePassword`, `ChangeAvatar`): shows "Local administrator account" and "Local user account"; Change Password `PUT /v1/users/current/password` (min length message "password must be at least {n} characters"); Change Avatar `PUT /v1/users/avatar` (multipart `file`); avatar shown from `/v1/users/avatar?token=`.
- **Sub-accounts / "Members"** (`Account`, `SubAccountDialog`, `SubAccountDeleteDialog`): list `GET /v2/users/samba/user`; create `POST /v2/users/samba/user {username, password, folder_permissions}`; edit `PUT` same body; delete `DELETE /v2/users/samba/user?username=`. The folder picker uses `GET /v2/local_storage/storages` and `GET /v2_1/files/share`. These are Samba users (not login accounts); confirmed by the endpoint family `SambaMethodsApi`.
- **Samba** (in Storage/Network area): `GET/PUT /v2_1/files/share/samba` (`enable|disable`), features `samba1` ("Supports Samba1", low security) and `multichannel` ("Supports multi-channel") via `GET/PUT /v2_1/files/share/samba/features?feature=`.
- **Developer** (`DeveloperMode`, `SSHAccess`, `DLNA`, `HttpsConfig`, `JoinBeta`):
  - SSH access: `GET/PUT /v2/zimaos/ssh?status=enable|disable`; "Web-based terminal" opens `http://<host>:7681` (ttyd).
  - DLNA: `GET/PUT /v2/zimaos/dlna`, config `GET/PUT /v2/zimaos/dlna/config` (name, port, folders; body class `DLNACustomConfig`).
  - HTTPS: `GET /v1/gateway/ssl` (type `local|custom`), `PUT /v1/gateway/ssl?status=`, `POST /v1/gateway/ssl` (custom cert body), download CA `GET /v1/gateway/ssl/ca?type=cert|key`.
  - Join the Beta experience: `GET/PUT /v2/installer/beta-subscription`.
- **Update tab** (`Update`, `UpdateHeader`, `UpdateFooter`): shows latest release (`GET /v2/installer/release/latest`), start with `POST /v2/installer/install`, app updates list (`GET /v2/app_management/apps/upgradable`) and per-app update `PATCH /v2/app_management/compose/{id}`.
- **Storage tab** (`Storage`, `StorageSystemDisk`, `StorageDisk`, `StorageRaid`, `NewDiskGuide`, `DiskBlock`, `SimulateDisk`, `RaidList`, `StoragesList`): bays 1-6 map, system / data / trash / available space, per-disk health and temperature, SSD remaining life, "Insert new disk" guide; delete storage `DELETE /v2/local_storage/storage?path=` (after `POST /v2_1/files/file/storage/predelete`); delete RAID `DELETE /v2/local_storage/raid?path=`; empty trash `POST /v2_1/files/trash/empty`; reads `GET /v2/local_storage/storage?system=`, `.../storages`, `.../raid?all=`, `.../disk?free=`, `GET /v2_1/files/trash/stats?filter=operable`.
  - **New storage wizard** (`index-D3Ryta2V.js`: PickWay -> PickRaidLevel/PickRaidDisk or PickSingleUseDisk -> ConfirmInfo -> Doing -> Done): create RAID `POST /v2/local_storage/raid` (body `RaidBody`, level -1 (JBOD), 0, 1, 5, 6; 10 min timeout), add/remove/format `PUT /v2/local_storage/raid {action, name, path, devices}`, mount single disk `POST /v2/local_storage/storage {path, name, format:false}`, format `format:true`. Progress through `local-storage:raid_status` and `local-storage:storage_status`.
- **Network tab** (`Network`): `GET /v2/zimaos/network/interfaces`, `GET/PUT /v2/zimaos/network/settings` (IPv4 `DHCP|Manual|Close`, address, mask, DNS; IPv6 similar), Ports/"SimulatePort" illustration, ZeroTier-based Remote ID: `GET /v2/zimaos/zt/info`, `PUT /v2/zimaos/zt/status {status: online|offline|reset}` ("Reset Network ID", "Copy ID").
- **Apps tab** (`Applications`, 57 KB): Docker disk usage `GET /v2/app_management/system/df`, prune `POST /v2/app_management/system/prune?types=`, migration cards App data / Images / Build cache, sizes `GET /v2_1/files/migration/size/{type}` (`docker_image|app_data|user_data`), state `GET /v2_1/files/migration/info`, "Rescan", per-item reset `POST /v2_1/files/migration/reset {reset_type}`.

### 4.6 Power menu (`CloseButton`)
Items: Restart, Shut down ("Shut down now"), Scheduled off (opens ScheduledContent), shows "Shutting down" while waiting. `PUT /v1/sys/state/off|restart`; afterwards polls `GET /v1/users/status` (Blocking wall) until the box answers again. Confirmation strings: "Are you sure to power off device?" / "restart device?".

### 4.7 Backup (`BackupDialog`, `Overview`, `DeviceTasks`, `BackupInfo`, `TaskCreator`, `ImportFrom`, `ZimaPickStorageDialog`, `LanAddDialog`)
- Overview of devices and tasks (`GET /v2/backup/devices`, `GET /v2/backup/tasks`), "Client not connected" tip when no device (`backupTipClosed`), Time Machine tips dialog, download link `https://www.zimaspace.com/zimaos/download`.
- New backup wizard: pick source (ZimaOS storage via `GET /v2_1/files/file?path=&index=0&size=10000&sfz=true&sort=name&direction=asc`, `POST /v2_1/files/folder`, `POST /v2_1/files/mediainfo` stream for counting; LAN storage via `POST /v2_1/files/connect` ("Server Address", "Connect as guest"); Google Drive listed), destination, schedule (Auto/...), retention ("Retain multiple backup versions of the file"). Create `POST /v2/backup/tasks`, then `POST /v2/backup/subtasks` per destination.
- Task control: `POST /v2/backup/tasks/{id}/start|stop|delete`; subtask `POST /v2/backup/subtasks/{id}/start`, edit `PUT /v2/backup/subtasks/{id} {keep_revision, schedule_type, target}`. Delete confirmation: "This action will remove the task from the list, but existing backups will remain."
- Sidebar data from Files API: `GET /v2_1/files/pin`, `/driver`, `/web/connect_cloud`, storages from `GET /v2/local_storage/storages`.
- Live updates: socket events `backup:*`, `disk:space:change`, `casaos:file:recover`, `local-storage:disk:added`.

### 4.8 Migration (`MigrationDialog`, `MigrationBlocking`, `MigrationResultDialog`, `MigrationItem`)
- Choose a target storage (`GET /v2/local_storage/storages`), shows current location, required space; confirm "I am aware of this and confirm the operation." then `POST /v2_1/files/migration/start {targetPath, type}` (type `docker_image|app_data|user_data`).
- Blocking page shows `migration:progress` (label + copied + percent) with `migrationBlockingId` kept in localStorage; state check `GET /v2_1/files/migration/state?id=` (interfaceFunctions); on `migration:end|error` the result dialog shows. States: `idle, migrating, rolling, error, success`. Error info `GET /v2_1/files/migration/err` (generated, unused).

### 4.9 Update walls (`UpdateWall`, `UpdateFailureWall`, `UpdateResult`, `UpdateConfirm`, `Blocking`)
- The `interfaceFunctions` module polls `GET /v2/installer/status` (`idle|installing|installError`); while installing the UI shows UpdateWall with step texts: "Parsing installation package", "Verifying installation package", "Unpacking installation package", "Installing update package", "Restarting device, please wait", "Migrating and adapting data", "Starting system services". It also polls `GET /v1/users/status` for the server returning; `localStorage.update_client`.
- Failure: UpdateFailureWall "Please try again later" with Back -> `PUT /v2/installer/reset`.
- Success: UpdateResult reads `GET /v2/installer/release/current` and shows release notes.
- Blocking (`/v1/users/status` polling): after reboot/factory reset/port change, waits until the call succeeds, then `location.replace(origin?t=<ts>)` after 5 s.

---

## 5. Hard parts (for a native Rust client)

1. **Realtime payloads are JSON in string maps.** Every event delivers `Properties: {k: "<json>"}`; types are not guaranteed (`health` can be bool or `"true"`; numbers as strings). Needs lenient serde (`DisplayFromStr`, untagged enums) and tolerant parsing.
2. **socket.io v4 in Rust.** Needs engine.io v4 with websocket upgrade over polling, multiplexed namespace `/`, reconnection with jitter (max 5 attempts in the web UI: a native client should retry forever), and re-emitting `room:join` on every reconnect. The server accepts the connection without a token in the main UI (Verified) while the reference source of the app module attaches `token` (7.4): behavior on a locked-down server is unknown.
3. **Auth model**: raw token header, 401 -> refresh -> replay once, token-in-query for avatar and proxy, WebSocket tokens in query for terminals. A Rust client needs a request wrapper that serializes concurrent refreshes (the web UI uses one in-flight promise, `refreshPromise`) and redacts tokens in logs.
4. **Two parallel API generations.** v1 envelope `{success, message, data}` for users/sys/container vs v2 clients (`data` field wraps payload too, but status codes differ: operations such as `PATCH /compose/{id}` answer 200 with message text "up to date" or "asynchronously" parsed as a string, see 7.2). No single response type.
5. **YAML compose bodies.** Install/apply send `application/yaml` and read back `application/yaml` by header; need a YAML parser/emitter that preserves `x-casaos` extensions.
6. **Dashboard widgets** assume a continuous 1 Hz data feed; per-NIC rate calculation uses server `time` and byte counters; per-app usage uses docker `stats` with `previous` snapshot; units and the GPU/Intel RAPL power calculation (`(E1-E0)/1e6/dt`) must be reproduced.
7. **Storage wizard** is long-running (10 min axios timeout on RAID create), disk simulation art, state machine with socket confirmation (`ADDED`).
8. **Wall/blocking flows** (update, migration, restart, port change, factory reset): a tight poll of `GET /v1/users/status` plus redirect, plus guard routing on `GET /v2/installer/status`. Port change requires reconnecting to a different origin.
9. **Micro-frontend**: App Store + app grid are a separate Vue 2 app (wujie embedding, `postMessage`-like events through message bus `casaos-ui:app:mircoapp_communicate`). Rust must reimplement it natively (section 7 has the full feature and endpoint list).
10. **btop and ttyd**: need the browser or an embedded terminal; btop requires the returned port (HTTPS, possibly self-signed cert), ttyd is plain `http://host:7681` and only reachable if SSH access is on.
11. **Self-signed HTTPS / CA download** (`/v1/gateway/ssl/ca`): trust configuration for the HTTP client.
12. **Entry bundle is 2.7 MB with module code merged into component labels**; offsets in this report are approximate.

---

## 6. Unresolved

- Body keys of `POST /v1/users/current/custom/system` are truncated in `work\calls_args.txt` (`lang, timezone, search_engine, rss_switch, power_led, ...`). Re-read `index-CpZ-UcSq.js` around the `ZexNConfigProvider` login code to get the full list.
- `ysk:card:delete` payload key was not re-read (handler `r` in YouShouldKnowContainer, offset 933552).
- `sys_usb` item fields beyond `model,size,avail` and `sys_net` fields beyond `name,state,bytesSent,bytesRecv,time` were not enumerated; exact shape of `hardwareInfo` comes from a live `GET /v1/sys/utilization` response which this task forbade.
- Whether the socket accepts unauthenticated joins on all rooms on a hardened server; the main UI sends no token.
- Which components call `GET /v2/zimaos/gpu` list vs status and the GPU apps UI in the main UI (only `GET /v2/zimaos/gpu/status` found in Home; the app module calls the rest).
- Router guards and exact route table of the main UI (only `probe\routes.json` for the gateway; the SPA route names seen: `Home`, `Login`, `Welcome`, `/migration`, `/storage`, `/network`); full SPA route table should be extracted from `index-CpZ-UcSq.js`.
- `Search` "Zima AI search" help link target and the AI search backend, unseen.
- Files-related operations (`/v2_1/files/...` 83 unique pairs) are catalogued here but their UI is the Files module (other report).
- Sign-out behavior (token clearing) not found as a server call; inferred client-side only.
- Component names in the entry chunk (`ZexNConfigProvider`, `Wallpaper`, `index`) are inexact: those blocks are module-level code of a 2.7 MB chunk.

