| Parent Node| Child Node | Http Res| Response code|
| -------------     | ------------- |------------- |------------- |
| /api/auth         | /resetpassword| post| if token -> look for email in database
| | | | if not token -> "Unauthorized"|
