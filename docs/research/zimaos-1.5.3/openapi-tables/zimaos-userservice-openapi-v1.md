BASE_PATH=/v1/users
| DELETE | `/` | deleteAllUser | UserApi |  |  | Authorization(header) | Delete all users |
| DELETE | `/current/image` | deleteCurrentUserImage | UserApi | path |  | Authorization(header) | Delete current user image |
| DELETE | `/{id}` | deleteUserById | UserApi |  |  | Authorization(header) | Delete user by ID |
| DELETE | `/current/custom/{key}` | deleteUserCustomConf | UserApi |  |  | Authorization(header) | Delete user custom conf |
| GET | `/current` | getCurrentUser | UserApi |  |  | Authorization(header) | Get current user |
| GET | `/current/custom/{key}` | getCurrentUserCustom | UserApi |  |  | Authorization(header) | Get user custom conf |
| GET | `/avatar` | getUserAvatar | UserApi |  |  | Authorization(header) | Get user avatar |
| GET | `/image` | getUserImage | UserApi | path |  | Authorization(header) | Get user image |
| GET | `/v1/users/{username}` | getUserInfo | UserApi |  |  | Authorization(header) | Get user info by username |
| GET | `/name` | getUserName | UserApi |  |  | Authorization(header) | Get all users\' name |
| GET | `/status` | getUserStatus | UserApi |  |  | Authorization(header) | Check for boot status |
| POST | `/login` | loginUser | UserApi |  |  | Authorization(header) | Login user |
| POST | `/refresh` | refreshUserToken | UserApi |  |  | Authorization(header) | Refresh user token |
| POST | `/register` | registerUser | UserApi |  |  | Authorization(header) | Register user |
| PUT | `/current` | updateCurrentUser | UserApi |  |  | Authorization(header) | Update current user |
| PUT | `/current/image/{key}` | updateCurrentUserImage | UserApi |  |  | Authorization(header) | Update current user image |
| PUT | `/current/password` | updateCurrentUserPassword | UserApi |  |  | Authorization(header) | Update current user\'s password |
| PUT | `/avatar` | updateUserAvatar | UserApi |  |  | Authorization(header) | Update user avatar |
| POST | `/current/custom/{key}` | uploadUserCustom | UserApi |  |  | Authorization(header) | Create or upload user custom conf |
| POST | `/current/image/{key}` | uploadUserImage | UserApi | type |  | Authorization(header) | Upload user image |
