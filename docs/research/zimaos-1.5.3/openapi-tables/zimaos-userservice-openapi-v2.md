BASE_PATH=/v2/users
| POST | `/samba/user` | addSambaUser | SambaMethodsApi |  |  | Authorization(header) | Add a samba user |
| DELETE | `/samba/user` | deleteSambaUser | SambaMethodsApi | username |  | Authorization(header) | Delete a samba user |
| GET | `/samba/user` | getSambaUsers | SambaMethodsApi |  |  | Authorization(header) | Get all samba users |
| PUT | `/samba/user` | updateSambaUserPassword | SambaMethodsApi |  |  | Authorization(header) | Update a samba user |
| GET | `/check-init` | checkSceneInit | UserMethodsApi | scene |  | Authorization(header) | Check scene initialization status |
