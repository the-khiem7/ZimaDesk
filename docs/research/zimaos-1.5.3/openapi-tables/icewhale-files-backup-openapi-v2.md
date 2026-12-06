BASE_PATH=/v2/backup
| POST | `/tasks` | createBackupTask | DefaultApi |  |  | Authorization(header) | Create a new backup task |
| DELETE | `/subtasks/{subtask_id}` | deleteBackupSubtask | DefaultApi |  |  | Authorization(header) | Delete a backup subtask |
| GET | `/devices` | getAllBackupDevices | DefaultApi |  |  | Authorization(header) | Get all backup devices |
| GET | `/tasks` | getAllBackupTasks | DefaultApi |  |  | Authorization(header) | Get all backup tasks |
| GET | `/storages/almost_full` | getAlmostFullStorages | DefaultApi |  |  | Authorization(header) | Get all storage that are almost full |
| GET | `/tasks/{device_id}` | getBackupTaskByDeviceId | DefaultApi |  |  | Authorization(header) | Get a backup task by device ID |
| PUT | `/subtasks/{subtask_id}` | updateBackupSubtaskStatus | DefaultApi |  |  | Authorization(header) | Update backup subtask status |
