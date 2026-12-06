BASE_PATH=/v2/mod_management
| GET | `/management/modules` | installableModuleList | ModuleMethodsApi |  |  | Authorization(header) | Get the list of installable modules |
| POST | `/management/modules` | moduleInstall | ModuleMethodsApi |  |  | Authorization(header) | Install a module |
| POST | `/web/management/modules` | moduleInstallAsync | ModuleMethodsApi |  |  | Authorization(header) | Install a module in async |
| GET | `/modules` | moduleList | ModuleMethodsApi |  |  | Authorization(header) | Get the list of modules |
| PUT | `/modules/{name}/status` | moduleStartStop | ModuleMethodsApi |  |  | Authorization(header) | sÉ»sè¿µêûsü£µ¡óµ¿ís¥ù |
| GET | `/modules/{name}/status` | moduleStatus | ModuleMethodsApi |  |  | Authorization(header) | FÄ+sÅûµ¿ís¥ùtè¦µÇü |
| DELETE | `/management/modules` | moduleUninstall | ModuleMethodsApi |  |  | Authorization(header) | Uninstall a module |
| POST | `/modules` | refreshModule | ModuleMethodsApi |  |  | Authorization(header) | Refresh module |
