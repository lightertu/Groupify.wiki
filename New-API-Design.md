Note: we cannot include user_id in the route because it is insecure, to get user id we can get it from JWT (JSON Web Token)
## Authentication
```
POST https://{server_addr}/api/login

POST https://{server_addr}/api/signup

POST https://{server_addr}/api/resetpassword
```

## Management Module

### Specific Activity Infomation
Get, Delete, Update a particular Activity infomation
```
GET https://{server_addr}/api/activities/:activity_id

DELETE https://{server_addr}/api/activities/:activity_id

PUT {payload} https://{server_addr}/api/activities/:activity_id
```

### Specific Survey Infomation
Get, Delete, and Update a particular survey
```
GET https://{server_addr}/api/surveys/:survey_id

DELETE https://{server_addr}/api/surveys/:survey_id

PUT {payload} https://{server_addr}/api/surveys/:survey_id
```

### User's Activities
Get all the activities of a user, and Create an activity
```
GET https://{server_addr}/api/activities

POST {payload} https://{server_addr}/api/activities
```

### User's Surveys
Get and Create Surveys of a user not implemented in MVP
```
GET https://{server_addr}/api/surveys

POST {payload} https://{server_addr}/api/surveys
```

## Participants
Get, Create, and Delete participants in an activity.
```
GET https://{server_addr}/api/activity/:activity_id/participants

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!再琢磨
POST {payload} https://{server_addr}/api/activity/{activity_id}/participants

DELETE https://{server_addr}/api/activity/:activity_id/participant/:participant_id
```

Get and Update a User's profile
```
GET https://{server_addr}/api/profile

PUT {payload} https://{server_addr}/api/profile 
```