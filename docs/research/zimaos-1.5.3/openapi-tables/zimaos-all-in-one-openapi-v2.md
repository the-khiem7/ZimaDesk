BASE_PATH=/v2/installer
| GET | `/install` | getInstall | CommonMethodsApi |  |  | Authorization(header) | Get the Info of the installation. such as install package path |
| GET | `/status` | getStatus | CommonMethodsApi |  |  | Authorization(header) | Get the status of the OTA program. |
| POST | `/release` | installRelease | CommonMethodsApi | version |  | Authorization(header) | Install a release of CasaOS |
| GET | `/disk/info` | getDiskInfo | DiskMethodsApi | path |  | Authorization(header) | Get disk info |
| GET | `/disk` | getDisks | DiskMethodsApi | free |  | Authorization(header) | Get disks |
| GET | `/merge/init` | getMergeInitStatus | MergeMethodsApi |  |  | Authorization(header) | Get merge initialization status |
| GET | `/merge` | getMerges | MergeMethodsApi | mount_point |  | Authorization(header) | Get merges |
| POST | `/merge/init` | initMerge | MergeMethodsApi |  |  | Authorization(header) | Initialize a merge |
| POST | `/merge` | setMerge | MergeMethodsApi |  |  | Authorization(header) | Set a merge |
| GET | `/mount` | getMounts | MountMethodsApi | id, mount_point, type, source |  | Authorization(header) | Get mounted volumes |
| POST | `/mount` | mount | MountMethodsApi |  |  | Authorization(header) | Mount a volume |
| DELETE | `/mount` | umount | MountMethodsApi | mount_point |  | Authorization(header) | Umount volume |
| PUT | `/mount` | updateMount | MountMethodsApi | mount_point |  | Authorization(header) | Update a mount volume |
| GET | `/background` | getBackground | OTAMethodsApi | version |  | Authorization(header) | Get the background image of the latest release |
| GET | `/install` | getInstall | OTAMethodsApi |  |  | Authorization(header) | Get the Info of the installation. such as install package path |
| GET | `/web/notice` | getNoticeInfo | OTAMethodsApi |  |  | Authorization(header) | Get the notice info of Update Info |
| GET | `/release` | getRelease | OTAMethodsApi | version |  | Authorization(header) | Get the information about the latest release of CasaOS |
| GET | `/status` | getStatus | OTAMethodsApi |  |  | Authorization(header) | Get the status of the OTA program. |
| POST | `/release` | installRelease | OTAMethodsApi | version |  | Authorization(header) | Install a release of CasaOS |
| PUT | `/reset` | resetStatus | OTAMethodsApi |  |  | Authorization(header) | Change error status to idle |
| POST | `/raid` | createRaid | RaidMethodsApi |  |  | Authorization(header) | create a raid |
| DELETE | `/raid` | deleteRaid | RaidMethodsApi | path |  | Authorization(header) | Delete a raid |
| GET | `/raid` | getRaids | RaidMethodsApi | path |  | Authorization(header) | Get raids |
| PUT | `/raid` | updateRaid | RaidMethodsApi |  |  | Authorization(header) | Update a raid |
| POST | `/storage` | createStorage | StorageMethodsApi |  |  | Authorization(header) | Create a storage |
| DELETE | `/storage` | deleteStorage | StorageMethodsApi | path |  | Authorization(header) | Delete a storage |
| GET | `/storages` | getAllStorages | StorageMethodsApi |  |  | Authorization(header) | Get all storages |
| GET | `/storage` | getStorage | StorageMethodsApi | system, path |  | Authorization(header) | Get storages |
| GET | `/usb/usb-auto-mount` | getSystemUSBAutoMount | USBMethodsApi |  |  | Authorization(header) | Get USB auto-mounting status |
| PUT | `/usb/usb-auto-mount` | putSystemUSBAutoMount | USBMethodsApi |  |  | Authorization(header) | Enable or disable USB auto-mounting |
| GET | `/background` | getBackground | WebMethodsApi | version |  | Authorization(header) | Get the background image of the latest release |
| GET | `/web/notice` | getNoticeInfo | WebMethodsApi |  |  | Authorization(header) | Get the notice info of Update Info |
| GET | `/release` | getRelease | WebMethodsApi | version |  | Authorization(header) | Get the information about the latest release of CasaOS |
| PUT | `/reset` | resetStatus | WebMethodsApi |  |  | Authorization(header) | Change error status to idle |
