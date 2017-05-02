Get and Delete a particular Activity
```
GET https://{server_addr}/api/user/{user_id}/activity/{activity_id}
DELETE https://{server_addr}/api/user/{user_id}/activity/{activity_id}
```

Get and Delete a particular survey
```
GET https://{server_addr}/api/user/{user_id}/survey/{survey_id}
DELETE https://{server_addr}/api/user/{user_id}/survey/{survey_id}
```



Get all the activities of a user
```
GET https://{server_addr}/api/user/{user_id}/activities
POST {payload} https://{server_addr}/api/user/{user_id}/activities
```

Get all the survey of a user
```
GET https://{server_addr}/api/user/{user_id}/surveys
POST {payload} https://{server_addr}/api/user/{user_id}/surveys

```