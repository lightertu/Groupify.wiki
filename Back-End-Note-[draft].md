# Bugs Needed To Solve:
1. ~~with the same token, a user can reset other guys' password. The behavior should be redesign.~~
2. ~~the last modified time doesn't change~~
3. ~~user "isdeleted"~~
4. ~~payload for updating user profile isn't dynamic. And "email" cannot change currently. For example:~~
```
{
   name: null, // if doesn't change, set it null
   image: [buffer],
}
```
5. Profile-> "image" hasn't been check.
6. ~~Boundary check -> email, etc.~~
7. ~~Boundary check in createActivityContoller~~
8. error payload
change from a to b
```
{ error: ...}
```
```
{ RequestQuery: "Get ..",
  error: ...
}
```
7. Implement "endDate" function
8. ~~URL check: think further~~
9. delete activity -> delete participants
10. broken json payload will return syntax err
```
// without the right curl brace
{ "name" : "abc"

```