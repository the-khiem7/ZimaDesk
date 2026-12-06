BASE_PATH=/v2/zimaos
| POST | `/tty/btop` | startBtopAndReturnPort | BtopMethodsApi |  |  | Authorization(header) | Start a btop in ttyd. and return a port |
| GET | `/connect/status` | getConnectStatus | ConnectMethodsApi |  |  | Authorization(header) | Get connect status |
| GET | `/dlna/config` | getDLNACustomConfig | DLNAMethodsApi |  |  | Authorization(header) | Get DLNA custom configuration |
| GET | `/dlna` | getDLNAStatus | DLNAMethodsApi |  |  | Authorization(header) | Get DLNA service status |
| PUT | `/dlna/config` | setDLNACustomConfig | DLNAMethodsApi |  |  | Authorization(header) | Update DLNA custom configuration |
| PUT | `/dlna` | setDLNAStatus | DLNAMethodsApi | status |  | Authorization(header) | Enable or disable DLNA service |
| GET | `/device/image` | getDeviceImage | DeviceMethodsApi | model, type |  | Authorization(header) | Get device image |
| GET | `/device/info` | getDeviceInfo | DeviceMethodsApi |  |  | Authorization(header) | Get device info |
| PUT | `/device/info` | putDeviceInfo | DeviceMethodsApi |  |  | Authorization(header) | put device info methods |
| GET | `/file/test` | getFileTest | FileMethodsApi |  |  | Authorization(header) | Test file methods |
| GET | `/gpu/applications` | getGPUApplications | GPUMethodsApi |  |  | Authorization(header) | Get GPU applications |
| GET | `/gpu` | getGPUList | GPUMethodsApi | size, avx2 |  | Authorization(header) | Get GPU list |
| GET | `/gpu/status` | getGPUStatus | GPUMethodsApi |  |  | Authorization(header) | Get GPU status |
| PUT | `/gpu/applications/{store_app_id}` | setGPUApplicationsStatus | GPUMethodsApi |  |  | Authorization(header) | Set GPU applications |
| GET | `/health/ports` | getHealthPorts | HealthMethodsApi |  |  | Authorization(header) | Get port in use |
| GET | `/health/services` | getHealthServices | HealthMethodsApi |  |  | Authorization(header) | Get service status |
| GET | `/health/logs` | getHealthlogs | HealthMethodsApi |  |  | Authorization(header) | Get log |
| GET | `/network/settings` | getNetworkInterfaceSettings | NetworkMethodsApi | interface_name |  | Authorization(header) | Get network interface settings |
| GET | `/network/interfaces` | getNetworkInterfaces | NetworkMethodsApi |  |  | Authorization(header) | Get network interfaces status |
| PUT | `/network/settings` | setNetworkInterfaceIP | NetworkMethodsApi |  |  | Authorization(header) | Set network interface ip |
| GET | `/ssh` | getSSHStatus | SSHMethodsApi |  |  | Authorization(header) | Get SSH status |
| PUT | `/ssh` | setSSHStatus | SSHMethodsApi | status |  | Authorization(header) | Enable or disable ssh |
| GET | `/service/{service_id}/status` | getServiceStatus | ServiceMethodsApi |  |  | Authorization(header) | Getting Service Status |
| PUT | `/service/{service_id}/status` | setServiceStatus | ServiceMethodsApi |  |  | Authorization(header) | Starting and stopping services |
| PUT | `/seventh` | setSeventhLight | SeventhLightApi |  |  | Authorization(header) | Set seventh light status |
| GET | `/scheduledoff` | getScheduledOff | SystemMethodsApi |  |  | Authorization(header) | Get scheduled off |
| PUT | `/scheduledoff` | setScheduledOff | SystemMethodsApi |  |  | Authorization(header) | Set scheduled off |
| GET | `/zt/info` | getZerotierInfo | ZeroTierMethodsApi |  |  | Authorization(header) | Get Zerotier info |
| PUT | `/zt/status` | setZerotierNetworkStatus | ZeroTierMethodsApi |  |  | Authorization(header) | Set Zerotier network status |
