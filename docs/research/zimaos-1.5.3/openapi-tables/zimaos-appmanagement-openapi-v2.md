BASE_PATH=/v2/app_management
| GET | `/appstore` | appStoreList | AppStoreMethodsApi |  |  | Authorization(header) | Get the list of registered app stores |
| GET | `/categories` | categoryList | AppStoreMethodsApi |  |  | Authorization(header) | Get the list of app categories |
| GET | `/apps/{id}/compose` | composeApp | AppStoreMethodsApi |  |  | Authorization(header) | Get compose details of an app from registered app stores |
| GET | `/apps/{id}/stable` | composeAppMainStableTag | AppStoreMethodsApi |  |  | Authorization(header) | Get app stable version from registered app stores |
| GET | `/apps/{id}/stable/{serviceName}` | composeAppServiceStableTag | AppStoreMethodsApi |  |  | Authorization(header) | Get server of app stable version from registered app stores |
| GET | `/apps/{id}` | composeAppStoreInfo | AppStoreMethodsApi |  |  | Authorization(header) | Get app info from registered app stores |
| GET | `/apps` | composeAppStoreInfoList | AppStoreMethodsApi | category, author_type, recommend, sort, page, limit |  | Authorization(header) | Get app list from registered app stores |
| POST | `/appstore` | registerAppStore | AppStoreMethodsApi | url |  | Authorization(header) | Register an app store |
| POST | `/web/sync/appstore` | registerAppStoreSync | AppStoreMethodsApi | url |  | Authorization(header) | Register an app store in Sync. |
| DELETE | `/appstore/{id}` | unregisterAppStore | AppStoreMethodsApi |  |  | Authorization(header) | Unregister an app store |
| GET | `/apps/upgradable` | upgradableAppList | AppStoreMethodsApi |  |  | Authorization(header) | Get the list of upgradable apps from installed app. |
| POST | `/convert` | convert | CommonMethodsApi | type |  | Authorization(header) | Convert to compose app from another file format |
| DELETE | `/global/{key}` | deleteGlobalSetting | CommonMethodsApi |  |  | Authorization(header) | Delete a global setting |
| GET | `/system/df` | getDockerDiskUsage | CommonMethodsApi |  |  | Authorization(header) | Get Docker disk usage information |
| GET | `/global/{key}` | getGlobalSetting | CommonMethodsApi |  |  | Authorization(header) | Get a global setting |
| GET | `/global` | getGlobalSettings | CommonMethodsApi |  |  | Authorization(header) | Get all global settings |
| GET | `/info` | info | CommonMethodsApi |  |  | Authorization(header) | Get certain common information |
| POST | `/system/prune` | pruneDockerSystem | CommonMethodsApi | types |  | Authorization(header) | Prune Docker system resources |
| PUT | `/global/{key}` | updateGlobalSetting | CommonMethodsApi |  |  | Authorization(header) | Update a global setting |
| PUT | `/compose/{id}` | applyComposeAppSettings | ComposeMethodsApi | dry_run, check_port_conflict, uncontrolled |  | Authorization(header) | Apply settings to a compose app |
| GET | `/compose/{id}/healthcheck` | checkComposeAppHealthByID | ComposeMethodsApi |  |  | Authorization(header) | Check if the compose app is running healthy |
| POST | `/web/compose/path` | checkPathListIsUsedByComposeApp | ComposeMethodsApi |  |  | Authorization(header) | Check a path is used by a compose app or not. |
| GET | `/compose/{id}/containers` | composeAppContainers | ComposeMethodsApi |  |  | Authorization(header) | Get the list of containers of a compose app |
| GET | `/compose/{id}/logs` | composeAppLogs | ComposeMethodsApi | lines |  | Authorization(header) | Get the logs of a compose app |
| POST | `/compose` | installComposeApp | ComposeMethodsApi | dry_run, check_port_conflict, uncontrolled |  | Authorization(header) | Install a compose app |
| GET | `/compose/{id}` | myComposeApp | ComposeMethodsApi |  |  | Authorization(header) | Get compose details of a locally installed app |
| GET | `/compose` | myComposeAppList | ComposeMethodsApi |  |  | Authorization(header) | Get the list of installed compose apps |
| PUT | `/compose/{id}/status` | setComposeAppStatus | ComposeMethodsApi |  |  | Authorization(header) | Start/restart/stop a compose app |
| DELETE | `/compose/{id}` | uninstallComposeApp | ComposeMethodsApi | delete_config_folder |  | Authorization(header) | Uninstall a compose app |
| PATCH | `/compose/{id}` | updateComposeApp | ComposeMethodsApi | force |  | Authorization(header) | Update container images of compose app to match the compose app in AppStore. |
| GET | `/container/{id}/healthcheck` | checkContainerHealthByID | ContainerMethodsApi |  |  | Authorization(header) | Check if the container app is running healthy |
| PATCH | `/container/{id}` | recreateContainerByID | ContainerMethodsApi | pull, force |  | Authorization(header) | Recreate the container app |
| POST | `/image` | pullImages | ImageMethodsApi | container_ids |  | Authorization(header) | Post a batch pull request specified images |
| GET | `/web/appgrid` | getAppGrid | InternalMethodsApi |  |  | Authorization(header) | (internal use ONLY) |
