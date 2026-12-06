BASE_PATH=/v1
| GET | `/cloud` | listStorages | CloudMethodsApi |  |  | Authorization(header) | Get cloud storage |
| DELETE | `/cloud` | umountStorage | CloudMethodsApi |  |  | Authorization(header) | Delete cloud storage |
| DELETE | `/disks/usb` | deleteDiskUSB | DiskMethodsApi |  |  | Authorization(header) | Delete all USB disks |
| DELETE | `/disks` | deleteDisksUmount | DiskMethodsApi |  |  | Authorization(header) | Delete all disks |
| GET | `/disks` | getDiskList | DiskMethodsApi |  |  | Authorization(header) | Get all disks |
| GET | `/disks/size` | getDiskSize | DiskMethodsApi |  |  | Authorization(header) | Get disk size |
| GET | `/disks/usb` | getDisksUSBList | DiskMethodsApi |  |  | Authorization(header) | Get all USB disks |
| DELETE | `/storage` | deleteStorage | StorageMethodsApi |  |  | Authorization(header) | Delete storage |
| GET | `/storage` | getStorageList | StorageMethodsApi | system |  | Authorization(header) | Get storage |
| POST | `/storage` | postAddStorage | StorageMethodsApi |  |  | Authorization(header) | Add storage |
| PUT | `/storage` | putFormatStorage | StorageMethodsApi |  |  | Authorization(header) | Update storage |
| GET | `/usb/usb-auto-mount` | getSystemUSBAutoMount | USBMethodsApi |  |  | Authorization(header) | Get USB auto-mounting status |
| PUT | `/usb/usb-auto-mount` | putSystemUSBAutoMount | USBMethodsApi |  |  | Authorization(header) | Enable or disable USB auto-mounting |
