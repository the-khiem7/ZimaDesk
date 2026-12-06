BASE_PATH=/v1/container
| GET | `/archive/{id}` | archiveContainerByID | ContainerMethodsApi |  |  | Authorization(header) | Archive the container app |
| GET | `/{id}` | containerUpdateInfo | ContainerMethodsApi |  |  | Authorization(header) | Get the container app |
| GET | `/{id}/compose` | convertContainerToCompose | ContainerMethodsApi |  |  | Authorization(header) | Convert legacy container app to compose app |
| GET | `/usage` | getAppUsageList | ContainerMethodsApi |  |  | Authorization(header) | Get the usage list of all container apps |
| GET | `/{id}/terminal` | getContainerTerminal | ContainerMethodsApi | cols, rows |  | Authorization(header) | Get the terminal of the container app |
| GET | `/networks` | getNetworkList | ContainerMethodsApi |  |  | Authorization(header) | Get docker networks |
| DELETE | `/{id}` | uninstallContainerByID | ContainerMethodsApi |  |  | Authorization(header) | Uninstall the container app |
| PUT | `/{id}` | updateContainerByID | ContainerMethodsApi |  |  | Authorization(header) | Update the container app |
