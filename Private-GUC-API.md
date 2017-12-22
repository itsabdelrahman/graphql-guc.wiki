#### Login
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/Login`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

#### Coursework
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/GetCourseWork`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion]`

___

#### Exams schedule
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/GetExamsSchedule`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion]`

___

#### Schedule
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/GetSchedule`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion]`

___

#### Attendance
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/GetAttendance`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion]`

___

#### Transcript
- Method: `POST`
- URI: `https://m.guc.edu.eg/StudentServices.asmx/GetTranscript`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion]`

___

###### Sample form data:
- `clientVersion`: `1.3`
- `app_os`: `0`
- `os_version`: `6.0.1`