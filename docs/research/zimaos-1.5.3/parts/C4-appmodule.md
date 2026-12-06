
---

## 7. App store and app grid module (`/modules/icewhale_app/`)

### 7.0 What was fetched and how it was analysed
- Fetched with plain HTTP GET only, static files, from `https://<your-zima-host>/modules/icewhale_app/` into `...\zimadesk-research\modules\icewhale_app\`: `index.html` (1.3 KB), `site.webmanifest`, `app.796ecd9e.js` (1.1 MB), vendor chunk `vendors-node_modules_pnpm_icewhale_casaos-openapi_0_4_17-alpha1-a6ff39e_node_modules_icewhale-9ee026.22163439.js` (3.2 MB), and the 8 lazy chunks listed in the webpack `__webpack_require__.u` map (`app.796ecd9e.js`, function `__webpack_require__.u`): `src_views_Home_vue.730a65ae.js`, `src_views_AppLauncherCheck_vue.c00738be.js`, `src_views_AppDetection_vue.706c9d7b.js`, `src_mixins_app_Business_OpenThirdApp_js-...ca015121.js`, `src_components_AppSetting_AppTipModal_vue-...f6db3586.js`, and 4 vendor chunks (md editor, yaml, core-js shim, vueuse). No CSS chunks exist (styles are inside JS); images/icons referenced by `index.html` were not fetched (not needed). No other URL was requested; no API was called.
- The build is a **development-style webpack bundle with `eval` modules and original source paths**, so original `src/...` files could be unpacked: `modules\icewhale_app\unpack2.js` writes 274 module sources to `modules\icewhale_app\_unpacked2\` (script bodies: `*.vue_vue_type_script*.LOADER.txt`, templates: `*template*.LOADER.txt`).
- Reference source: `...\src\CasaOS-App-UI` (git HEAD `7479d29`, package version `v0.4.5`). **Differences between source and deployed build** (Verified): the source has a `src\socket\index.ts` that sends `token: access_token` in the socket.io handshake and a proactive token refresh timer (`scheduleAccessTokenRefresh`, `refreshPromise`); the deployed bundle has neither (`main.ts` creates `io(wsURL,{transports:['websocket','polling'], path:'/v2/message_bus/socket.io/'})` without auth, and the interceptor uses an `isRefreshing` flag with a pending-request queue). The deployed bundle's `main.ts` module also embeds a dump of the CI build environment (`process.env`, about 100 `GITHUB_*`/`npm_*` variables; the one auth-like variable `NODE_AUTH_TOKEN` is a masked placeholder). Values are not reproduced here.
- Hosting: `__webpack_require__.p = "/modules/icewhale_app/"`; routes (hash router): `/` Home, `/launch` AppLauncherCheck, `/detection` AppDetection (`router__route.ts.txt`). Vue 2.7 + Buefy, vee-validate, vuedraggable, xterm + attach/fit addons, yaml 1.10, vue-socket.io-extended, idb (IndexedDB `casaos`/`app`), `@kangc/v-md-editor` for Markdown tips, `file-saver`.
- Auth is shared with the main UI: same axios instance, `Authorization: <access_token>`, `Language` header from `localStorage.lang` or browser language, 401 -> refresh -> replay (`service__service.js.txt`).

### 7.1 Feature inventory

**App grid (`Home.vue` -> `AppSection`/`AppCard`)**
- Grid data = union of four sources (`AppSection.getList`, polled every 5 s, retried up to 5 times at 2 s, error toast "Failed to load apps, please refresh later."):
  1. `GET /v2/app_management/web/appgrid` (items with `app_type`: `v2app`, `v1app`, `container`, `link`; `status`, `title{en_us}`, `icon`, `hostname`, `port`, `index`, `scheme`, `name`, `store_app_id`);
  2. built-in system tiles `App Store`, `Settings`, `Backup` (`app_type:"system"`);
  3. user link apps from `GET /v1/users/current/custom/link` (`app_type:"LinkApp"`);
  4. micro-app tiles from `GET /v2/mod_management/modules` (only modules with a `ui` block and `show !== false`: `name, entry, title, icon, formality.type -> open_type`; `app_type:"mircoApp"`).
- GPU awareness: `GET /v2/zimaos/gpu` (a box without GPU hides the `icewhale_chat` app), `GET /v2/zimaos/gpu/applications`; apps listed there get `requireGPU`.
- Ordering: `GET/POST /v1/users/current/custom/app_order` body `{data:[names]}`; default order `["App Store","icewhale_files","Backup","zimaos_zvm","icewhale_chat","icewhale_peerdrop","Settings",...]`; drag-to-sort (handle `.handle`, disabled on mobile); non-admin users only see apps already present in the saved order. Every grid item is also cached in IndexedDB `casaos.app` keyed by `name`.
- "New app" tags and tips state kept in the user custom storage (`Business_ShowNewAppTag.js`: `getCustomStorage/setCustomStorage`; keys not enumerated).
- Per-card state while busy: Starting, Stopping, Restarting, Uninstalling, Updating, Rebuilding, Saving ("Executing...", "Uninstalling", "To be rebuilt."), driven by clicks and socket events (7.4).

**Card actions (`AppCard`, admin only for management actions; `showActionButton` = controllable and not system/mircoApp/container and `user.is_admin`)**
- Open (rules in 7.3), Setting (opens the AppPanel in update mode), Start/Stop toggle, Restart, "Check then update", "Export as Compose", Rebuild (for `v1app`: convert legacy container to compose-managed app), Tips (shows markdown tips from `x-casaos.tips`), Uninstall with confirm "Data cannot be recovered after deletion! Continue on to uninstall this application?" and a checkbox mapped to `delete_config_folder`, Delete (for link apps).
- Container-type tiles (`app_type:"container"`, unmanaged docker containers) open the import flow (`importApp`) instead of launching.

**App store (`AppPanel` slide `APP_STORE_PANEL`, `AppStore/*`)**
- Browse: category menu from `GET /v2/app_management/categories` (only categories with `count > 0`), author filter `All | official | by_casaos | community`, recommended list (`composeAppStoreInfoList(undefined, undefined, true)` -> `data.list`), search box (`updateSearchKey`, filtering is done client-side on the loaded `pageList`; Inference from `update-searchKey` emit and absence of a search parameter in the call), list call variants: category+author, author only, category with `recommend=false`, or none (`AppConditionSelector.getStoreList`).
- Store item mapping: `store_app_id -> id`, `category`, `icon`, `tagline`, `title` (both through `ice_i18n` language pick), `thumbnail` or first `screenshot_link`, `architectures`; the list response also carries `installed` (installed ids) used for the Install/Open state; response envelope `data.list` + `data.installed`. UI also publishes `appstore_type` / `appstore_author` message-bus events on filter clicks.
- App detail (`AppDetail`): header, description (markdown), screenshot slider, info table (author, version, ports, architectures...), from `GET /v2/app_management/apps/{id}` (`composeAppStoreInfo`).
- Store sources (`AppStoreSourceManagement`): list `GET /v2/app_management/appstore`, add URL `POST /v2/app_management/appstore?url=` (also `POST /web/sync/appstore?url=`), remove `DELETE /v2/app_management/appstore/{id}`; result notifications were previously socket events `app-store:register-end|error` (commented out in this build; the list is refreshed by polling).
- Install from store (`quickInstall`): `GET /v2/app_management/apps/{id}/compose` (headers `content-type`/`accept: application/yaml`) -> `installComposeApp(yaml, dry_run=false, check_port_conflict=true)` = `POST /v2/app_management/compose?dry_run=false&check_port_conflict=true`. Progress screen `AppInstallLoadingPanel` with `app:install-*` socket events (7.4). Before installing, the panel reads `GET /v1/sys/hardware` (`hardwareInfo`) and computes minimum memory from `deploy.resources.reservations.memory` of services to warn about low RAM; service image tags can be listed (`ComposeConfig.fetchServiceStableVersion` -> `GET /v2/app_management/apps/{id}/stable/{serviceName}`).
- Install location: `container.getInstallationLocation` (legacy `GET /v1/container/info`) exists in the service layer; **not called** in this build.

**Install with custom compose / custom app (`AppSection.showAppSettingPanel(storeId, mode)`, `ComposeConfig`, `ImportPanel`, `forms/*`)**
- "Add a Containerized Application APP" opens `AppPanel` in install mode with an empty `settingData` (`mode==="custom"`). Wizard step 2 form (`ComposeConfig`): App Name, Icon URL (`IconInput`, derive icon from image `getIconFromImage`), Docker Image + Tag (stable tag lookup), Container Name, Network (list from `GET /v1/container/networks`, bridge/host/custom), Ports (host/container/protocol), Volumes (host path picker `FilePanel`, container path), Environment variables, Container Command, Devices, Capabilities (`cap-add`), Privileged, Restart Policy, CPU Shares (Low/Medium/High), Memory Limit (validated against `hardwareInfo.mem`), GPU manager (`GpuManager`), plus `CreatePanel` to create folders/files while choosing a path.
- Import (`ImportPanel`): drop or pick a Docker Compose file, or paste YAML; client-side validation: the top-level `name` must be a key under `services` (error text "Please select a service name in the "services" and add it as the value of the top-level attribute "name"..."); the YAML is edited through the form and re-serialized (`outputConfigDataCommands`, `addTitleToYaml`), keeping `x-casaos` metadata. A docker-run command conversion (`POST /v2/app_management/convert?type=appfile`) exists in the generated client but is not called by the UI (Verified by call-site scan of `_unpacked2`).
- Submit: `POST /v2/app_management/compose?dry_run=false&check_port_conflict=true` with `application/yaml`. On non-200 the YAML stays in the editor (`dockerComposeConfig`).
- "Export ComposeFile" button saves the current YAML via `file-saver` as `<title>.yml` (file name from `x-casaos.title`).

**App settings editing (`state:"update"`)**
- `GET /v2/app_management/compose/{id}` (YAML) loads the current compose; edit; `PUT /v2/app_management/compose/{id}?dry_run=false&check_port_conflict=true` (`applyComposeAppSettings`) re-creates the app; socket events `app:apply-changes-*` update the card. `AppTipModal` shows markdown `x-casaos.tips.custom|before_install` and calls the same apply endpoint for confirmation.
- Legacy apps (`v1app`, `container`): `GET /v1/container/{id}` loads settings, `PUT /v1/container/{id}` applies (`AppHost.vue` uses `$api.container.update`), `POST /v1/container` installs (used by `appClone`).

**Start / stop / restart / uninstall / update / rebuild**
- v2 apps: `PUT /v2/app_management/compose/{id}/status` body `"start" | "stop" | "restart"` (`setComposeAppStatus`).
- v1 apps: `PUT /v1/container/{id}/state` with `start|stop|restart`.
- Uninstall: `DELETE /v2/app_management/compose/{id}?delete_config_folder=<bool>` (v2) or `DELETE /v1/container/{id}` body `{delete_config_folder}` (v1).
- Update ("Check then update"): `PATCH /v2/app_management/compose/{id}` (no body; optional `force`); the answer message decides the toast: contains "up to date" -> latest-version toast, contains "asynchronously" -> updating toast, else the raw message. Actual progress comes as `app:update-begin|end`, `docker:image:pull-end|error`.
- Rebuild (v1app -> v2): `GET /v1/container/{id}/compose` (export as compose, `exportAsCompose`), install as v2, then archive the old container with `PUT /v1/container/archive/{id}`.
- Health/launch wait: see 7.3.

**Logs and terminal/exec (`AppTerminalPanel`, `LogsCard`, `TerminalCard`)**
- Panel opens from the settings panel when the app is running (`showTerminalButton`: update mode, `runningStatus == "running"`, `isCasa`). It first calls `GET /v2/app_management/compose/{id}/containers` -> `data.containers[<service>].ID` and `data.main`.
- Logs tab: `GET /v2/app_management/compose/{appName}/logs?lines=200`, refreshed every 5 s.
- Terminal tab (container exec): WebSocket `ws(s)://<host>/v1/container/<containerId>/terminal?token=<access_token>`, xterm.js with AttachAddon; resize messages are JSON text `{"type":"resize","cols":N,"rows":M}`; the session ends when the server sends the string `\r\nlogout\r\n`.
- Host SSH terminal mode of the same `TerminalCard`: form (user, password, port) -> `POST /v1/sys/ssh-login {username,password,port}` as credential check, then WebSocket `/v1/sys/wsssh?username=&password=&port=&token=`.

**Open web UI URL rules** (`Business_OpenThirdApp.js`, `useOpenApp.js`, `AppCard.openApp`; Verified)
- `app_type:"system"`: App Store opens the store panel in place; Settings -> message bus `mircoapp_communicate {action:"open", name:"icewhale_settings"}`; Backup -> same with `icewhale_backup`.
- `app_type:"mircoApp"`: if `open_type` (from `formality.type`, lower-cased) is `newtab` -> `window.open('/modules/<name>', '_blank')`; otherwise message bus `mircoapp_communicate {action:"open", name}` (main UI mounts the module).
- `app_type:"LinkApp"` -> `window.open(item.hostname, '_blank')` (hostname field holds the full URL for link apps).
- Compose apps: URL = `${scheme||'http'}://${hostname||<current page hostname>}${port?':'+port:''}${index||''}`, opened in a new tab through the trick `window.open('javascript:window.name;', '<script>location.replace("<url>")</script>')` (avoids `window.opener` and referrer). If `hostname`, `port` and `index` are all empty nothing is opened.
- Port comes from `store_info.port_map` (`store_info.hostname`, `scheme`, `index` come from compose `x-casaos`); `hostname` empty means "the host the UI was loaded from".
- Launch gate for compose apps: `x-casaos.tips.custom|before_install` present -> the markdown tip modal first (first open only, tracked in sessionStorage by app name); then a new tab `#/launch?appDetailData=<json>` (`AppLauncherCheck`) that calls `PUT .../compose/{name}/status "start"`, then polls `GET /v2/app_management/compose/{name}/healthcheck` every 10 s up to 6 checks (200 = healthy) and opens the app; after 6 failures shows the reject state.
- GPU apps (`requireGPU`): opened through `#/detection?name=...` (`AppDetection`): if another GPU app is running, asks to switch ("Detected performance conflict", "Insufficient performance to run simultaneously"): stops the running one with `PUT /v2/zimaos/gpu/applications/{name} {status:"stop"}`, starts the new one with `{status:"start"}`, polls `GET /v2/zimaos/gpu/applications` every 2 s up to 30 times until exactly this app is `running`, then opens it.
- Open from the store detail (`useOpenAppInStore`): `GET /v2/app_management/compose/{id}`; if status does not contain `running` start it, then launch gate; else open.

**Third-party app import (non-store apps)**
- Compose YAML import (above), external link apps (`ExternalLinkPanel`: name, URL `hostname`, icon; `GET /v1/sys/proxy?url=` fetches the page to extract title/icon (inference from `getProxyRequestContent` use), saved as a whole list with `POST /v1/users/current/custom/link` body = JSON string of the array, duplicate names rejected "The name already exists"), unmanaged containers imported through the `container` tile, legacy v1 apps with Rebuild, plus custom store sources (7.1 above).

### 7.2 Endpoint catalogue (Method | Path | Used by) - deployed build, calls found in `_unpacked2`

Generated v2 clients (`this.$openAPI.*`, bases `/v2/app_management`, `/v2/mod_management`, `/v2_1/files`, `/v2/file`, `/v2/folder`, `/v2/local_storage`, `/v2/zimaos`):

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/app_management/web/appgrid` | AppSection.getList (every 5 s) |
| GET | `/v2/mod_management/modules` | AppSection.getModuleUIEntries |
| GET | `/v2/zimaos/gpu` | AppSection.checkGpu |
| GET | `/v2/zimaos/gpu/applications` | AppSection.getGpuAppList, AppDetection |
| PUT | `/v2/zimaos/gpu/applications/{store_app_id}` body `{status:start|stop}` | AppDetection |
| GET | `/v2/app_management/appstore` | AppStoreSourceManagement |
| POST | `/v2/app_management/appstore?url=` | AppStoreSourceManagement |
| POST | `/v2/app_management/web/sync/appstore?url=` | AppStoreSourceManagement |
| DELETE | `/v2/app_management/appstore/{id}` | AppStoreSourceManagement |
| GET | `/v2/app_management/categories` | AppConditionSelector, AppPanel |
| GET | `/v2/app_management/apps?category=&author_type=&recommend=` | AppConditionSelector, AppPanel (recommended) |
| GET | `/v2/app_management/apps/{id}` | AppPanel.showAppDetial |
| GET | `/v2/app_management/apps/{id}/compose` (JSON, or YAML by header) | AppPanel (settings preview and quick install) |
| GET | `/v2/app_management/apps/{id}/stable/{serviceName}` | ComposeConfig.fetchServiceStableVersion |
| POST | `/v2/app_management/compose?dry_run=&check_port_conflict=` (`application/yaml`) | AppPanel, AppCard (clone) |
| GET | `/v2/app_management/compose/{id}` (JSON or YAML) | AppSection.showConfigPanel, AppCard, OpenThirdApp, useOpenAppInStore |
| PUT | `/v2/app_management/compose/{id}?dry_run=&check_port_conflict=` (`application/yaml`) | AppPanel, AppTipModal |
| PUT | `/v2/app_management/compose/{id}/status` body `"start"|"stop"|"restart"` | AppCard, AppLauncherCheck, OpenThirdApp |
| DELETE | `/v2/app_management/compose/{id}?delete_config_folder=` | AppCard.uninstallApp |
| PATCH | `/v2/app_management/compose/{id}?force=` | AppCard.checkAppVersion |
| GET | `/v2/app_management/compose/{id}/containers` | AppPanel.showTerminalPanel |
| GET | `/v2/app_management/compose/{id}/logs?lines=200` | AppTerminalPanel.getLogs |
| GET | `/v2/app_management/compose/{id}/healthcheck` | AppLauncherCheck.healthCheck |
| GET | `/v2_1/files/pin` | FilePanel (path picker) |
| GET | `/v2/file?path=...` (files list, `FileApi.getFiles`, base `/v2`) | FilePanel |
| POST | `/v2/file`, POST `/v2/folder` | CreatePanel (new file, new folder) |
| GET | `/v2/local_storage/storages` | FilePanel (`getAllStorages`) |

Legacy v1 raw calls (`this.$api.*`, `/v1` is prepended automatically by `testVisionNum` unless the path starts with `/v2` or `http`):

| Method | Path | Used by |
|---|---|---|
| GET | `/v1/container/networks` | AppSection (before opening any app panel) |
| GET | `/v1/container/{id}` | AppSection.showContainerPanel |
| GET | `/v1/container/{id}/state` | AppLauncherCheck.getContainerState |
| PUT | `/v1/container/{id}/state` body `{state:"start|stop|restart"}` (Verified in `service__container.js.txt` `updateState`) | AppCard (v1app) |
| POST | `/v1/container` | AppCard.appClone |
| PUT | `/v1/container/{id}` | AppHost |
| DELETE | `/v1/container/{id}` body `{delete_config_folder}` | AppCard.uninstallApp (v1) |
| GET | `/v1/container/{id}/compose` | AppCard.exportAsCompose (rebuild/export) |
| PUT | `/v1/container/archive/{id}` | AppCard (rebuild) |
| WS | `/v1/container/{containerId}/terminal?token=` | TerminalCard (exec) |
| GET | `/v1/apps/{id}` | AppCard.appClone (`apps.getAppInfo`) |
| GET | `/v1/sys/hardware` | AppPanel (`hardwareInfo`, memory check) |
| GET | `/v1/sys/utilization` | Home view |
| GET | `/v1/sys/proxy?url=` | ExternalLinkPanel |
| POST | `/v1/sys/ssh-login` | TerminalCard.checkLogin |
| WS | `/v1/sys/wsssh?username=&password=&port=&token=` | TerminalCard |
| GET | `/v1/users/current` | AppSection.getUserInfo (`is_admin`, `rss`, ...) |
| GET/POST | `/v1/users/current/custom/{key}` (`app_order`, `link`, new-app/tips keys) | AppSection, Business_LinkApp, Business_ShowNewAppTag, ExternalLinkPanel |
| PUT | `/v1/users/current/image/{key}` | mixins/mixin.js (wallpaper; inherited from the older UI, likely dead in this module) |
| POST | `/v1/users/refresh` body `{refresh_token}` | axios 401 interceptor (token itself is created by the main UI login; this module never logs in) |
| POST | `/v2/message_bus/event/casaos-ui/{eventName}` | `events/index.js` (UI telemetry/message bus publish: `apps_open`, `apps_restart`, `apps_stop`, `apps_checkupdate`, `apps_setting`, `apps_uninstall`, `appsexsiting_open`, `apps_custominstall`, `terminallogs_connect`, `mircoapp_communicate`) |
| DELETE | `/v1/batch`, `DELETE /v1/samba/shares/{id}` | mixins/mixin.js (legacy file-manager helpers, likely dead) |

Service-layer methods that exist in the deployed code but were **not found in any call site** (Verified by scan, do not implement): `/v1/apps` list, `/v1/container` list/logs/usage/info, `/v1/sys/{cpu,disk,mem,network,logs,debug,version,socket-port,state,update,stop,apps-state}`, `/v1/users/{name,status,...}` except those above, `/v1/folder/*`, `/v1/storage`, `/v1/disks`, `/v2/local_storage/{mount,merge}`.

### 7.3 Behaviors to reproduce (summary)
1. Build the grid as the union of appgrid + 3 system tiles + link apps + module tiles; poll every 5 s; keep user order in `app_order`.
2. Distinguish `v2app` (compose, full management), `v1app` (legacy, "Rebuild" offered), `container` (unmanaged, import), `LinkApp`, `system`, `mircoApp`.
3. Store browse = categories (count>0) x author type x recommend, search client-side; install = fetch YAML, POST YAML, wait for socket events.
4. Settings = GET YAML, edit, PUT YAML.
5. Launch = tips gate, start, healthcheck x6 every 10 s, open `scheme://host:port/index`.

### 7.4 Realtime in the module (Verified, `components__Apps__AppCard...LOADER.txt`, `AppPanel...LOADER.txt`, `App.vue...LOADER.txt`, `main.ts.txt`)
- Socket: `io(<ws origin>, {transports:['websocket','polling'], path:'/v2/message_bus/socket.io/'})`; no `room:join` in this module (the main UI joins rooms). The deployed bundle sends no token; the reference source sends `token` in the handshake (7.0).
- Events and `Properties` keys used (all strings): `app:install-begin` (`app:name`), `app:install-progress` (`app:name`, `app:progress`, `docker:container:id`, `message`), `app:install-end`, `app:install-error` (`app:name`, `message`), `app:start-begin|end|error`, `app:stop-end|error`, `app:restart-end|error`, `app:apply-changes-begin|end|error` (`app:name`, `message`), `app:update-begin|end` (`app:name`, `docker:image:updated`), `docker:image:pull-end|error` (`app:name`, `message`), `app:uninstall-error`, `casaos-ui:topbar:dashboardsetting_language` (`casaos_lang`). The card whose `item.name === Properties["app:name"]` reacts. Store-source events `app-store:register-end|error` are commented out.
- Publishing: `POST /v2/message_bus/event/casaos-ui/<name>` with event properties; main-UI cross-talk `mircoapp_communicate {action: open|close|mount|login|destroy, name, routerPath?}` (enum `MIRCO_APP_ACTION_ENUM` in `const__index.js.txt`).

### 7.5 Open items specific to this module
- Body key names of the new-app tag keys in user custom storage were not re-read. (`PUT /v1/container/{id}/state` body is `{state}`; the v2 helper `updateStateV2` would send `{status}` but is not used, the OpenAPI client `setComposeAppStatus` is used instead.)
- The store search implementation (client-side vs server) is inferred; `GET /apps` has no `q` parameter in the deployed client (the newer generated variant in the main bundle adds `sort`, `page`, `limit`; the module's generated client has only `category`, `author_type`, `recommend`).
- Behavior of wujie embedding (shared storage, `postMessage` bridge) lives in the main bundle's `AppStorePanel`, not in this module.

