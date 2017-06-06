Note: we cannot include user_id in the route because it is insecure, to get user id we can get it from JWT (JSON Web Token)

## auth
### login
```
POST    https://{server_addr}/api/auth/login
```

### sign up
```
POST    https://{server_addr}/api/auth/signup
```

### reset password 
```
// [change from POST to PUT ]
PUT    https://{server_addr}/api/auth/resetpassword
```

## activities
Get all the activities of a user, and Create an activity
```
GET     https://{server_addr}/api/activities

POST    https://{server_addr}/api/activities
```

### :activity_id
Get, Delete, Update a particular Activity infomation
```
GET    https://{server_addr}/api/activities/:activity_id

DELETE https://{server_addr}/api/activities/:activity_id

PUT    https://{server_addr}/api/activities/:activity_id
```

#### send email to participants about their GroupNumber and their partners
```
// No payload needed here
POST   https://{server_addr}/api/activities/:activity_id/sendEmail
```

#### lock/unlock group for certain activity
```
// post payload contain the group number to lock
POST https://{server_addr}/api/activities/:activity_id/lockedGroup/

// no payload here, so the ":groupNumber" will represents the group you want to unlock
Delete https://{server_addr}/api/activities/:activity_id/unlockedGroup/:groupNumber
```

#### participants
Get, Create, participants in an activity. **Create participant don't need token**
```
GET    https://{server_addr}/api/activities/:activity_id/participants

// change POST to GET
GET   https://{server_addr}/api/activities/:activity_id/participants/regroup/:algorithmName

POST   https://{server_addr}/api/activities/:activity_id/participants  # possible security issue
```

##### :participant_id         [change participant to participants]
```
// change POST to PUT
PUT   https://{server_addr}/api/activities/:activity_id/participants/:participant_id

DELETE https://{server_addr}/api/activities/:activity_id/participants/:participant_id

// if you want change just the group number
PUT   https://{server_addr}/api/activities/:activity_id/participants/:participant_id/groupNumber
```

##### participants get the survey of one activity without authenticate
```
GET https://{server_addr}/api/activities/:activity_id/participants/survey

```


## surveys
Get and Create Surveys of a user not implemented in MVP
```
// get all the surveys with title, data create, 
GET  https://{server_addr}/api/surveys

//create˛
POST https://{server_addr}/api/surveys
```

### :survey_id
Get, Delete, and Update a particular survey
```
// get one specific survey
GET    https://{server_addr}/api/surveys/:survey_id

// update one spec. survey
PUT    https://{server_addr}/api/surveys/:survey_id

DELETE https://{server_addr}/api/surveys/:survey_id
```

## User

Get and Update a User's profile [modified by Kai Huang in 5/12]
```
//GET https://{server_addr}/api/user/profile
//PUT https://{server_addr}/user/api/profile

GET https://{server_addr}/api/user/profile

PUT https://{server_addr}/api/user/profile
```