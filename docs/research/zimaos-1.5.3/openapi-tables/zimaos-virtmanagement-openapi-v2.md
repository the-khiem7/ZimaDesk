BASE_PATH=/v2/virt_management
| GET | `/info` | getHostInfo | CommonMethodsApi |  |  | Authorization(header) | Get information about the host |
| POST | `/domain/{name}/disk` | addDomainDisk | DomainMethodsApi |  |  | Authorization(header) | Add a disk to a domain |
| POST | `/domain` | createDomain | DomainMethodsApi |  |  | Authorization(header) | Create a domain |
| DELETE | `/domain/{name}` | deleteDomain | DomainMethodsApi | graceful, purge |  | Authorization(header) | Delete a domain |
| DELETE | `/domain/{name}/disk/{dev}` | deleteDomainDisk | DomainMethodsApi |  |  | Authorization(header) | Delete a disk from a domain |
| GET | `/domain/{name}/disk` | getDomainDiskList | DomainMethodsApi |  |  | Authorization(header) | Get list of disks of a domain |
| GET | `/domain` | getDomainList | DomainMethodsApi |  |  | Authorization(header) | Get list of defined domains |
| GET | `/domain/{name}/interface` | getNetworkCardStatus | DomainMethodsApi | filter |  | Authorization(header) | Return the list of network cards associated with the corresponding virtual machine whose physical network card has been changed |
| POST | `/domain/{name}/key` | sendKey | DomainMethodsApi |  |  | Authorization(header) | Send one or more keys to a domain, with a hold time |
| PUT | `/domain/{name}/status` | setDomainStatus | DomainMethodsApi |  |  | Authorization(header) | Change the status of a domain |
| PUT | `/domain/{name}` | updateDomain | DomainMethodsApi |  |  | Authorization(header) | Update a domain |
| DELETE | `/osim/download/{id}` | cancelDownloadTask | ImageMethodsApi |  |  | Authorization(header) | Cancel a download task |
| POST | `/osim/download` | createDownloadTask | ImageMethodsApi |  |  | Authorization(header) | Download a file from http url or image id |
| GET | `/osim/download` | getAllDownloadTask | ImageMethodsApi |  |  | Authorization(header) | Get the status of all download task |
| GET | `/osim/download/{id}` | getDownloadTaskStatus | ImageMethodsApi |  |  | Authorization(header) | Get the status of a download task |
| GET | `/osim/image/path` | getDownloadedImagePath | ImageMethodsApi | id, url |  | Authorization(header) | Get an downloaded image info, query by id or url. if not exist, return 404. |
| GET | `/osim/images/featured` | getFeaturedImageList | ImageMethodsApi |  |  | Authorization(header) | Get list of featured images |
| GET | `/osim/images` | getImageList | ImageMethodsApi |  |  | Authorization(header) | Get list of images |
| POST | `/installation` | startInstallation | InstallationMethodsApi |  |  | Authorization(header) | Start an installation assistant process |
| GET | `/pool` | getStoragePoolList | StorageMethodsApi |  |  | Authorization(header) | Get list of storage pools |
| GET | `/pool/{uuid}/volume` | getStorageVolumeList | StorageMethodsApi |  |  | Authorization(header) | Get list of volumes of a storage pool |
| GET | `/web/domain` | getDomainListForWeb | WebMethodsApi | ascending |  | Authorization(header) | Get list of defined domains, along with extra information needed by the web |
| GET | `/web/domain/last` | getNameOfLastDomain | WebMethodsApi |  |  | Authorization(header) | Get the name of last domain viewed |
| PUT | `/web/domain/last` | setNameOfLastDomain | WebMethodsApi |  |  | Authorization(header) | Set the name of last domain viewed |
