BASE_PATH=/v2/installer
| GET | `/beta-subscription` | getBetaSubscriptionStatus | CommonMethodsApi |  |  |  | Get beta subscription status |
| GET | `/status` | getStatus | CommonMethodsApi |  |  |  | Get the status of the OTA program. |
| PUT | `/beta-subscription` | setBetaSubscriptionStatus | CommonMethodsApi | status |  |  | Enable or disable beta subscription |
| GET | `/background` | getBackground | OTAMethodsApi |  |  |  | Get the background image of the latest release |
| GET | `/release/current` | getCurrentRelease | OTAMethodsApi |  |  |  | Get the current release |
| GET | `/web/notice` | getNoticeInfo | OTAMethodsApi |  |  |  | Get the notice info of Update Info |
| GET | `/release/latest` | getRelease | OTAMethodsApi |  |  |  | Get the information about the latest release of CasaOS |
| GET | `/status` | getStatus | OTAMethodsApi |  |  |  | Get the status of the OTA program. |
| POST | `/install` | installUpdate | OTAMethodsApi |  |  |  | Install the update |
| PUT | `/reset` | resetStatus | OTAMethodsApi |  |  |  | Change error status to idle |
| GET | `/background` | getBackground | WebMethodsApi |  |  |  | Get the background image of the latest release |
| GET | `/web/notice` | getNoticeInfo | WebMethodsApi |  |  |  | Get the notice info of Update Info |
| GET | `/release/latest` | getRelease | WebMethodsApi |  |  |  | Get the information about the latest release of CasaOS |
| PUT | `/reset` | resetStatus | WebMethodsApi |  |  |  | Change error status to idle |
