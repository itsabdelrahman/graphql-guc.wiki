## API Documentation

### Login


- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/Login`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

### Coursework
- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/GetCourseWork`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

### Exams Schedule
- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/GetExamsSchedule`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

### Schedule
- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/GetSchedule`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

### Attendance
- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/GetAttendance`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

### Transcript
- Method: `POST`
- URL: `https://m.guc.edu.eg/StudentServices.asmx/GetTranscript`
- Body: `x-www-form-urlencoded` -> `[username, password, clientVersion, app_os, os_version]`

___

##### Sample form data:
- `clientVersion`: `1.3`
- `app_os`: `0`
- `os_version`: `6.0.1`