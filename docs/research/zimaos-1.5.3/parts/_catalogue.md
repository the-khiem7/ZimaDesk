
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
