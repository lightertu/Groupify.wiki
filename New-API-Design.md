Get, Delete, Update a particular Activity
```
we leave user_id in the payload

GET https://{server_addr}/api/user/{user_id}/activities/{activity_id}
DELETE https://{server_addr}/api/activities/{activity_id}
PUT {payload} https://{server_addr}/api/activities/{activity_id}
```

Get, Delete, and Update a particular survey
```
we leave user_id in the payload

GET https://{server_addr}/api/user/{user_id}/surveys/{survey_id}
DELETE https://{server_addr}/api/surveys/{survey_id}
PUT {payload} https://{server_addr}/api/surveys/{survey_id}
```

Get all the activities of a user, and Create an activity
```
we leave user_id in the payload

GET https://{server_addr}/api/user/{user_id}/activities
POST {payload} https://{server_addr}/api/activities
```

Get and Create Surveys of a user
```
we leave user_id in the payload

GET https://{server_addr}/api/user/{user_id}/surveys
POST {payload} https://{server_addr}/api/user/{user_id}/surveys
```

Get, Create, and Delete Users in an activity.
```
we leave user_id in the payload

GET https://{server_addr}/api/user/{user_id}/activity/{activity_id}/participants
POST {payload} https://{server_addr}/api/activity/{activity_id}/participants
DELETE https://{server_addr}/api/activity/{activity_id}/participant/{user_id}
```

Get and Update a User's profile
```
GET https://{server_addr}/api/user/{user_id}/profile
PUT {payload} https://{server_addr}/api/user/{user_id}/profile  