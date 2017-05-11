| Parent Node| Child Node | Http Res| Token |Behavior |Response code|
| -------------     | ------------- |------------- |------------- |------------- |------------- |
| /api/auth         | /resetpassword| post| Yes  | * look for email in database  <br> - Find <br> - Not find| |
| /api/auth         | /resetpassword| post|  No  | | "Unauthorized"|

