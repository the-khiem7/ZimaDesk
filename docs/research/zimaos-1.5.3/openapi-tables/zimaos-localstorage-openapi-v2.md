BASE_PATH=/v2/local_storage
| GET | `/disk/info` | getDiskInfo | DiskMethodsApi | path |  | Authorization(header) | Get disk info |
| GET | `/disk/sleep` | getDiskSleepWaitTime | DiskMethodsApi |  |  | Authorization(header) | get how minutes to sleep a disk |
| GET | `/disk/sleep/status` | getDiskStandbyStatus | DiskMethodsApi | device_path |  | Authorization(header) | get disk sleep status |
| GET | `/disk` | getDisks | DiskMethodsApi | free |  | Authorization(header) | Get disks |
| PUT | `/disk/sleep` | setDiskSleepWaitTime | DiskMethodsApi |  |  | Authorization(header) | set sleep disk time the value is 0-251, 1-240 is n * 5, 241 - 251 is n * 30 minutes 0 means never sleep 1 means sleep after 5 s 2 means sleep after 10 s 12 means sleep after 1 minute 241 means sleep after 30 minutes 242 means sleep after 1 hour |
| GET | `/mount` | getMounts | MountMethodsApi | id, mount_point, type, source |  | Authorization(header) | Get mounted volumes |
| POST | `/mount` | mount | MountMethodsApi |  |  | Authorization(header) | Mount a volume |
| DELETE | `/mount` | umount | MountMethodsApi | mount_point |  | Authorization(header) | Umount volume |
| PUT | `/mount` | updateMount | MountMethodsApi | mount_point |  | Authorization(header) | Update a mount volume |
| POST | `/raid` | createRaid | RaidMethodsApi |  |  | Authorization(header) | create a raid |
| DELETE | `/raid` | deleteRaid | RaidMethodsApi | path |  | Authorization(header) | Delete a raid |
| GET | `/raid` | getRaids | RaidMethodsApi | path, all |  | Authorization(header) | Get raids |
| PUT | `/raid` | updateRaid | RaidMethodsApi |  |  | Authorization(header) | Update a raid |
| POST | `/storage` | createStorage | StorageMethodsApi |  |  | Authorization(header) | Create a storage |
| DELETE | `/storage` | deleteStorage | StorageMethodsApi | path |  | Authorization(header) | Delete a storage |
| GET | `/storages` | getAllStorages | StorageMethodsApi | all |  | Authorization(header) | Get all storages |
| GET | `/storage` | getStorage | StorageMethodsApi | system, path |  | Authorization(header) | Get storages |
