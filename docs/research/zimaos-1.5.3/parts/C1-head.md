# C - ZimaOS v1.5.3 main web UI: client layer, endpoints, realtime, features

Scope: the main Vue 3 bundle under `...\zimadesk-research\web\*.js` (entry `index-CpZ-UcSq.js`, lazy chunks `Home-BQCNuRpV.js`, `Login-D41JLX8l.js`, `Welcome-Bc_Zz3nj.js`, ...), plus the App Store / app grid module under `...\modules\icewhale_app\`.
Work files used: `work\ops.json`, `work\calls.json`, `work\calls_args.txt`, `work\components.txt`, `work\en_US.json`, `work\enums.txt`, `work\rt.txt`, `probe\routes.json`, `probe\entry.json`.
Convention: **Verified** = read in bundle code or generated spec (source given as `file @offset`, offsets are character offsets in the minified chunk). **Inference** = reasoned from names/structure, not seen executing. No request was sent to any API; nothing was logged into. Only static files of the app module were fetched with GET.

---

## 1. Auth & client layer

### 1.1 HTTP client (Verified)
- Every API family is an openapi-generator `typescript-axios` client. All clients are built with the same axios instance and a per-family base path: `/v2/users`, `/v1/users`, `/v1/gateway`, `/v2_1/files`, `/v2/zimaos`, `/v2/installer`, `/v2/local_storage`, `/v2/app_management`, `/v2/message_bus`, `/v1/container`, `/v1`, `/v2/backup` (`work\ops.json` field `base`; 293 operation records).
- Same-origin: the UI is served by the box and calls relative URLs. The gateway routing table (`probe\routes.json`) maps prefixes to separate internal services (one local port each): `/v1/users`, `/v2/users`, `/.well-known/jwks.json` -> user service; `/v2_1/files`, `/v2/file`, `/v2/folder`, `/v2/trash`, `/v2/pin`, `/v3/file`, `/v2/share`, `/v2/filedrop`, `/v2/migration` -> one files service (a second service serves `/v2/files`); `/v2/app_management`, `/v1/apps`, `/v1/container`, `/v2/mod_management`, `/v1/app-categories` -> app management; `/v2/zimaos`, `/v1/sys`, `/v1/zt`, `/v1/other` -> zimaos service; `/v2/local_storage`, `/v2/installer`, `/v2/message_bus`, `/v2/backup`, `/v2/virt_management`, `/v1/gateway` -> one service each.
- Auth header: raw access token in `Authorization` (no `Bearer ` prefix). Token and expiry live in `localStorage`: `access_token`, `refresh_token`, `expires_at`; `lang` holds the UI language (`index-CpZ-UcSq.js`, component list `work\components.txt`, ZexNConfigProvider LS line).
- 401 handling: the response interceptor sends `POST /v1/users/refresh {refresh_token}`, stores the new tokens and replays the failed request (raw axios call, not a generated-client call; same pattern is readable in the reference source `src\CasaOS-App-UI\src\service\service.js` (function `refreshAccessToken`), and the deployed app module `modules\icewhale_app\_unpacked2\service__service.js.txt` shows the same refresh + `Language` header).
- Login: `POST /v1/users/login {username,password}` (Login chunk and ZexNConfigProvider). First run: `POST /v1/users/register {username,password,key}` (Welcome Section2), followed by `POST /v1/users/current/custom/system`. `GET /v2/zimaos/device/info` fills the welcome/login device name. `GET /v1/users/status` is polled by Blocking, UpdateWall, CloseButton to detect the server coming back (Blocking redirects with `location.replace(...?t=<now>)` after the call succeeds).
- Token in the query string (cannot use the header): `/v1/users/avatar?token=` (image src) and `/v1/sys/proxy?token=&url=` (feed proxy). The app module also puts `?token=` on its WebSockets (see 7.4). Inference: any new client must keep the token out of logs and URLs it prints.
- Per-user settings are stored server-side as key/value blobs: `GET/POST /v1/users/current/custom/{key}` with body `{data: ...}`. Keys seen: `system` (`lang`, `timezone`, `search_engine`, `rss_switch`, `power_led`, ... - body truncated in `calls_args.txt`), `wallpaper`, `widgets_config`, and in the app module `app_order`, `link`, `shortcut`, new-app tags. Wallpaper image upload: `POST /v1/users/current/image/wallpaper` multipart (Home ChangeWallpaper).
- Other `localStorage` keys: `temperatureFormat` (SettingsDialog), `networkId` (Network widget), `backupTipClosed` (backup Overview), `update_client`, `networkStorage` (index store), `migrationBlockingId` (MigrationDialog/ResultDialog).

### 1.2 Registered micro-modules (Verified, `probe\entry.json`)
`icewhale_files` (Files, opens new tab `/modules/icewhale_files/index.html`), `icewhale_peerdrop` (PeerDrop), `zimaos_zvm`, and `icewhale_app` (app store / app grid, a wujie micro-frontend in the main UI; analysed in section 7). Files and PeerDrop are covered by other reports.

---

## 2. Endpoint catalogue

How to read: rows come from `work\ops.json` (293 generated operation records). Many families are generated twice by different bundle builds (for example the app management client appears as `l_` and `wD`, gateway as `Bw` and `gD`, the installer as three classes, file/folder both declare `/task`), so the 293 records collapse to **252 unique Method+Path pairs**. **103 unique pairs are called by the UI** (matched against the 161 call sites in `work\calls.json`; every call site matched an operation). "Used by" lists the Vue components that contain the call (names as in `work\components.txt`; `ZexNConfigProvider`, `Wallpaper`, `App`, `index` are modules inside the giant entry chunk, so the component label there is only approximate). `{}` placeholders are path parameters. Query/body names per operation: `work\ops.json` or `work\ops_list.txt`; enum values: `work\enums.txt`.

Calls that bypass the generated clients (raw URLs): `POST /v1/users/refresh`, `/v1/users/avatar?token=`, `/v1/sys/proxy?token=&url=`, socket.io at `/v2/message_bus/socket.io`, btop link `https://<host>:<port>` from `POST /v2/zimaos/tty/btop`, ttyd at `http://<host>:7681`.


