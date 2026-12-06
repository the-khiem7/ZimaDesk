BASE_PATH=/v2
| DELETE | `/cloud/{name}` | deleteCloud | CloudApi |  |  | Authorization(header) | Delete a cloud |
| GET | `/cloud` | getCloudList | CloudApi |  |  | Authorization(header) | Get cloud list |
| POST | `/connect` | createConnect | ConnectApi |  |  | Authorization(header) | Create a connect |
| DELETE | `/connect/{id}` | deleteConnect | ConnectApi |  |  | Authorization(header) | Delete a connect |
| GET | `/connect` | getConnectList | ConnectApi |  |  | Authorization(header) | Get connect list |
| GET | `/web/connect_cloud` | getWebConnectAndCloud | ConnectApi |  |  | Authorization(header) | Get web connect list and cloud list |
| GET | `/migration/err` | getMigrationErrorInfo | DataMigrationApi |  |  | Authorization(header) | Get migration error info(the request only in the migration is error work. otherwise return 400) |
| GET | `/migration/info` | getMigrationInfo | DataMigrationApi |  |  | Authorization(header) | Get migration info(path) |
| GET | `/migration/size/{type}` | getMigrationSize | DataMigrationApi |  |  | Authorization(header) | Get migration size |
| GET | `/migration/state` | getMigrationState | DataMigrationApi | id |  | Authorization(header) | Get migration state |
| POST | `/migration/reset` | resetData | DataMigrationApi |  |  | Authorization(header) | Reset migratiable data |
| POST | `/migration/start` | startMigration | DataMigrationApi |  |  | Authorization(header) | Start migration |
| GET | `/driver` | getDriverList | DriverApi |  |  | Authorization(header) | Get driver list |
| GET | `/file/upload` | checkUploadChunk | FileApi | path, relativePath, filename, chunkNumber, totalChunks |  | Authorization(header) | Check upload chunk |
| DELETE | `/file/history` | deleteAllHistory | FileApi |  |  | Authorization(header) | Delete all history |
| DELETE | `/file` | deleteFiles | FileApi |  |  | Authorization(header) | Delete a file permanently |
| DELETE | `/file/history/{id}` | deleteHistory | FileApi |  |  | Authorization(header) | Delete history by id |
| DELETE | `/task/{id}` | deleteOperateTask | FileApi |  |  | Authorization(header) | Delete operate task |
| GET | `/file/compression` | getCompression | FileApi | path, in_path |  | Authorization(header) | preview a compression file |
| GET | `/file/download` | getFileDownload | FileApi | path |  | Authorization(header) | Get file content(Merge to /file(get) interface) |
| GET | `/file/history` | getFileHistory | FileApi | index, size, type |  | Authorization(header) | Get file history list |
| POST | `/file/stats` | getFileOrFolderStats | FileApi |  |  | Authorization(header) | Get file or folder stats |
| GET | `/file` | getFiles | FileApi | path, index, size, sfz, sort, direction |  | Authorization(header) | Get a list of files in a folder |
| GET | `/file/online` | getFilesOnline | FileApi | path |  | Authorization(header) | open file online |
| GET | `/file/search` | getSearchStatus | FileApi |  |  | Authorization(header) | Get search status |
| GET | `/file/upload_info` | getUploadInfo | FileApi | path, pretty |  | Authorization(header) | Get upload info |
| DELETE | `/file/trash` | moveFilesToTrash | FileApi |  |  | Authorization(header) | Move files to trash |
| POST | `/file` | postCreateFile | FileApi |  |  | Authorization(header) | Create a new file |
| POST | `/file/compression` | postDecompress | FileApi |  |  | Authorization(header) | file decompress |
| POST | `/file/history` | postFileHistory | FileApi |  |  | Authorization(header) | create a file history |
| POST | `/task` | postOperateTask | FileApi |  |  | Authorization(header) | create a task |
| POST | `/file/upload` | postUploadFile | FileApi |  | multipart | Authorization(header) | Upload file |
| POST | `/file/uploadV2` | postUploadFileV2 | FileApi |  | multipart | Authorization(header) | Upload file V2 |
| POST | `/file/video/generate/image` | postVideoThumbnail | FileApi |  |  | Authorization(header) | Generate video thumbnail |
| PUT | `/file` | putFile | FileApi |  |  | Authorization(header) | Modify file |
| PUT | `/task/{id}` | putOperateTask | FileApi |  |  | Authorization(header) | Modify operate task |
| PUT | `/file/search` | setSearchStatus | FileApi | status |  | Authorization(header) | Set search status |
| GET | `/filedrop/ws` | fileWSServer | FiledropApi | peer |  | Authorization(header) | File transfer socket server |
| GET | `/filedrop/peers` | getFiledropPeers | FiledropApi |  |  | Authorization(header) | Get filedrop peers |
| POST | `/folder` | createFolder | FolderApi |  |  | Authorization(header) | Create a folder |
| DELETE | `/folder` | deleteFolder | FolderApi |  |  | Authorization(header) | Delete the folder |
| DELETE | `/task/{id}` | deleteOperateTask | FolderApi |  |  | Authorization(header) | Delete operate task |
| GET | `/folder` | getFolderInfo | FolderApi | path, size |  | Authorization(header) | Get folder info |
| POST | `/task` | postOperateTask | FolderApi |  |  | Authorization(header) | create a task |
| PUT | `/folder` | putFolderName | FolderApi | path |  | Authorization(header) | Modify folder name |
| PUT | `/task/{id}` | putOperateTask | FolderApi |  |  | Authorization(header) | Modify operate task |
| GET | `/health/dependencies` | getHealthServices | HealthMethodsApi |  |  | Authorization(header) | Get service status |
| GET | `/thumbnail` | getThumbnail | ImageApi | path |  | Authorization(header) | Get file thumbnail |
| POST | `/mediainfo` | getMediaInfo | MediaInfoApi |  |  | Authorization(header) | Get media info |
| DELETE | `/pin` | deletePin | PinMethodsApi |  |  | Authorization(header) | delete a pin |
| GET | `/pin` | getPin | PinMethodsApi |  |  | Authorization(header) | get pins |
| POST | `/pin` | postPin | PinMethodsApi |  |  | Authorization(header) | post a pin |
| PUT | `/pin` | putPin | PinMethodsApi |  |  | Authorization(header) | put a pin |
| GET | `/recover/{type}/` | getRecoverCallback | RecoverApi |  |  |  | Callback Address |
| POST | `/share` | createShare | ShareApi |  |  | Authorization(header) | Create a share |
| DELETE | `/share/{id}` | deleteShare | ShareApi |  |  | Authorization(header) | Delete a share |
| DELETE | `/share` | deleteShareByPath | ShareApi | path |  | Authorization(header) | Delete a share |
| GET | `/share/samba/features` | getSambaFeatureStatus | ShareApi | feature |  | Authorization(header) | Get status of a single Samba feature |
| GET | `/share/samba` | getSambaServiceStatus | ShareApi |  |  | Authorization(header) | Get Samba service status |
| GET | `/share/list` | getShareList | ShareApi | path |  | Authorization(header) | Get share list |
| GET | `/share` | getSharesList | ShareApi |  |  | Authorization(header) | Get share list |
| PUT | `/share` | modifyShare | ShareApi |  |  | Authorization(header) | Modify a share |
| PUT | `/share/samba/features` | setSambaFeatures | ShareApi | feature, status |  | Authorization(header) | Configure multiple Samba features |
| PUT | `/share/samba` | setSambaServiceStatus | ShareApi | status |  | Authorization(header) | Set Samba service status |
| GET | `/torrent/{info_hash}` | getShare | ShareViaLinkApi |  |  | Authorization(header) | Get link info |
| GET | `/torrent` | getShares | ShareViaLinkApi |  |  | Authorization(header) | Get torrent list |
| POST | `/torrent/precreate` | prepareShare | ShareViaLinkApi |  |  | Authorization(header) | Precreate a link |
| POST | `/torrent` | startShare | ShareViaLinkApi | infohash |  | Authorization(header) | Create a link |
| PUT | `/torrent/{info_hash}` | stopShare | ShareViaLinkApi |  |  | Authorization(header) | Stop a share |
| DELETE | `/file/storage` | deleteStorage | StorageApi | path, force |  | Authorization(header) | Delete a storage |
| POST | `/file/storage/predelete` | predeleteStorage | StorageApi | path |  | Authorization(header) | Check if app data is located on a storage before stopping use |
| DELETE | `/tasks` | cancelAndHideTask | TaskApi |  |  | Authorization(header) | cancel some task |
| POST | `/task/copy` | copyFileOrFolder | TaskApi |  |  | Authorization(header) | Copy file or folder |
| POST | `/task/cut` | cutFileOrFolder | TaskApi |  |  | Authorization(header) | Cut file or folder |
| POST | `/task/decompress` | decompressFile | TaskApi |  |  | Authorization(header) | Decompress file |
| POST | `/task/duplicate` | duplicateFileOrFolder | TaskApi |  |  | Authorization(header) | Duplicate file or folder |
| GET | `/tasks` | getTaskList | TaskApi | visible, order |  | Authorization(header) | get task list by filter(visible). status(pending, running, success, failed) is wip |
| POST | `/task/import` | importFileOrFolder | TaskApi |  |  | Authorization(header) | Import file or folder to ZimaOS(copy) |
| POST | `/task/migrate` | migrateFileOrFolder | TaskApi |  |  | Authorization(header) | Migrate file or folder from ZimaOS(move to) |
| POST | `/task/retry` | retryTask | TaskApi |  |  | Authorization(header) | Retry task |
| DELETE | `/trash` | deleteTrashFile | TrashApi |  |  | Authorization(header) | Delete a file or folder in Trash. means delete a file forever |
| POST | `/trash/empty` | emptyTrash | TrashApi |  |  | Authorization(header) | Delete All file in trash |
| GET | `/trash` | getTrashFileList | TrashApi | filter |  | Authorization(header) | Get all list in Trash |
| GET | `/trash/stats` | getTrashStats | TrashApi | filter |  | Authorization(header) | Get trash Stats Data |
| POST | `/trash` | restoreTrashFile | TrashApi |  |  | Authorization(header) | Restore a file or folder in Trash |
| POST | `/web/path/check` | checkPathIsByUsed | WebApi |  |  | Authorization(header) | Check path is by used |
