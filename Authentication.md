```
Change log:
1. Registration is made more simple for the user and added ability to verify email and ability of refresh tokens to renew the access tokens.
2. Login process checks are more stringent. Access tokens now expire in 30 minutes.
3. The token check API is now refined.
4. Added API for changepassword, resetpassword, verifyEmail and refresh (token)
(v0.5.0-beta)
5. Added ability to request for new verification link for email.
```

## 1. Registration

* Password must be longer than 6 characters
* Email must be unique
* Accounts with `status: 'Deleted'` will then be permanently deleted. This process occurs as the account email and password are changed to a random string. User is recreated while registration as the email used is no longer a duplicate. Permanently deleted accounts that has email of string in format: `{true random 8 characters string}deleted{id}@upstars.com` cannot not be edited.
* An email will be sent to the user based on the email for them to verify their account. Once verified, their status will be changed to "Pending" from "Unverified"

> Sample response:

```
{
  "token": "eyJhbGciO...(truncated)",
  "refresh":"eyJ...(truncated)"
}
```
### HTTP Request
**Note: Please send the token only through using special headers: Cache-Control: no-cache** and **Pragma: no-cache**

**POST** `http://localhost:3000/api/register`

### Query Parameters

Sample JSON:

```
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
}
```

*Note: This is the minimum to fill up a model without prompting a failure response or error. One will fill in the minimum level during registration to ease the process and to fill in the remaining at a later stage

***
## 2. Login
> Sample request:

```
{ 
  "email": "windows2@gmail.com",
  "password": "password",
}
```
> Sample response:

```
{
    "token": "eyJhbGciO(trunc)",
    "refresh": "eyJh(trunc)"
}
```
### HTTP Request
`POST http://localhost:3000/api/login`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
email     | true    | Used to login to the system
password  | true    | Used to login to the system

***
## 3. Token check (Permanent important feature)

This endpoint is just to check the authenticity of the token. It also initiates the refreshing of the token when it is about to expire (10 mins left or less) or have already expired.

The following example shows how a response would be like if the user has a bad token. Else the `auth` would be true or "expiring" which would prompt the front end to call for a new token ASAP.
> Sample response:

```
{
  "auth": "Status", // (Note: **false** in this case)
  "name": null,
  "roles": null,
  "_id": null,
  "classes": null
}
```

'Status' could be either *true* or *false* or "expiring"
### HTTP Request
**GET** `http://localhost:3000/api/check`

### Query Parameters
Set header **x-access-token** value with the token you want to check.


***
## 4. Forget password

The forget Password function is included in the login page. This is different from the "Change Password" function that is also available to users. The difference being this does not require the `x-access-token` to be sent for verification as well as old passwords.

* Suspended or Deleted users cannot reset their passwords.
* If email or nric does not tally, the user simply cannot change password.
* A 15 character true random string will be stored in the DB called the resetPasswordToken. It is also included in the email for the reset password link embedded for further verifcation.

### HTTP Request
**POST** `http://localhost:3000/api/changepassword`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
email    | true    | email of the user
nric    | true    | nric of the user for added security and verification

***
## 5. Reset password

The reset Password function is available when users click on the link sent in the email. The link is broken down into:
1. The domain name and the path to the related API
2. The reset password token consisting of the user ID (for finding in the DB) and the random 15 byte string.

### HTTP Request
**POST** `http://localhost:3000/api/resetpassword`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | The reset password unique token included in the email link. The front end will process it and send in the necessary details.
password    | true    | The password users hope to reset it to

***
## 6. Verify Email

The API that verifies the email since the link to this API is also included in the email users used to register.
It effectively changes the status from "Unverified" to "Pending" so that SuperAdmin(s) can see and approve them etc

### HTTP Request
**POST** `http://localhost:3000/api/verifyEmail`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | The verify email unique token included in the email link. The front end will process it and send in the necessary details.

***
## 6. Refresh token 

The API that is responsible for refreshing your x-access-token. It accepts the previously provided refresh tokens to verify and generate another access token. If missing, it simply returns an error and front end will choose how to handle such a situation.

* The back end will check the user's status. If it is not Active, it will not return a new token and simply let it expire.

### HTTP Request
**POST** `http://localhost:3000/api/refresh`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
refreshToken     | true    | The verify email unique token included in the email link. The front end will process it and send in the necessary details.

### Response
This shows an example of a working token
```
{
  "status": true,
  "token": "eyjH...(trunc)" // or null if status is false
}
```

## 7. New Verification Link
Calling this API with the correct parameters will send the user a new email with the link to verify his / her email. Both the email address and the NRIC needs to be correct for the email to send, of which if any of them is inaccurate, the user will not receive any emails.

Also, the user must have a status of `Unverified`.

### HTTP Request
**POST** `http://localhost:3000/api/link`

### Query Parameter
Parameter | Required | Description
--------- | ------- | -----------
email     | true    | The user's email
nric      | true    | The user's NRIC

### Response
The response is always empty should both fields are provided regardless of accuracy. This is to protect the confidentiality of the User's account.

