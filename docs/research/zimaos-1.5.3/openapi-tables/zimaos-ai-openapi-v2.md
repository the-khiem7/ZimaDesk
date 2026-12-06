BASE_PATH=http://localhost
| POST | `/v2/ai/generate` | generate | AiApi |  |  |  | Generate |
| POST | `/v1/ai/image` | handleImage | AiApi |  |  |  | handle image |
| POST | `/v1/ai/ocr` | ocr | AiApi |  |  |  | ocr image |
| POST | `/v1/ai/subtitle` | subtitle | AiApi |  |  |  | Subtitle |
| POST | `/v1/ai/summary` | summaryFile | AiApi |  |  |  | Summary |
| POST | `/v1/ai/tag` | tag | AiApi |  |  |  | tag image |
| POST | `/v1/ai/disable/{function_name}` | disableFunction | ManagementApi |  |  |  | Disable Function |
| POST | `/v2/ai/download` | downloadModel | ManagementApi |  |  |  | Download Model |
| POST | `/v1/ai/enable/{function_name}` | enableFunction | ManagementApi |  |  |  | Enable Function |
| GET | `/v1/ai/api-limit/status` | getApiLimitStatus | ManagementApi |  |  |  | Get Api Limit Status |
| GET | `/v1/ai/api/status` | getApiStatus | ManagementApi |  |  |  | Get Api Status |
| GET | `/v2/ai/function` | listFunction | ManagementApi |  |  |  | List Function |
| GET | `/v2/ai/model` | listModel | ManagementApi |  |  |  | List Model |
| GET | `/v1/ai/log` | log | ManagementApi |  |  |  | Get Logs |
| POST | `/v1/ai/api-limit/status` | setApiLimitStatus | ManagementApi |  |  |  | Set Api Limit Status |
| POST | `/v1/ai/api-limit/time-range` | setApiLimitTimeRange | ManagementApi |  |  |  | Set Allowed Time Range |
| POST | `/v2/ai/model/start` | startModel | ManagementApi |  |  |  | Start Model |
| GET | `/v1/ai/status` | status | ManagementApi |  |  |  | Get Status |
| POST | `/v2/ai/model/stop` | stopModel | ManagementApi |  |  |  | Stop Model |
