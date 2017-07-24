Here holds the endpoints that are exclusive to admin
***
## Change password

Admin is allowed to change password of any user. This can be used as a way to reset user's password

### HTTP Request
`POST http://localhost:3000/api/admin/changePassword`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
userId    | true    | _id of the user
newPassword | true  | the new password for the user
***
## Change user status and roles

This endpoint allows the admin to change the status of a user from Pending to active and set their roles as [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc]

### HTTP Request
`POST http://localhost:3000/api/admin/userStatusPermissions`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
userId    | true    | _id of the user
newStatus | false   | A string to describe the status of the user. Pending users would not have access to most of the functions
newRoles  | false   | An array of roles. Possible roles: [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc]

***
## Show all pending users (who have just signed up)
### HTTP Request
`GET http://localhost:3000/api/admin/pendingUsers`

### Response
1. User Id (for further viewing and checking)
2. User Name (Front end to display)
3. User roles
