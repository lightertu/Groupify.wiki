Get, Delete, Update a particular Activity
```
GET https://{server_addr}/api/user/{user_id}/activities/{activity_id}
DELETE https://{server_addr}/api/user/{user_id}/activities/{activity_id}
PUT {payload} https://{server_addr}/api/user/{user_id}/activities/{activity_id}
```

Get, Delete, and Update a particular survey
```
GET https://{server_addr}/api/user/{user_id}/surveys/{survey_id}
DELETE https://{server_addr}/api/user/{user_id}/surveys/{survey_id}
PUT {payload} https://{server_addr}/api/user/{user_id}/surveys/{survey_id}
```

Get all the activities of a user, and Create an activity
```
GET https://{server_addr}/api/user/{user_id}/activities
POST {payload} https://{server_addr}/api/user/{user_id}/activities
```

Get all the survey of a user, and Create a survey
```
GET https://{server_addr}/api/user/{user_id}/surveys
POST {payload} https://{server_addr}/api/user/{user_id}/surveys
```

Get all Participants data by activity id
```
GET https://{server_addr}/api/user/{user_id}/activity/{activity_id}/users
POST {payload} https://{server_addr}/api/user/{user_id}/activity/{activity_id}/participants
DELETE https://{server_addr}/api/user/{user_id}/activity/{activity_id}/participant/{user_id}
```