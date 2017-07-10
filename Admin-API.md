Here holds the endpoints that are exclusive to admin

## Change password

Admin is allowed to change password of any user. This can be used as a way to reset user's password

### HTTP Request
`POST http://localhost:3000/api/admin/adminChangePassword`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
userId    | true    | _id of the user
newPassword | true  | the new password for the user

## Change user status and roles

This endpoint allows the admin to change the status of a user from Pending to active and set their roles as [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc]

### HTTP Request
`POST http://localhost:3000/api/admin/changeUserStatusAndPermissions`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
userId    | true    | _id of the user
newStatus | false   | A string to describe the status of the user. Pending users would not have access to most of the functions
newRoles  | false   | An array of roles. Possible roles: [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc]
