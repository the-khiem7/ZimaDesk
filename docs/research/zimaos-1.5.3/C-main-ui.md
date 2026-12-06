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




### Operations by service base (all 293 records, de-duplicated to 252 rows)

#### /v2/installer  (9 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/installer/background` | not called (generated only) - getBackground |
| GET | `/v2/installer/beta-subscription` | **UI**: JoinBeta |
| PUT | `/v2/installer/beta-subscription` | **UI**: JoinBeta |
| POST | `/v2/installer/install` | **UI**: UpdateFooter |
| GET | `/v2/installer/release/current` | **UI**: UpdateResult |
| GET | `/v2/installer/release/latest` | **UI**: Update, UpdateWall |
| PUT | `/v2/installer/reset` | **UI**: UpdateFailureWall |
| GET | `/v2/installer/status` | **UI**: UpdateWall,  |
| GET | `/v2/installer/web/notice` | **UI**: ZexNConfigProvider |

#### /v2/zimaos  (27 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/zimaos/device/image` | not called (generated only) - getDeviceImage |
| GET | `/v2/zimaos/device/info` | **UI**: Login, Section1, ZexNConfigProvider |
| PUT | `/v2/zimaos/device/info` | **UI**: General |
| GET | `/v2/zimaos/dlna` | **UI**: DLNA |
| PUT | `/v2/zimaos/dlna` | **UI**: DLNA |
| GET | `/v2/zimaos/dlna/config` | **UI**: DLNA |
| PUT | `/v2/zimaos/dlna/config` | **UI**: DLNA |
| GET | `/v2/zimaos/gpu` | not called (generated only) - getGPUList |
| GET | `/v2/zimaos/gpu/applications` | not called (generated only) - getGPUApplications |
| PUT | `/v2/zimaos/gpu/applications/{store_app_id}` | not called (generated only) - setGPUApplicationsStatus |
| GET | `/v2/zimaos/gpu/status` | **UI**: Home |
| GET | `/v2/zimaos/network/interfaces` | **UI**: Network |
| GET | `/v2/zimaos/network/settings` | **UI**: Network |
| PUT | `/v2/zimaos/network/settings` | **UI**: Network |
| GET | `/v2/zimaos/scheduledoff` | **UI**: ZexNConfigProvider |
| PUT | `/v2/zimaos/scheduledoff` | **UI**: ScheduledContent |
| PUT | `/v2/zimaos/seventh` | not called (generated only) - setSeventhLight |
| GET | `/v2/zimaos/ssh` | **UI**: SSHAccess |
| PUT | `/v2/zimaos/ssh` | **UI**: SSHAccess |
| POST | `/v2/zimaos/system/restore` | **UI**: FactoryReset |
| POST | `/v2/zimaos/tty/btop` | **UI**: Cpu, Network |
| GET | `/v2/zimaos/ups/config` | **UI**: General |
| PUT | `/v2/zimaos/ups/config` | **UI**: General, UPS |
| GET | `/v2/zimaos/ups/devices` | **UI**: General |
| GET | `/v2/zimaos/ups/status` | **UI**: General |
| GET | `/v2/zimaos/zt/info` | **UI**: Network, Section2 |
| PUT | `/v2/zimaos/zt/status` | **UI**: Network |

#### /v2/local_storage  (18 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/local_storage/disk` | **UI**: NewDiskGuide, PickRaidDisk, PickSingleUseDisk, PickWay, StorageDisk, StorageSystemDisk |
| GET | `/v2/local_storage/disk/info` | not called (generated only) - getDiskInfo |
| GET | `/v2/local_storage/disk/sleep` | **UI**: ZexNConfigProvider |
| PUT | `/v2/local_storage/disk/sleep` | **UI**: General |
| GET | `/v2/local_storage/disk/sleep/status` | not called (generated only) - getDiskStandbyStatus |
| DELETE | `/v2/local_storage/mount` | not called (generated only) - umount |
| GET | `/v2/local_storage/mount` | not called (generated only) - getMounts |
| POST | `/v2/local_storage/mount` | not called (generated only) - mount |
| PUT | `/v2/local_storage/mount` | not called (generated only) - updateMount |
| DELETE | `/v2/local_storage/raid` | **UI**: StorageRaid |
| GET | `/v2/local_storage/raid` | **UI**: ConfirmInfo, NewDiskGuide, StorageSystemDisk |
| POST | `/v2/local_storage/raid` | **UI**: ConfirmInfo |
| PUT | `/v2/local_storage/raid` | **UI**: ConfirmInfo, PickRaidDisk |
| DELETE | `/v2/local_storage/storage` | **UI**: Storage, StorageDisk |
| GET | `/v2/local_storage/storage` | **UI**: ConfirmInfo, NewDiskGuide, StorageSystemDisk |
| POST | `/v2/local_storage/storage` | **UI**: ConfirmInfo, FormatDisk, NewDiskGuide, PickSingleUseDisk |
| GET | `/v2/local_storage/storage/stats` | not called (generated only) - getStorageStats |
| GET | `/v2/local_storage/storages` | **UI**: Applications, MigrationDialog, PathPicker, SubAccountDialog, Wallpaper |

#### /v1/gateway  (6 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v1/gateway/port` | **UI**: ZexNConfigProvider |
| PUT | `/v1/gateway/port` | **UI**: General |
| GET | `/v1/gateway/ssl` | **UI**: HttpsConfig |
| POST | `/v1/gateway/ssl` | **UI**: HttpsConfig |
| PUT | `/v1/gateway/ssl` | **UI**: HttpsConfig |
| GET | `/v1/gateway/ssl/ca` | **UI**: HttpsConfig |

#### /v2/app_management  (34 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/app_management/apps` | not called (generated only) - composeAppStoreInfoList |
| GET | `/v2/app_management/apps/{id}` | not called (generated only) - composeAppStoreInfo |
| GET | `/v2/app_management/apps/{id}/compose` | not called (generated only) - composeApp |
| GET | `/v2/app_management/apps/{id}/stable` | not called (generated only) - composeAppMainStableTag |
| GET | `/v2/app_management/apps/{id}/stable/{serviceName}` | not called (generated only) - composeAppServiceStableTag |
| GET | `/v2/app_management/apps/upgradable` | **UI**: Update, ZexNConfigProvider |
| GET | `/v2/app_management/appstore` | not called (generated only) - appStoreList |
| POST | `/v2/app_management/appstore` | not called (generated only) - registerAppStore |
| DELETE | `/v2/app_management/appstore/{id}` | not called (generated only) - unregisterAppStore |
| GET | `/v2/app_management/categories` | not called (generated only) - categoryList |
| GET | `/v2/app_management/compose` | not called (generated only) - myComposeAppList |
| POST | `/v2/app_management/compose` | not called (generated only) - installComposeApp |
| DELETE | `/v2/app_management/compose/{id}` | not called (generated only) - uninstallComposeApp |
| GET | `/v2/app_management/compose/{id}` | not called (generated only) - myComposeApp |
| PATCH | `/v2/app_management/compose/{id}` | **UI**: Update |
| PUT | `/v2/app_management/compose/{id}` | not called (generated only) - applyComposeAppSettings |
| GET | `/v2/app_management/compose/{id}/containers` | not called (generated only) - composeAppContainers |
| GET | `/v2/app_management/compose/{id}/healthcheck` | not called (generated only) - checkComposeAppHealthByID |
| GET | `/v2/app_management/compose/{id}/logs` | not called (generated only) - composeAppLogs |
| PUT | `/v2/app_management/compose/{id}/status` | not called (generated only) - setComposeAppStatus |
| PATCH | `/v2/app_management/container/{id}` | not called (generated only) - recreateContainerByID |
| GET | `/v2/app_management/container/{id}/healthcheck` | not called (generated only) - checkContainerHealthByID |
| POST | `/v2/app_management/convert` | not called (generated only) - convert |
| GET | `/v2/app_management/global` | not called (generated only) - getGlobalSettings |
| DELETE | `/v2/app_management/global/{key}` | not called (generated only) - deleteGlobalSetting |
| GET | `/v2/app_management/global/{key}` | not called (generated only) - getGlobalSetting |
| PUT | `/v2/app_management/global/{key}` | not called (generated only) - updateGlobalSetting |
| POST | `/v2/app_management/image` | not called (generated only) - pullImages |
| GET | `/v2/app_management/info` | not called (generated only) - info |
| GET | `/v2/app_management/system/df` | **UI**: Applications |
| POST | `/v2/app_management/system/prune` | **UI**: Applications |
| GET | `/v2/app_management/web/appgrid` | not called (generated only) - getAppGrid |
| POST | `/v2/app_management/web/compose/path` | not called (generated only) - checkPathListIsUsedByComposeApp |
| POST | `/v2/app_management/web/sync/appstore` | not called (generated only) - registerAppStoreSync |

#### /v1/users  (20 unique operations)

| Method | Path | Used by |
|---|---|---|
| DELETE | `/v1/users/` | not called (generated only) - deleteAllUser |
| DELETE | `/v1/users/{id}` | not called (generated only) - deleteUserById |
| GET | `/v1/users/{username}` | not called (generated only) - getUserInfo |
| GET | `/v1/users/avatar` | **URL only**: ?token= in img src |
| PUT | `/v1/users/avatar` | **UI**: ChangeAvatar |
| GET | `/v1/users/current` | not called (generated only) - getCurrentUser |
| PUT | `/v1/users/current` | not called (generated only) - updateCurrentUser |
| DELETE | `/v1/users/current/custom/{key}` | not called (generated only) - deleteUserCustomConf |
| GET | `/v1/users/current/custom/{key}` | **UI**: Settings, ZexNConfigProvider,  |
| POST | `/v1/users/current/custom/{key}` | **UI**: ChangeWallpaper, Section2, Settings, ZexNConfigProvider |
| DELETE | `/v1/users/current/image` | not called (generated only) - deleteCurrentUserImage |
| POST | `/v1/users/current/image/{key}` | **UI**: ChangeWallpaper |
| PUT | `/v1/users/current/image/{key}` | not called (generated only) - updateCurrentUserImage |
| PUT | `/v1/users/current/password` | **UI**: ChangePassword |
| GET | `/v1/users/image` | not called (generated only) - getUserImage |
| POST | `/v1/users/login` | **UI**: Login, ZexNConfigProvider |
| GET | `/v1/users/name` | **UI**: App |
| POST | `/v1/users/refresh` | **raw axios**, 401 interceptor (main chunk), not a generated-client call |
| POST | `/v1/users/register` | **UI**: Section2 |
| GET | `/v1/users/status` | **UI**: Blocking, CloseButton, UpdateWall,  |

#### /v1  (11 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v1/other/search` | not called (generated only) - search |
| GET | `/v1/port` | not called (generated only) - getPort |
| PUT | `/v1/port/state/{port}` | not called (generated only) - setPortState |
| GET | `/v1/sys/entry` | not called (generated only) - getSystemEntry |
| GET | `/v1/sys/hardware` | not called (generated only) - getHardware |
| POST | `/v1/sys/license` | **UI**: Home |
| GET | `/v1/sys/proxy` | **URL only**: ?token=&url= (news feed, Footer) |
| PUT | `/v1/sys/state/{state}` | **UI**: CloseButton |
| POST | `/v1/sys/stop` | not called (generated only) - stopSystem |
| GET | `/v1/sys/utilization` | **UI**: WidgetsContainer |
| GET | `/v1/zt/{url}` | not called (generated only) - zerotierProxy |

#### /v2/users  (6 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/users/check-init` | **UI**: Wallpaper |
| DELETE | `/v2/users/samba/user` | **UI**: SubAccountDeleteDialog |
| GET | `/v2/users/samba/user` | **UI**: Account |
| POST | `/v2/users/samba/user` | **UI**: SubAccountDialog |
| PUT | `/v2/users/samba/user` | **UI**: SubAccountDialog |
| POST | `/v2/users/verify-password` | not called (generated only) - verifyPassword |

#### /v2_1/files  (83 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2_1/files/cloud` | not called (generated only) - getCloudList |
| DELETE | `/v2_1/files/cloud/{name}` | not called (generated only) - deleteCloud |
| GET | `/v2_1/files/connect` | not called (generated only) - getConnectList |
| POST | `/v2_1/files/connect` | **UI**: LanAddDialog |
| DELETE | `/v2_1/files/connect/{id}` | not called (generated only) - deleteConnect |
| GET | `/v2_1/files/driver` | **UI**: Wallpaper |
| DELETE | `/v2_1/files/file` | not called (generated only) - deleteFiles |
| GET | `/v2_1/files/file` | **UI**: ImportSelector, NetPickedView, PathPicker, ZimaPickStorageDialog |
| POST | `/v2_1/files/file` | not called (generated only) - postCreateFile |
| PUT | `/v2_1/files/file` | not called (generated only) - putFile |
| GET | `/v2_1/files/file/compression` | not called (generated only) - getCompression |
| POST | `/v2_1/files/file/compression` | not called (generated only) - postDecompress |
| GET | `/v2_1/files/file/download` | not called (generated only) - getFileDownload |
| DELETE | `/v2_1/files/file/history` | not called (generated only) - deleteAllHistory |
| GET | `/v2_1/files/file/history` | not called (generated only) - getFileHistory |
| POST | `/v2_1/files/file/history` | not called (generated only) - postFileHistory |
| DELETE | `/v2_1/files/file/history/{id}` | not called (generated only) - deleteHistory |
| GET | `/v2_1/files/file/online` | not called (generated only) - getFilesOnline |
| GET | `/v2_1/files/file/search` | **UI**: Search |
| PUT | `/v2_1/files/file/search` | **UI**: Search |
| POST | `/v2_1/files/file/stats` | **UI**: Wallpaper |
| DELETE | `/v2_1/files/file/storage` | not called (generated only) - deleteStorage |
| POST | `/v2_1/files/file/storage/predelete` | **UI**: StorageDisk, StorageRaid |
| DELETE | `/v2_1/files/file/trash` | not called (generated only) - moveFilesToTrash |
| GET | `/v2_1/files/file/upload` | not called (generated only) - checkUploadChunk |
| POST | `/v2_1/files/file/upload` | not called (generated only) - postUploadFile |
| GET | `/v2_1/files/file/upload_info` | not called (generated only) - getUploadInfo |
| POST | `/v2_1/files/file/uploadV2` | not called (generated only) - postUploadFileV2 |
| POST | `/v2_1/files/file/video/generate/image` | not called (generated only) - postVideoThumbnail |
| GET | `/v2_1/files/filedrop/peers` | not called (generated only) - getFiledropPeers |
| GET | `/v2_1/files/filedrop/ws` | not called (generated only) - fileWSServer |
| DELETE | `/v2_1/files/folder` | not called (generated only) - deleteFolder |
| GET | `/v2_1/files/folder` | **UI**: PathPicker |
| POST | `/v2_1/files/folder` | **UI**: ZimaPickStorageDialog |
| PUT | `/v2_1/files/folder` | not called (generated only) - putFolderName |
| GET | `/v2_1/files/health/dependencies` | not called (generated only) - getHealthServices |
| POST | `/v2_1/files/mediainfo` | **UI**: ZimaStoragePickedView |
| GET | `/v2_1/files/migration/err` | not called (generated only) - getMigrationErrorInfo |
| GET | `/v2_1/files/migration/info` | **UI**: Applications |
| POST | `/v2_1/files/migration/reset` | **UI**: MigrationItem |
| GET | `/v2_1/files/migration/size/{type}` | **UI**: Applications |
| POST | `/v2_1/files/migration/start` | **UI**: MigrationDialog |
| GET | `/v2_1/files/migration/state` | **UI**:  |
| DELETE | `/v2_1/files/pin` | not called (generated only) - deletePin |
| GET | `/v2_1/files/pin` | **UI**: PathPicker, Wallpaper |
| POST | `/v2_1/files/pin` | not called (generated only) - postPin |
| PUT | `/v2_1/files/pin` | not called (generated only) - putPin |
| GET | `/v2_1/files/recover/{type}/` | not called (generated only) - getRecoverCallback |
| DELETE | `/v2_1/files/share` | not called (generated only) - deleteShareByPath |
| GET | `/v2_1/files/share` | **UI**: SubAccountDialog |
| POST | `/v2_1/files/share` | not called (generated only) - createShare |
| PUT | `/v2_1/files/share` | not called (generated only) - modifyShare |
| DELETE | `/v2_1/files/share/{id}` | not called (generated only) - deleteShare |
| GET | `/v2_1/files/share/list` | not called (generated only) - getShareList |
| GET | `/v2_1/files/share/samba` | **UI**: Samba |
| PUT | `/v2_1/files/share/samba` | **UI**: Samba |
| GET | `/v2_1/files/share/samba/features` | **UI**: Samba |
| PUT | `/v2_1/files/share/samba/features` | **UI**: Samba |
| POST | `/v2_1/files/task` | not called (generated only) - postOperateTask |
| DELETE | `/v2_1/files/task/{id}` | not called (generated only) - deleteOperateTask |
| PUT | `/v2_1/files/task/{id}` | not called (generated only) - putOperateTask |
| POST | `/v2_1/files/task/copy` | not called (generated only) - copyFileOrFolder |
| POST | `/v2_1/files/task/cut` | not called (generated only) - cutFileOrFolder |
| POST | `/v2_1/files/task/decompress` | not called (generated only) - decompressFile |
| POST | `/v2_1/files/task/duplicate` | not called (generated only) - duplicateFileOrFolder |
| POST | `/v2_1/files/task/import` | not called (generated only) - importFileOrFolder |
| POST | `/v2_1/files/task/migrate` | not called (generated only) - migrateFileOrFolder |
| POST | `/v2_1/files/task/retry` | not called (generated only) - retryTask |
| DELETE | `/v2_1/files/tasks` | not called (generated only) - cancelAndHideTask |
| GET | `/v2_1/files/tasks` | not called (generated only) - getTaskList |
| GET | `/v2_1/files/thumbnail` | not called (generated only) - getThumbnail |
| GET | `/v2_1/files/torrent` | not called (generated only) - getShares |
| POST | `/v2_1/files/torrent` | not called (generated only) - startShare |
| GET | `/v2_1/files/torrent/{info_hash}` | not called (generated only) - getShare |
| PUT | `/v2_1/files/torrent/{info_hash}` | not called (generated only) - stopShare |
| POST | `/v2_1/files/torrent/precreate` | not called (generated only) - prepareShare |
| DELETE | `/v2_1/files/trash` | not called (generated only) - deleteTrashFile |
| GET | `/v2_1/files/trash` | not called (generated only) - getTrashFileList |
| POST | `/v2_1/files/trash` | not called (generated only) - restoreTrashFile |
| POST | `/v2_1/files/trash/empty` | **UI**: Storage |
| GET | `/v2_1/files/trash/stats` | **UI**: StorageSystemDisk |
| GET | `/v2_1/files/web/connect_cloud` | **UI**: Wallpaper |
| POST | `/v2_1/files/web/path/check` | not called (generated only) - checkPathIsByUsed |

#### /v2/message_bus  (18 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/message_bus/action_type` | not called (generated only) - getActionTypes |
| POST | `/v2/message_bus/action_type` | not called (generated only) - registerActionTypes |
| GET | `/v2/message_bus/action_type/{source_id}` | not called (generated only) - getActionTypesBySourceID |
| GET | `/v2/message_bus/action_type/{source_id}/{name}` | not called (generated only) - getActionType |
| GET | `/v2/message_bus/action/{source_id}` | not called (generated only) - subscribeActionWS |
| POST | `/v2/message_bus/action/{source_id}/{name}` | not called (generated only) - triggerAction |
| GET | `/v2/message_bus/event_type` | not called (generated only) - getEventTypes |
| POST | `/v2/message_bus/event_type` | not called (generated only) - registerEventTypes |
| GET | `/v2/message_bus/event_type/{source_id}` | not called (generated only) - getEventTypesBySourceID |
| GET | `/v2/message_bus/event_type/{source_id}/{name}` | not called (generated only) - getEventType |
| GET | `/v2/message_bus/event/{source_id}` | not called (generated only) - subscribeEventWS |
| POST | `/v2/message_bus/event/{source_id}/{name}` | not called (generated only) - publishEvent |
| GET | `/v2/message_bus/socket.io` | **socket.io transport** (main chunk) |
| POST | `/v2/message_bus/socket.io` | **socket.io transport** |
| GET | `/v2/message_bus/socket.io/` | **socket.io transport** |
| POST | `/v2/message_bus/socket.io/` | **socket.io transport** |
| GET | `/v2/message_bus/ysk` | **UI**: YouShouldKnowContainer |
| DELETE | `/v2/message_bus/ysk/{id}` | **UI**: YouShouldKnowCard |

#### /v1/container  (8 unique operations)

| Method | Path | Used by |
|---|---|---|
| DELETE | `/v1/container/{id}` | not called (generated only) - uninstallContainerByID |
| GET | `/v1/container/{id}` | not called (generated only) - containerUpdateInfo |
| PUT | `/v1/container/{id}` | not called (generated only) - updateContainerByID |
| GET | `/v1/container/{id}/compose` | not called (generated only) - convertContainerToCompose |
| GET | `/v1/container/{id}/terminal` | not called (generated only) - getContainerTerminal |
| GET | `/v1/container/archive/{id}` | not called (generated only) - archiveContainerByID |
| GET | `/v1/container/networks` | not called (generated only) - getNetworkList |
| GET | `/v1/container/usage` | **UI**: Cpu |

#### /v2/backup  (12 unique operations)

| Method | Path | Used by |
|---|---|---|
| GET | `/v2/backup/devices` | **UI**: Wallpaper |
| POST | `/v2/backup/report_device` | not called (generated only) - reportDevice |
| POST | `/v2/backup/report_error` | not called (generated only) - reportError |
| POST | `/v2/backup/report_task` | not called (generated only) - reportTask |
| GET | `/v2/backup/storages/almost_full` | **UI**: Wallpaper |
| POST | `/v2/backup/subtasks` | **UI**: TaskCreator, Wallpaper |
| DELETE | `/v2/backup/subtasks/{subtask_id}` | not called (generated only) - deleteBackupSubtask |
| PUT | `/v2/backup/subtasks/{subtask_id}` | **UI**: BackupInfo |
| POST | `/v2/backup/subtasks/{subtask_id}/{action}` | **UI**: BackupInfo |
| GET | `/v2/backup/tasks` | **UI**: Wallpaper |
| POST | `/v2/backup/tasks` | **UI**: TaskCreator, Wallpaper |
| POST | `/v2/backup/tasks/{task_id}/{action}` | **UI**: BackupInfo, DeviceTasks |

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
| PUT | `/v2/zimaos/gpu/applications/{store_app_id}` body `{status: start or stop}` | AppDetection |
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
| PUT | `/v2/app_management/compose/{id}/status` body `"start"/"stop"/"restart"` (one of) | AppCard, AppLauncherCheck, OpenThirdApp |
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
| PUT | `/v1/container/{id}/state` body `{state: start, stop or restart}` (Verified in `service__container.js.txt` `updateState`) | AppCard (v1app) |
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

