# A. ZimaOS 1.5.3 platform reference (APIs, auth, message bus, prior art)

Scope: factual reference for ZimaDesk (Rust desktop client replacing the ZimaOS web UI).
No request was sent to the live server while writing this report. Only local clones, local npm tarballs and public GitHub / zimaspace.com pages were used.

Conventions
- `R:` = `<research-root>` (research root).
- `src/X` = `R:\src\X`. Line numbers are in the local clones as of the HEAD listed in section 1.
- **[V]** = verified from source/doc text cited. **[I]** = inference, stated with its basis.
- GitHub raw URL pattern: `https://raw.githubusercontent.com/IceWhaleTech/<repo>/main/<path>` (all listed repos use branch `main`; checked with `git symbolic-ref`).

---

## 1. Repositories: open or closed, latest tag, specs

Tags below come from `git ls-remote --tags` on the existing clones (GitHub only). HEAD = last commit date of the local clone.

| Repo | Open source? | Latest tag (remote) | HEAD | API spec |
|---|---|---|---|---|
| CasaOS (core, `/v2/casaos`, `/v1/sys`, `/v1/zt`) | yes, Apache-2.0 [V] | v0.4.17-alpha1 | 2026-11-09 | `api/casaos/openapi.yaml` |
| CasaOS-Gateway | yes | v0.4.17-alpha1 | 2025-04-16 | `api/gateway/openapi.yaml` |
| CasaOS-UserService | yes | v0.4.17-alpha1 | 2025-04-16 | `api/user-service/openapi.yaml` |
| CasaOS-MessageBus | yes | v0.4.17-alpha1 | 2025-04-16 | `api/message_bus/openapi.yaml` |
| CasaOS-LocalStorage | yes | v0.4.17-alpha1 | 2025-04-16 | `api/local_storage/openapi.yaml` |
| CasaOS-AppManagement | yes | v1.3.2-alpha2 (local describe: v0.4.17-alpha1) | 2025-04-16 | `api/app_management/openapi.yaml`, `openapi_v1.yaml` |
| CasaOS-JobManagement | yes, no tags | none | 2024-05-23 | `api/job_management/openapi.yaml` (server `/v2/job_management`) |
| CasaOS-Common (jwt, middleware, ssh helper) | yes | v0.4.22 | 2026-10-29 | none |
| CasaOS-UI (legacy CasaOS web UI, Vue 2) | yes | v0.4.25 | 2026-10-12 | none |
| CasaOS-App-UI (Vue 3 TS app UI) | yes | v1.6.2-1 (local) | - | none |
| ZimaOS-Terminal | yes | v1.1.5 | 2025-02-19 | `api/openapi.yaml` (server `/v2/terminal`) |
| ZimaOS-MCP | yes, untagged, version 0.0.1 | none | 2025-04-01 | none (consumes npm clients) |
| zimaos-schema | yes | none | 2026-09-07 | **no API specs** (see 1.2) |
| ZimaOS (rauc releases + release notes) | **only release notes, assets, rauc workflow; OS is closed** | 1.8.1 | 2026-12-02 | none |
| ZimaClient (official desktop/mobile client) | **README + binary releases only; closed** | v2.3.2 | 2026-09-18 | none |
| Mod-Store | yes (module catalogue) | v29.2.4 | 2026-11-27 | none |

Raw URLs of the OpenAPI files [V: files exist under `src/<repo>/api/...`]:
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS/main/api/casaos/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-Gateway/main/api/gateway/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-UserService/main/api/user-service/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-MessageBus/main/api/message_bus/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-LocalStorage/main/api/local_storage/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-AppManagement/main/api/app_management/openapi.yaml (and `openapi_v1.yaml`)
- https://raw.githubusercontent.com/IceWhaleTech/CasaOS-JobManagement/main/api/job_management/openapi.yaml
- https://raw.githubusercontent.com/IceWhaleTech/ZimaOS-Terminal/main/api/openapi.yaml

Open-source specs lag the closed ZimaOS builds. Example: AppManagement HEAD is 2025-04-16 but the npm client for 1.5.3 is `1.5.3-alpha1` (section 1.3).

### 1.1 Where the specs for closed-source services actually live: npm packages
The ZimaOS services `/v2/zimaos`, `/v2/backup`, `/v2/virt_management`, `/v2/installer`, `/v2_1/files` and `/v2/search` have **no public source repo**, but IceWhale publishes generated TypeScript clients (openapi-generator `typescript-axios`) to npm. The previous agent mirrored them. [V]
- Tarballs: `src/mirror/*.tgz`; unpacked: `src/mirror/<name>/package/dist/{api.d.ts,api.js,v1/...}`.
- Endpoint tables extracted from `api.js`: `src/tables/<name>-v{1,2}.md` (method, path, operationId, API class, params, security, summary). **Read these first.**
- Versions chosen: `src/npm/selected-versions.json`:
  `zimaos-openapi 1.4.2-alpha6`, `icewhale-files-openapi 1.4.2-alpha4`, `icewhale-files-backup-openapi 1.4.2-alpha14`, `zimaos-virtmanagement-openapi 1.4.2-alpha7`, `zimaos-appmanagement-openapi 1.5.3-alpha1`, `zimaos-ota-openapi 1.5.1-alpha3`, `zimaos-localstorage-openapi 1.4.2-alpha15`, `zimaos-messagebus-openapi 1.4.2-alpha2`, `zimaos-gateway-openapi 1.4.2-alpha8`, `zimaos-modmanagement-openapi 1.4.2-alpha8`, `zimaos-userservice-openapi 1.4.1-alpha3`, `zimaos-search-openapi 1.4.1-alpha9`, `zimaos-all-in-one-openapi 0.0.4`, `zimaos-ai-openapi 0.0.79`, `icewhale-drive-openapi 1.4.2-alpha1`, `icewhale-openapi 0.0.1-alpha5`.
- Only `zimaos-appmanagement` is at 1.5.3; the rest are older (1.4.x) or 1.5.1. Endpoints added in 1.5.x for those services may be missing. **[I]** The real 1.5.3 web bundle (`R:\work\ops_list.txt`, from the live UI's JS, previous agent) is the authoritative cross-check and contains the same operation sets as these tables for the services I compared.

### 1.2 zimaos-schema and ZimaOS-MCP (checked closely)
- **zimaos-schema**: JSON Schemas for ZimaApp v2 compose files only (`schema/zimaapp/v2/{repository,x-casaos,zimaapp-v2app}.schema.json`, `schema/compose-go/v1.20.2/compose-spec.json`), generated from AppManagement Go types (`src/zimaos-schema/schema/zimaapp/v2/README.md:3`). No HTTP endpoint list. Useful for a compose/app editor (validate `x-casaos`), not for the API layer. [V]
- **ZimaOS-MCP** (`src/ZimaOS-MCP`, 24 files): small MCP server. It holds no spec and no endpoint list, but it is **a working minimal client** and confirms:
  - Login: `POST {host}/v1/users/login` JSON `{username,password}`; token read from `data.token.access_token` (`src/index.ts` lines 4-20).
  - Auth header is the raw token: `headers: {'Authorization': token}` (`src/lib/getAxios.ts:17`).
  - Files API base is **`/v2_1/files`** (not `/v2`) with the `@icewhale/icewhale-files-openapi` client (`getAxios.ts:16-40`); search base `/v2/search`, storage base `/v2/local_storage` (`getAxios.ts:49-77`).
  - Operations used: `getFiles(path,0,100000,'true','name','asc')`, `postCreateFile({path})`, `putFile({path,content})`, `getFileDownload(path)`, `searchFile({keyword,dir})` (`src/tools/*.ts`).
  - Consequence **[I]**: `/v2_1/files` serves the same operation set as the `icewhale-files-openapi` v2 table; it is the Files module base on 1.5.3 (`R:\work\ops_list.txt:167-269` lists every Files API class with base `/v2_1/files`).

### 1.3 Gaps in public specs
- `/v3/file` (preview/download by token): no spec anywhere. Usage verified from the Files bundle only (section 3.5).
- `/v2/files` (port 42055): no spec. **[I]** older alias of `/v2_1/files`; unverified.
- `/v2/backup`: spec exists (`icewhale-files-backup-openapi`, 7 endpoints, section 2.9).
- `/v1/gateway`, `/v2/installer`: specs exist via npm (sections 2.2, 2.10).

---

## 2. Services: base path, auth, endpoints

All services below use header `Authorization: <raw access token>` (apiKey in header, no `Bearer`) in the generated clients [V: every row of `src/tables/*.md` shows `Authorization(header)`; MCP `getAxios.ts:17`]. Success envelope for most v1/v2 handlers is `{success:int, message:string, data:...}` [V: `src/CasaOS-UserService/route/v1/user.go:151-156`]. v2 error bodies use `{message}` [V: `src/CasaOS-AppManagement/route/v2/compose_app.go:486`].

Port map (from the task, gateway route table) is not repeated here; ports change per boot, so go through the gateway.

### 2.1 Users: `/v1/users`, `/v2/users` (+ `/.well-known/jwks.json`)
Source: `src/tables/zimaos-userservice-openapi-v1.md`, `-v2.md`; routes `src/CasaOS-UserService/route/v1.go:31-83`.
v1 (`/v1/users`):
- POST `/login` login; POST `/refresh` refresh; POST `/register` first-user / register; GET `/status` boot/init status; GET `/name` all usernames; GET `/avatar`, PUT `/avatar` (token also via query); GET `/image?path=`; GET `/{username}` user info (spec path is `/v1/users/{username}` literal).
- GET/PUT `/current` current user; PUT `/current/password`; GET/POST/DELETE `/current/custom/{key}` per-user JSON config; POST/PUT `/current/image/{key}`, DELETE `/current/image?path=` (wallpaper etc.); DELETE `/` delete all; DELETE `/{id}`.
v2 (`/v2/users`): GET `/check-init?scene=`; Samba users GET/POST/PUT/DELETE `/samba/user`.
Auth skip: login, register, refresh, name, image, status are outside the JWT group (`v1.go:31-38`). Localhost callers skip JWT (`v1.go:44-46`).

### 2.2 Gateway: `/v1/gateway`
`src/tables/zimaos-gateway-openapi-v2.md`: GET/PUT `/port` (gateway port); GET `/ssl`, POST `/ssl`, PUT `/ssl?status=`, GET `/ssl/ca?type=` (download CA). Gateway also validates JWT for `/v1/gateway` management routes, header first then `?token=` (`src/CasaOS-Gateway/route/management_route.go:95-109`).

### 2.3 System and misc: `/v1/sys`, `/v1/other`, `/v1/zt`, `/v1/notify`, `/v1/port`
`src/tables/zimaos-openapi-v1.md`: GET `/sys/hardware`, `/sys/utilization`, `/sys/logs?line=`, `/sys/proxy?url=`, `/sys/entry`; PUT `/sys/state/{state}`; POST `/sys/stop`; GET `/port`; PUT `/port/state/{port}`; GET `/other/search`; POST `/notify/{path}`, `/notify/system_status`; ANY `/zt/*` (ZeroTier proxy, section 6).

### 2.4 ZimaOS device module: `/v2/zimaos` (closed source)
`src/tables/zimaos-openapi-v2.md` (all with `Authorization` header):
- Device: GET/PUT `/device/info`, GET `/device/image?model&type`.
- Network: GET `/network/interfaces`, GET/PUT `/network/settings`. SSH: GET/PUT `/ssh`. DLNA: GET/PUT `/dlna`, GET/PUT `/dlna/config`.
- GPU: GET `/gpu?size&avx2`, `/gpu/status`, `/gpu/applications`, PUT `/gpu/applications/{store_app_id}`.
- Health: GET `/health/ports`, `/health/services`, `/health/logs`. Connect: GET `/connect/status` (fields `theoretical_speed, model, ip, status`; `api.d.ts:34-`).
- Service control: GET/PUT `/service/{service_id}/status`. Schedule: GET/PUT `/scheduledoff`. Seventh drive light: PUT `/seventh`.
- ZeroTier: GET `/zt/info` (`ZTInfo {id,name,status,ip}`), PUT `/zt/status`.
- TTY: POST `/tty/btop` returns `{port}` (see 6.2). File test: GET `/file/test`.
- UPS endpoints exist in the 1.5.x bundle (`R:\work\ops_list.txt:47` "UPSMethodsApi") but not in the 1.4.2 npm table. [V for bundle listing]

### 2.5 Local storage: `/v2/local_storage` (+ legacy `/v1`)
`src/tables/zimaos-localstorage-openapi-v2.md`: disks GET `/disk`, `/disk/info?path`, GET/PUT `/disk/sleep`, GET `/disk/sleep/status?device_path`; mounts GET/POST/PUT/DELETE `/mount`; RAID GET/POST/PUT/DELETE `/raid`; storages GET `/storages`, GET/POST/DELETE `/storage`. Legacy v1 table (`-v1.md`): `/v1/disks*`, `/v1/storage`, `/v1/cloud`, `/v1/usb/usb-auto-mount`. Events: section 4.

### 2.6 App management: `/v1/apps`, `/v1/app-categories`, `/v1/container`, `/v2/app_management`, `/v2/mod_management`
v2 app_management (`src/tables/zimaos-appmanagement-openapi-v2.md`, 1.5.3-alpha1):
- Store: GET `/appstore`, POST `/appstore?url`, DELETE `/appstore/{id}`, POST `/web/sync/appstore`; GET `/categories`; GET `/apps?category&author_type&recommend&sort&page&limit`; GET `/apps/{id}`, `/apps/{id}/compose`, `/apps/{id}/stable`, `/apps/{id}/stable/{serviceName}`; GET `/apps/upgradable`.
- Installed compose apps: GET/POST `/compose` (`dry_run`, `check_port_conflict`, `uncontrolled`), GET/PUT/PATCH(`force`)/DELETE(`delete_config_folder`) `/compose/{id}`, PUT `/compose/{id}/status` (start/stop/restart), GET `/compose/{id}/containers`, GET `/compose/{id}/logs?lines`, GET `/compose/{id}/healthcheck`, POST `/web/compose/path`.
- Containers/images: GET `/container/{id}/healthcheck`, PATCH `/container/{id}?pull&force`, POST `/image` (batch pull by `container_ids`).
- Common: POST `/convert?type` (docker run/compose conversion), GET/PUT/DELETE `/global/{key}`, GET `/global`, GET `/system/df`, POST `/system/prune?types`, GET `/info`, GET `/web/appgrid` (internal).
v1 container (`-v1.md`): GET `/v1/container/{id}/terminal?cols&rows` (WebSocket, 6.3), GET `/v1/container/usage`, `/networks`, `/{id}`, `/archive/{id}`, `/{id}/compose`, PUT/DELETE `/{id}`.
mod_management (`-modmanagement-openapi-v2.md`, closed/older): GET/POST `/management/modules`, POST `/web/management/modules` (async install), GET/POST `/modules`, GET/PUT `/modules/{name}/status`, DELETE `/management/modules`.

### 2.7 Files: `/v2_1/files` (UI), `/v2/file`, `/v2/folder`, ... (closed source, spec from npm `icewhale-files-openapi 1.4.2-alpha4`)
Full table: `src/tables/icewhale-files-openapi-v2.md` (about 90 operations). Groups:
- Files: GET `/file?path&index&size&sfz&sort&direction` list; POST/PUT/DELETE `/file` create/modify/delete; GET `/file/download?path`; GET `/file/online?path`; GET `/file/compression`, POST `/file/compression` (decompress); POST `/file/stats`; DELETE `/file/trash`; history GET/POST/DELETE `/file/history`; POST `/file/video/generate/image`; GET/PUT `/file/search`; GET `/file/upload` (chunk check), POST `/file/upload` (chunked), POST `/file/uploadV2` (section 7), GET `/file/upload_info`.
- Folder: POST/PUT/DELETE/GET `/folder` (`path`, `size`).
- Tasks (copy/cut/move queue): POST `/task/{copy,cut,duplicate,decompress,import,migrate,retry}`, GET/DELETE `/tasks`, POST `/task`, PUT/DELETE `/task/{id}`.
- Trash: GET/POST/DELETE `/trash`, GET `/trash/stats`, POST `/trash/empty`.
- Share: POST/PUT/DELETE/GET `/share`, GET `/share/list`, Samba service `/share/samba`, `/share/samba/features`. Share via link (torrent-based): GET/POST `/torrent`, POST `/torrent/precreate`, GET/PUT `/torrent/{info_hash}`.
- Pins: GET/POST/PUT/DELETE `/pin`. Thumbnails GET `/thumbnail?path`. Media info POST `/mediainfo`.
- Cloud/network storage: GET/DELETE `/cloud`, POST/GET/DELETE `/connect`, GET `/web/connect_cloud`, GET `/driver`, DELETE `/file/storage`, POST `/file/storage/predelete`.
- Migration: GET `/migration/{info,err,state,size/{type}}`, POST `/migration/{start,reset}`.
- FileDrop/PeerDrop: GET `/filedrop/peers`, GET `/filedrop/ws?peer=` (WebSocket). Details in `R:\reports\parts\D-peerdrop.md`.
- Health: GET `/health/dependencies`.
Base path: the 1.5.3 Files bundle sets `Sg="/v2_1/files"` (`R:\modules\icewhale_files\main-DmNt7h4-.js` at offset 2312979 region: `s9=\`${Sg}/file/uploadV2\``). [V]

### 2.8 Search: `/v2/search`
`src/tables/zimaos-search-openapi-v2.md`: POST `/file` search (`{keyword, dir}`; result `data.hits[]._source.{dir,name}` per MCP `src/tools/SearchFile.ts`), GET `/stats`, GET `/ping`. Whether the 1.5.3 gateway route table includes it is not stated in the task. **[I]** it is reached via the files service (`/v1/other/search` and `/v2_1/files/file/search` also exist).

### 2.9 Backup: `/v2/backup`
`src/tables/icewhale-files-backup-openapi-v2.md` (1.4.2-alpha14): POST/GET `/tasks`; GET `/tasks/{device_id}`; GET `/devices`; PUT/DELETE `/subtasks/{subtask_id}`; GET `/storages/almost_full`. Separate Zima Client-side backup service spec (`src/ext/CorrectRoadH__IceWhale-OpenAPI/zima-client-backup/openapi.yaml:16-60`): GET/POST/DELETE `/backup`, PUT `/device/auth {token}` (the client pushes the access token to a local backup agent). [V; third-party mirror, last commit 2023]

### 2.10 Installer / OTA: `/v2/installer`
`src/tables/zimaos-ota-openapi-v2.md` (1.5.1-alpha3): GET `/status`, GET `/release/current`, GET `/release/latest`, GET `/background`, GET `/web/notice`, POST `/install`, PUT `/reset`, GET/PUT `/beta-subscription`. The "all-in-one" 0.0.4 table (`zimaos-all-in-one-openapi-v2.md`) adds `/release`, `/merge*`, `/usb/usb-auto-mount`, an older installer layout; do not target it.

### 2.11 Virtualization (ZVM): `/v2/virt_management`
`src/tables/zimaos-virtmanagement-openapi-v2.md` (1.4.2-alpha7): GET `/info`; domains GET/POST `/domain`, PUT/DELETE `/domain/{name}` (`graceful`,`purge`), PUT `/domain/{name}/status`, GET/POST `/domain/{name}/disk`, DELETE `/domain/{name}/disk/{dev}`, GET `/domain/{name}/interface`, POST `/domain/{name}/key` (send keys); OS images GET `/osim/images`, `/osim/images/featured`, `/osim/image/path`, POST/GET `/osim/download`, GET/DELETE `/osim/download/{id}`; POST `/installation`; GET `/pool`, `/pool/{uuid}/volume`; web helpers GET `/web/domain`, GET/PUT `/web/domain/last`. No console/VNC endpoint appears in the spec. [V] How the UI shows the VM screen is not covered here (gap; see `R:\work\zvm\*`).

### 2.12 Others
- Job management `/v2/job_management`: GET/POST `/jobs`, `/jobs/{id}`, `/jobs/{id}/priority`, `/jobs/{id}/status`, `/port` (`src/CasaOS-JobManagement/api/job_management/openapi.yaml`). Not in the 1.5.3 route table given in the task. [V file; I not deployed]
- AI service (`zimaos-ai-openapi 0.0.79`, `src/tables/zimaos-ai-openapi-v2.md`, base `http://localhost`): `/v1/ai/*`, `/v2/ai/*` (generate, ocr, tag, subtitle, summary, model start/stop). Not in the task's route table; ignore for 1.5.3.

---

## 3. Auth (verified from source)

Caveat: the open source UserService is CasaOS v0.4.17-alpha1 (2025-04). ZimaOS 1.5.3 is closed and may differ. The task states raw-token header and `POST /v1/users/login`, `POST /v1/users/refresh {refresh_token}` already confirmed live, which agrees with this source.

### 3.1 Login
- `POST /v1/users/login` body `{"username","password"}` (`src/CasaOS-UserService/route/v1/user.go:103-108`). Rate limited (`limiter.Allow()`, line 95).
- Password compared as MD5 of the plaintext (`user.go:122`, `pkg/utils/encryption/md5_helper.go`). The client sends the plaintext over HTTPS/HTTP; no client-side hash. [V]
- Response (`user.go:129-156`): `{"success":200,"message":"ok","data":{"token":{"access_token","refresh_token","expires_at"},"user":{...password blanked}}}`. `expires_at` is a Unix timestamp, set to now + 3 h (`user.go:143`).
- `VerifyInformation` struct: `refresh_token`, `access_token`, `expires_at:int64` (`model/system_model/verify_information.go:12-15`).
- Error cases: user not found -> `success` = USER_NOT_EXIST; wrong password -> USER_NOT_EXIST_OR_PWD_INVALID; both HTTP `common_err.CLIENT_ERROR`; rate limit TOO_MANY_REQUEST.

### 3.2 Tokens and refresh
- JWT, algorithm **ES256** (ECDSA P-256) [V: `src/CasaOS-Common/utils/jwt/jwt.go:30`, key gen `jwt_helper.go:64`].
- Claims: `username`, `id` (int user id), registered `exp, iat, nbf, iss` (`jwt.go:12-27`).
- Access token: `iss="casaos"`, lifetime **3 h** (`jwt.go:55`). Refresh token: `iss="refresh"`, lifetime **7 days** (`jwt.go:59`).
- `POST /v1/users/refresh` body `{refresh_token}` -> new access AND new refresh token (rotation) and `expires_at` = now + 3 h; the refresh token must be unexpired and `iss=="refresh"` (`user.go:702-738`). Invalid -> HTTP 401.
- The 1.5.3 Files bundle refresh interceptor does the same: on 401 posts `/v1/users/refresh {refresh_token}`, expects `f.data.success===200` and `data.{access_token,refresh_token,expires_at}`, retries the request with the new `Authorization` (`R:\modules\icewhale_files\main-DmNt7h4-.js` around offset 335599-335924). [V]
- Reference token example (alg ES256, claims username/id/iss/exp/nbf/iat): `src/ext/CorrectRoadH__IceWhale-OpenAPI/zima-client-backup/openapi.yaml:70`.

### 3.3 `/.well-known/jwks.json`
- Public key of the user service key pair as JWKS: one EC key `{kty:"EC", crv:"P-256", x, y}` base64url (`CasaOS-Common/utils/jwt/jwt_helper.go:21-30,74-87`), path const `.well-known/jwks.json` (line 32).
- Other services (gateway, message bus, files, ...) fetch it from the user service and validate access tokens locally (`CasaOS-Common/external/user_service.go:72-103`, uses the first key). **[I]** A desktop client can fetch it to verify tokens or read `exp` offline; it does not need it to call APIs. Public, no auth needed (used by in-process services without a token).
- Client-side use: decode the JWT payload to read `exp` and schedule refresh before expiry (no signature check required for scheduling).

### 3.4 How credentials are carried
- HTTP: `Authorization: <access_token>` raw, no `Bearer` [V: `src/CasaOS-UserService/route/v2.go:84` returns the raw header value to the validator; MCP `getAxios.ts:17`].
- Query fallback: `?token=<access_token>` accepted when no Authorization header on v1 users routes, gateway management routes and the shared `jwt.JWT` middleware (`UserService/route/v1.go:62-68`; `CasaOS-Common/utils/jwt/jwt_helper.go:51-57`; `Gateway/route/management_route.go:104-110`). v2 users routes accept the header only (`route/v2.go:82-86`). [V]
- Used for `<img>`/download/iframe/WebSocket URLs where headers cannot be set:
  - Avatar: `v1/users/avatar?token=` (`src/CasaOS-UI/src/components/account/AccountPanel.vue:30`); wallpaper `/v1/users/current/image/{key}?token=&type=wallpaper` (`WallpaperModal.vue:173`).
  - Container terminal WS: `ws(s)://host/v1/container/{id}/terminal?token=<t>` (`CasaOS-UI/src/components/Apps/AppTerminalPanel.vue:38`).
  - Files 1.5.3: thumbnails `.../thumbnail?path=<enc>&token=<t>&type=thumbnail`; preview/download `/v3/file?token=<t>&files=<comma-joined paths>&action=preview|download` (download uses a hidden iframe) (`R:\modules\icewhale_files\main-DmNt7h4-.js` near offsets 1712414 and 1712800). [V]
  - Socket.io (App UI): `io(wsURL,{path:'/v2/message_bus/socket.io/', transports:['websocket','polling'], query:{token}})`, token re-synced on reconnect (`CasaOS-App-UI/src/socket/index.ts:21-64`). The legacy UI connects with no token (`CasaOS-UI/src/main.js:35-38`).
  - Message bus plain WebSocket upgrade: JWT is **skipped** for GET with `Upgrade: websocket` in the open source bus (`CasaOS-MessageBus/route/routers.go:51-53`). [V for CasaOS; I that ZimaOS 1.5.3 still behaves so, 1.6.2 notes mention a "high-risk issue in the messaging service" fix (`ZimaOS/release-note/1.6.2/en_US.md`), so do not rely on unauthenticated WS: always send the token]
- Localhost callers (127.0.0.1/::1) bypass JWT in every service (`v1.go:44-46`, `routers.go:47`). Irrelevant for a remote client.

### 3.5 Other auth observations
- Token validity is checked purely by signature + exp; there is no server-side revocation in the code read. [I]
- `Authorization` header is exposed in CORS; CORS is `*` with credentials on all services (`route/v2.go:56`, `routers.go:27-34`).
- Release 1.5.4 fixes "authentication bypass via system-level username handling" and an open redirect in the login `redirect` parameter (`ZimaOS/release-note/1.5.4/en_US.md`). A client should still target >= 1.5.4 in docs; 1.5.3 is affected. [V]
- 1.8.0: "after the device restarts, users no longer need to re-enter their password in most scenarios" (`release-note/1.8.0`). **[I]** the signing key pair now persists across reboots; on older versions a reboot may invalidate tokens (key generated in `service/user.go:117`, `GenerateKeyPair`).

---

## 4. Message bus (`/v2/message_bus`)

Source: `src/CasaOS-MessageBus`, `src/tables/zimaos-messagebus-openapi-v2.md`.

### 4.1 Model [V: `model/structs.go`]
- **Source ID**: string identifying the publisher (service), e.g. `casaos`, `app-management`, `local-storage`, `ysk`, `message-bus`, `casaos-ui`.
- **Event type**: `(SourceID, Name, PropertyTypeList)`. **Event**: `{ID, SourceID, Name, Properties: map[string]string, Timestamp (ms), UUID}`. All property values are strings (complex values are JSON strings, e.g. `ysk:card:upsert` property `card:body` = JSON text, `pkg/ysk/ysk.go:12-18`).
- **Action type / Action**: same shape, used for commands to a source (published by clients, consumed by the source).
- Services register their types at start (POST `/event_type`, `/action_type`) and publish (POST `/event/{source_id}/{name}`, body = property map). Clients subscribe. Consumers should expect unregistered names to be rejected: publish returns 400 "event type ... not found" (`route/api_route_event.go:122`). [V]
- Heartbeat event: source `message-bus`, name `message-bus:heartbeat` (`common/constants.go:7-8`).

### 4.2 Endpoints
- REST: GET `/event_type`, `/event_type/{source_id}`, `/event_type/{source_id}/{name}`; POST `/event_type`; same four for `/action_type`; POST `/event/{source_id}/{name}`; POST `/action/{source_id}/{name}`; GET `/ysk` (cards to display), DELETE `/ysk/{id}`.
- **Plain WebSocket**: GET `/event/{source_id}?names=a,b` and GET `/action/{source_id}?names=...`. Server upgrades (`ws.UpgradeHTTP`), sends a ping and JSON messages; without `names` it subscribes to all event types of the source (`route/api_route_event.go:128-143,167-196`). Legacy UI: `ws(s)://host/v2/message_bus/event/{domain}` with `domain` e.g. `casaos` (`CasaOS-UI/src/components/CoreService.vue:133`). One socket per source ID. [V]
- **Socket.IO**: `/v2/message_bus/socket.io/` (both `/socket.io` and `/socket.io/` supported, `route/api_route_socketio.go:11`); engine.io transports websocket + polling (`service/socketio_service.go:62-67`); server library fork `github.com/CorrectRoadH/go-socket.io` (**Socket.IO protocol v2/v3-era engine.io, not v4**: **[I]** based on the go-socket.io lineage; the web clients use `socket.io-client` via `require`, version not checked here).
- Socket.IO semantics: every connection joins rooms `event` and `action` (`socketio_service.go:74-75`). The server broadcasts `BroadcastToRoom("/", "event", <event.Name>, <event JSON>)`, i.e. **the socket.io event name is the bus event name** (e.g. `casaos:system:utilization`) and the payload is the full event object; actions use room `action` and the action name (`socketio_service.go:21-33`). Clients listen with `socket.on("<event name>", ...)` (Vue `sockets: {...}` blocks, e.g. `FilePanel.vue:1107`, `AppCard.vue:559`). The 1.5.3 Home bundle does `Ht.on("casaos:system:utilization", A)` (`R:\web\Home-BQCNuRpV.js` near offset 823257). [V]
- Clients can also publish events through REST (UI posts to `/v2/message_bus/event/casaos-ui/{name}`, `CasaOS-UI/src/events/index.js:21`).

### 4.3 Event names defined in open source [V]
- `casaos` (`CasaOS/common/message.go:9-11`): `casaos:system:utilization`, `casaos:file:recover`, `casaos:file:operate`.
- `app-management` (`CasaOS-AppManagement/common/message.go`): `app-store:register-{begin,end,error}`; `app:{install,uninstall,update,apply-changes,start,stop,restart}-{begin,end,error}` plus `app:install-progress`; `docker:image:pull-{begin,progress,end,error}`, `docker:image:remove-*`, `docker:container:{create,start,stop,rename}-{begin,end,error}`. Properties: `app:name`, `app:title`, `app:icon`, `app:progress`, `docker:container:id`, `docker:container:name`, `docker:image:name`, `docker:image:updated`, `message`.
- `local-storage` (`CasaOS-LocalStorage/common/message.go:64-65`): `local-storage:<devtype>:<action past tense>`, e.g. `local-storage:disk:added`; properties prefixed `local-storage:` (`bus`, `vendor`, `model`, `path`, mount point...) (`message.go:20-23`; `CoreService.vue:123` reads `local-storage:path`, `mount_point`).
- `ysk` (`CasaOS-MessageBus/common/message.go`): `ysk:card:upsert` (`card:body` JSON), `ysk:card:delete` (`card:id`, e.g. `task:application:install`).
- ZimaOS-only sources (files task progress, backup, ZVM, update, UPS) are not in public source. To list them on a live system: GET `/v2/message_bus/event_type` (read-only, requires token; not performed here). Gap.

### 4.4 Actions
Actions flow client -> source (`POST /action/{source_id}/{name}`), delivered to subscribers via WS `/action/{source_id}` or socket.io room `action`. No action types are defined in the open-source services read; they are an extension point. [V by absence in `common/*.go`; the 1.5.3 UI does not seem to use actions — not verified]

---

## 5. Releases and ZimaClient

### 5.1 Release notes 1.5.0 to 1.5.3 (source: `src/ZimaOS/release-note/<ver>/en_US.md`; web: https://github.com/IceWhaleTech/ZimaOS/tree/main/release-note)
- **1.5.0**: new Zima Backup app and backup process; Apps start/stop status in launcher; GPU option in App settings; free upgrade to Plus.
- **1.5.1**: fixes (sub-user login with special-char passwords, RAID names with spaces, ZVM image links); backup root-directory selection; Docker pull strategy; `get info` fix in Files.
- **1.5.2**: UPS via USB; HEIC Live Photo preview; one-click app cache cleanup; built-in Markdown editor; backup UI and task management rework; Samba CP850.
- **1.5.3**: new Realtek r8152 driver, Intel Battlemage GPU driver; fixes: UPS startup, backup data display, avatar change, Midnight Commander path, **BTOP failed to open on some devices**, NVIDIA selection in app settings; **authorization logic: timeouts, IPv4 fallback requests**; white screen in Settings popups. No endpoint changes are named. [V]

### 5.2 After 1.5.3 (API-relevant parts)
- **1.5.4**: encrypted folders (testing); SMB "Pause Sharing"; Storage button in Files; SMB over IPv6/domain; fixes auth bypass via system username and open redirect in login; removed 10,000-file listing limit in Files. **[I]** file list responses may now be larger/paged differently (`index`,`size` params).
- **1.6.0**: custom storage-device display, USB class management, RAID metadata persistence, custom device image/login wallpaper (probably `/v1/users/current/image/{key}` and `/v2/zimaos/device/image`); mod_management pull fix.
- **1.6.2**: security fixes in account, file and messaging services; SSH root login off, NFS off by default; Files dark mode; Alibaba Cloud Drive; OneDrive key fix; kernel 6.18.9.
- **1.7.0**: new App Store UI, app management page, discovery page, native YAML support; improved container logs and container terminal UI. **[I]** new/changed `/v2/app_management` operations likely; the npm client for 1.5.3-alpha1 predates them.
- **1.7.1**: file-service security fix; Docker URL/port handling; ZimaClient remote access (ZimaNet) requires >= 1.7.0 (`src/ZimaClient/README.md:"Before You Start"`).
- **1.8.0**: Gallery/Photos app (search, map, albums, memories), Spotlight, fan control, AMD temperature; app uninstall can keep data; password re-entry after restart reduced.
- **1.8.1**: external file sharing, Photos multilingual search and problem-file management, RAID sync speed setting, PeerDrop stability and UI.
Impact for ZimaDesk: target 1.5.3 per the brief, but 1.7+ adds app-store, photos and sharing endpoints that exist only in closed builds; capture them from the live bundle if the target moves.

### 5.3 ZimaClient (official client) - direct prior art
Verified facts:
- Closed source. The GitHub repo contains only a README testing guide and screenshots (`src/ZimaClient/README.md`, 13 files); binaries are attached to releases (v2.3.2: Windows x64 `.exe`, macOS arm64 `.pkg`, Android `.apk`, iOS via TestFlight) (https://github.com/IceWhaleTech/ZimaClient/releases).
- Requires ZimaOS >= 1.7.0 for the new remote mode; Windows 10+, macOS 15+, iOS 16+, Android 11+ (`README.md`, "Before You Start").
- Behaviour: tray/taskbar app; finds the device by LAN discovery, Network ID / Remote ID, direct IP, or Tailscale/ZeroTier IPs; "chooses the best path" (LAN, Thunderbolt, remote); opens the ZimaOS web UI through the chosen path; quick actions: PeerDrop, Backup, Open in Finder; computer-folder backup to ZimaOS; SMB shared folder access; Mobile photo backup on phones (https://www.zimaspace.com/docs/zimaos/zimaclient-install, https://shop.zimaspace.com/blogs/zima-campaign-hub/zima-client-smart-connector-zimaos, https://github.com/IceWhaleTech/ZimaClient/releases).
- Remote: P2P over ZeroTier; the NAS runs its own ZeroTier network controller; only ZeroTier's public discovery root servers are used (same zimaspace install page, FAQ 3). Install stalls when ZeroTier is missing, so the client depends on a ZeroTier service/package (FAQ 1).
- Local processes named `Zima`, `Zima Helper`, `zima-client-backup` (macOS Activity Monitor FAQ 2); logs at `%AppData%\Zima\logs` and `~/Library/Application Support/Zima/logs`.
- Backup agent API: `zima-client-backup` spec (section 2.9).
Inferred (**[I]**, no source states it): "Zima Helper" is Electron's naming convention for helper processes, so the desktop client is probably Electron with a separate Go backup agent. The mobile app is a separate codebase (store pages: https://play.google.com/store/apps/details?id=net.icewhale.zima, https://apps.apple.com/lt/app/zima-client/id6743763150). Tech stack is **not published**.
Which APIs it uses: not published. Likely the same web APIs as the UI (it opens the UI) plus the backup agent. Third-party Flutter client `src/ext/AppsCli__casazima_cli` (casazima_cli) and `src/ext/andre0xFF__zimaos-mcp`, `lvgvs__zimaos-mcp-server` are community prior art for direct API use (not analysed in depth here).
Positioning for ZimaDesk: ZimaClient wraps the web UI; ZimaDesk replaces it with native screens, so no overlap in code, but its connection selection (LAN/ZeroTier) and backup agent are features ZimaDesk would otherwise lack.

---

## 6. Remote access (ZeroTier) and Terminal

### 6.1 ZeroTier endpoints
- `GET|POST|... /v1/zt/*` is a transparent proxy to the local ZeroTier service: reads port from `/var/lib/zerotier-one/zerotier-one.port`, adds header `X-ZT1-AUTH` from `/var/lib/zerotier-one/authtoken.secret`, forwards method, body, headers, returns status and body unchanged (`src/CasaOS/route/v1/zerotier.go:20-70`; mounted `route/v1.go:193-196`, forwarded prefix `main.go:146`). [V]
  So `GET /v1/zt/status`, `/v1/zt/network`, `/v1/zt/controller/network...` map to ZeroTier's local API. The `v1ZerotierGroup.Use()` call registers no middleware in this file; whether the gateway enforces JWT on `/v1/zt` is not shown. **[I]** treat as authenticated-only; it exposes the full ZeroTier service API.
- v2 (`/v2/zimaos/zt/info`, PUT `/zt/status`): `ZTInfo {id,name,status,ip}`. In the CasaOS reference, `GetZerotierInfo` lists controller networks, finds the one named `common.RANW_NAME` and reports `status` online/offline based on `routes[0].via` (`src/CasaOS/route/v2/zerotier.go:19-45`); `SetZerotierNetworkStatus` is a stub in CasaOS (`zerotier.go:15-17`); ZimaOS implements it (closed). [V for CasaOS]
- ZimaOS 1.7+: Settings -> Network -> Remote access toggle plus Remote ID (`ZimaClient/README.md`, Step 1). The API behind that toggle is not public. Gap.
- Central design: the NAS hosts its own ZeroTier controller; clients join the NAS-controlled network (zimaspace install page FAQ 3). For ZimaDesk this means "remote" = reach the NAS ZeroTier IP once the PC joined the same network; the HTTP API is unchanged. **[I]**

### 6.2 Terminal (btop/ttyd) in the 1.5.3 UI
- The web UI "Terminal"/btop button calls `POST /v2/zimaos/tty/btop` (response `{data:{port}}`; default 443 if missing) then opens `http://<same hostname>:<port>` in a new tab (`R:\web\Home-BQCNuRpV.js` near offset 823257; `api.d.ts:952 TTY{port:number}`). No token is attached to that URL. [V]
- `ZimaOS-Terminal` v1.1.5 (open source) is a Go module whose only API is `POST /v2/terminal/terminal` returning `{port}` (random port 20000-60000) after spawning `ttyd -p <port> -W -o env SHELL=/bin/bash /usr/bin/btop` (`src/ZimaOS-Terminal/route/route.go:106-120`, `api/openapi.yaml:12-23`). JWT check on header only (`route.go:68-87`), localhost skipped. Its module page `/modules/zimaos_terminal/index.html` redirects the browser to **port 5555** on the same host (`usr/share/casaos/www/modules/zimaos_terminal/index.html:11-14`), service `zimaos-terminal` (`zimaos-terminal.service`). README says install with `zpkg install zimaos-terminal` on ZimaOS > 1.2.5. [V]
- Therefore: the terminal is **ttyd**, a separate process on a dynamic (btop) or fixed 5555 port; ttyd serves HTTP + WebSocket on that port and the code read performs no auth on it (`-W` = writable). Whether 5555 requires ttyd credentials is not visible in the repo. **[I]** ttyd wire protocol (WebSocket subprotocol `tty`, first message JSON with `AuthToken`, `columns`, `rows`; type-prefixed frames '0' input, '1' resize, '2' pause...) is ttyd's own, documented upstream (https://github.com/tsl0922/ttyd); I could not fetch the protocol header (404 on raw URL), so confirm before use. Alternative for ZimaDesk: embed own terminal over SSH (`/v2/zimaos/ssh` toggles sshd) or use the container terminal below.
- btop failing to open on some devices was fixed in 1.5.3 (`release-note/1.5.3`). [V]

### 6.3 Container terminal (WebSocket, token in query)
`GET /v1/container/{id}/terminal?cols=<n>&rows=<n>&token=<access_token>` upgrades to WebSocket (gorilla, `CheckOrigin` always true, 5 s handshake timeout) and attaches a Docker exec shell (`src/CasaOS-AppManagement/route/v1/docker.go:41-75`, route `v1.go:76`). Client protocol (from `CasaOS-UI/src/components/logsAndTerminal/TerminalCard.vue:129-198` and `CasaOS-Common/utils/ssh/helper.go:99-130,316-325`):
- Server -> client: raw terminal bytes as text frames (xterm AttachAddon). A frame equal to `"\r\n\u001b[?2004l\rlogout\r\n"` means the shell exited (`TerminalCard.vue:164`).
- Client -> server: either raw keystroke text, or JSON `{"type":"cmd","cmd":"<text>"}`; resize is JSON `{"type":"resize","cols":N,"rows":N}`, sent right after open (`TerminalCard.vue:150`). Non-JSON frames are treated as `cmd`. [V]
- Dropping the connection makes the server write `exit\r` to the shell (`docker.go:65-69`).

---

## 7. File upload chunking and log streaming

### 7.1 Upload in the 1.5.3 Files module (verified from the shipped bundle)
Bundle: `R:\modules\icewhale_files\main-DmNt7h4-.js` (offsets 2312979-2320000). Findings [V]:
- **The UI uses `POST /v2_1/files/file/uploadV2`** (`s9=\`${Sg}/file/uploadV2\``, `Sg="/v2_1/files"`), a multipart form, header `Authorization: <access_token>` read from `localStorage.access_token`. The older chunked endpoints `GET/POST /file/upload` (`path, relativePath, filename, chunkNumber, totalChunks, chunkSize, currentChunkSize, totalSize, identifier`) exist in the client library but are not called (`R:\work\usage_files.txt:30,63` "hits=0" for the generated wrappers; raw code uses axios directly).
- Form fields per request: `path` (target folder), optional `rename` (empty value when auto-rename wanted), optional `chunkSize` (sent only when different from the 10 MiB default), and one or more `file` parts. Spec adds `modTime` (`postUploadFileV2(path, modTime, file)`).
- Chunk naming: each chunk is a `file` part with filename `"<sanitized relative path>:<chunkIndex+1>/<totalChunks>/<totalFileSize>"`, e.g. `photos/a.jpg:3/12/125829120` (`const A=Math.ceil(size/chunkSize); D.append("file",blob,\`${j}:${P+1}/${A}/${U.size}\`)`). Chunk index is 1-based. `j` is the file name or relative path after control-char sanitation (`Ru()` replaces `\u0000-\u001F`, `\u007F`, zero-width chars and unpaired surrogates with `~`).
- Sizes/limits (constants in the bundle): chunk size `e1 = 10 MiB` default, `JOe = 25 MiB` when the faster direct endpoint below is used; files larger than 1 GiB (`eTe`) are read with FileReader per chunk, smaller ones are sliced directly; files smaller than the chunk size are batched into one request (multiple `file` parts; batch grouping logic with counters `nx=100`, `rx=5e3`, `ox=5e3` per scan step); parallelism `tx=5` concurrent requests; `bv` (initially `XOe=5`) concurrent chunks per file; retry/counter constant `kz=3` (use unclear).
- Small files first: the file list is sorted ascending by size before upload.
- **Direct-to-NAS fast path**: before uploading, the UI GETs `//<hostname>:9527/` (header Authorization) to obtain `{tb_ipv4:[...], port}` (Thunderbolt-bridge addresses), then probes `//<ip[:port]>/v2/health/dependencies` expecting body `OK`; if reachable, uploads to `//<ip>/v2_1/files/file/uploadV2` with 25 MiB chunks. Link-local `169.` addresses are skipped when the page host is not link-local. [V]
- Cancel: axios `CancelToken` per request. After completion the UI inserts the item locally and handles `.tmp` names: the server uploads into `<name>.tmp` and renames at the end (UI looks up `${name}.tmp`). **[I]** server assembles chunks by name/index/total; no explicit upload session id is sent in uploadV2.
- Resumable semantics: not provided by uploadV2 (no GET check). Resume only via the old `GET /file/upload` check. **[I]**
- Response/error: errors are read from `response.data.message`.
Implementation hint (Rust): multipart with `file` part filename built as above; send `Authorization` header; run 5 requests in parallel; 10 MiB chunks.

### 7.2 Container/app log streaming
- 1.5.3 API: **no streaming endpoint**. `GET /v2/app_management/compose/{id}/logs?lines=N` returns a one-shot snapshot `{"data":"<text>"}`; `lines` default 1000, negative means all; implemented with compose `Logs` with `Follow:false` and `Tail:N` (`src/CasaOS-AppManagement/route/v2/compose_app.go:483-511`, `service/compose_app.go:768-789`). [V]
- Legacy v1 container logs: `GetContainerLog` reads all stdout+stderr in one call; its route is commented out (`route/v1.go:70`). [V]
- The service itself notes polling: "FIXME - should use WebSocket or SocketIO instead of HTTP polling" (`service/container.go:80`). [V]
- Therefore the UI/client must **poll** the logs endpoint (e.g. every 1-3 s with `lines`), or use the container terminal WebSocket (6.3) for `docker logs -f` style output. Release 1.7.0 says "container log display improved" (`release-note/1.7.0`); whether that added a streaming endpoint is unknown (gap, closed source).
- System logs: GET `/v1/sys/logs?line=`; health logs GET `/v2/zimaos/health/logs`.
- Event-driven status instead of log streaming: install/pull progress comes from message bus events (section 4.3).

---

## 8. Verified vs inferred summary

Verified from source (key points): ES256 JWT, 3 h access / 7 d refresh with rotation and `iss` values; login/refresh response shapes; raw-token header plus `?token=` fallback; JWKS format and consumers; message bus model, WebSocket and Socket.IO endpoints and room behaviour; event names for casaos/app-management/local-storage/ysk; container terminal protocol; compose logs endpoint is non-streaming; uploadV2 chunk naming and constants; `/v3/file` token URL; ZeroTier proxy mechanics; ttyd/btop port flow; zimaos-schema content; MCP client details; release notes through 1.8.1.

Inferred (need live confirmation, read-only GETs): ZimaOS closed services match the CasaOS UserService code; `/v2/files` = alias of `/v2_1/files`; token behaviour across reboot before 1.8.0; ttyd on :5555 auth; ZimaClient stack; whether JWT is skipped for WS upgrades on ZimaOS 1.5.3; presence of event types for ZVM/backup/files tasks.

## 9. Gaps and suggested follow-ups
1. Spec for `/v3/file` and `/v2/files`; query parameters beyond `token, files, action`.
2. Live `GET /v2/message_bus/event_type` to enumerate ZimaOS sources (needs approval; read-only GET).
3. Closed-source `/v2/zimaos` Remote-access endpoints (1.7+), UPS endpoints (only listed in bundle).
4. ZVM console/VNC transport (not in spec).
5. ttyd auth/handshake on port 5555; confirm ttyd protocol from upstream source.
6. npm specs newer than 1.4.2 for files, zimaos, backup (try `npm view @icewhale/<pkg> versions` for tags beyond those mirrored).
7. ZimaClient tech stack and API usage: only inferable from the installed binary (Windows install dir) if the user permits inspecting it.
8. D-peerdrop details already in `R:\reports\parts\D-peerdrop.md` (not re-read here beyond the reference).
