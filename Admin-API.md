Here holds the endpoints that are exclusive to superAdmin. All endpoints here require the token to confirm one is a superAdmin
***
## 1. Change password

Admin is allowed to change password of any user. This can be used as one of the 2 ways to reset a user's password. However, for security purposes, the admin cannot change the password of `Deleted` users or `PermaDeleted` users even if their _id and emails can be retrieved via unofficial means.

### HTTP Request
`POST http://localhost:3000/api/admin/changePassword`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header.
userId    | true    | _id of the user
newPassword | true  | the new password for the user
***
## 2. Change user status and roles

1. This endpoint allows the admin to change the status of a user from Pending to Active and set their roles as [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc].

2. API could permit one to change User Status to and fro `Suspended` and `Deleted`. For mass deletion for spring cleaning, please use the [DELETE API](https://github.com/rootkie/react-express-js-upstars/wiki/Admin-API/_edit#mass-deletion-of-users).

### HTTP Request
`POST http://localhost:3000/api/admin/userStatusPermissions`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
userId    | true    | _id of the user
newStatus | false   | A string to describe the status of the user. Pending users would not have access to most of the functions
newRoles  | false   | An array of roles. Possible roles: [Superadmin, Admin, Mentor, Supervisor, Volunteer, Adhoc]

The response is a new token that is quite useless and used for debugging and confirming at the moment.
***
## 3. Show all pending users (who have just signed up)
### HTTP Request
`GET http://localhost:3000/api/admin/pendingUsers`

### Response (Sample)
```
{
    "users": [
        {
            "_id": "5a23c38802e5572184176bb1",
            "email": "windowstest@gmail.com",
            "roles": [
                "Tutor"
            ],
            "profile": {
                "name": "Batman1"
            }
        },
        {
            "_id": "5a23e392c69db63be4984cc7",
            "email": "windows@gmail.com",
            "roles": [
                "Tutor"
            ],
            "profile": {
                "name": "Batman2"
            }
        }
    ]
}
```

***
## 4. Get Suspended and Deleted users
This 2 endpoints retrieve the suspended and deleted users list for admin to perform further actions respectively

* Suspended: `http://localhost:3000/api/admin/suspended`
* Deleted: `http://localhost:3000/api/admin/deleted`

### Response
The response are similar to the API used to retrieve [pending users](https://github.com/rootkie/react-express-js-upstars/wiki/Admin-API/_edit#show-all-pending-users-who-have-just-signed-up).

***
##  5. Mass deletion of users
The superAdmin might want to perform a large deletion. If this is not required we can edit it away. Here just for convenience in case needed.

### Request (Sample)
Link: `http://localhost:3000/api/admin/multipleUserDelete`
```
{
	"userId": ["5a23e47775822d4e7c7a69a4", "321983831831931938122", "and many more..."]
}
```

The response would tell you the number that is successfully deleted. If a deletion request is sent to an already "deleted" user, the next request would have a response that the user requested does not exist.

## 6. User registration
An API for instant user creation that has the status of `'Active'` instead of `'Pending'` when registering through the usual method.

### Request
`http://localhost:3000/api/admin/user`

### Response
The response has exactly the same requirements as a usual registration with the exception that one could assign roles to this user. Follow the sample format as all it requires is these information. Nothing else. The rest can be updated later.

``` (sample)
{	
	"email": "windows2@gmail.com",
	"password": "password",
	"profile": {
		"name": "John Titor",
		"gender": "M",
		"dob": 20202002,
		"nationality": "SG",
		"nric": "T028281H",
		"address": "123 TKK 456",
		"postalCode": 123123,
		"homephone": 999999,
		"handphone": 999999,
		"schoolName": "ProSchool",
		"schoolClass": "18S77",
		"schoolLevel": "Secondary"
	},
	"commencementDate": 20180101,
	"exitDate": 20180701,
	"preferredTimeSlot": "Everyday"
        "roles": ["Admin", "Tutor"]
}
```
