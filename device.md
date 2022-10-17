Domain used to manage user's devices.

## `device/sync`
- **Method**: POST
- Sync user's device tokens, so it's possible to receive push notifications from the server. 

### Request
- `token`: Device token for Firebase Cloud Messaging.
- `location`: last latitude and longitude of the user.
- `time`: time that the push notification will be sent to the user.
- Example:
```json
{
   "token":"3c469e9d6c5875d37a43f353d4f88e61fcf812c66eee3457465a40b0da4153e0",
   "location":{
      "latitude":"40.109791",
      "longitude":"-88.216558"
   },
   "time":"2022-10-17T17:09:57-03:00"
}
```
### Response
No response body is provided, the following HTTP status are given as result.
- **200**: OK.
- **400**: Request does not match the requirements.
- **500**: Internal error