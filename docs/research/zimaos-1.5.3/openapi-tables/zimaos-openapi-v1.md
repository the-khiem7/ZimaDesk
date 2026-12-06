BASE_PATH=/v1
| POST | `/notify/{path}` | notifySystem | NotifyMethodsApi |  |  | Authorization(header) | Notify system |
| POST | `/notify/system_status` | notifySystemStatus | NotifyMethodsApi |  |  | Authorization(header) | Notify system status |
| GET | `/other/search` | search | OtherMethodsApi |  |  | Authorization(header) | Search |
| GET | `/zt/{url}` | zerotierProxy | OtherMethodsApi |  |  | Authorization(header) | Zerotier proxy |
| GET | `/sys/hardware` | getHardware | SystemMethondsApi |  |  | Authorization(header) | Get hardware information |
| GET | `/sys/logs` | getLogs | SystemMethondsApi | line |  | Authorization(header) | Get logs |
| GET | `/port` | getPort | SystemMethondsApi |  |  | Authorization(header) | Get port |
| GET | `/sys/proxy` | getProxy | SystemMethondsApi | url |  | Authorization(header) | Get proxy information |
| GET | `/sys/entry` | getSystemEntry | SystemMethondsApi |  |  | Authorization(header) | Get system entry |
| GET | `/sys/utilization` | getUtilization | SystemMethondsApi |  |  | Authorization(header) | Get system utilization |
| PUT | `/port/state/{port}` | setPortState | SystemMethondsApi |  |  | Authorization(header) | Set port state |
| PUT | `/sys/state/{state}` | setSystemState | SystemMethondsApi |  |  | Authorization(header) | Set system state |
| POST | `/sys/stop` | stopSystem | SystemMethondsApi |  |  | Authorization(header) | Stop the system |
