## 1. Registration

* Password must be longer than 6 characters
* Email must be unique
* Accounts with `status: 'Deleted'` will then be permanently deleted. This process occurs as the account email and password are changed to a random string. User is recreated while registration as the email used is no longer a duplicate. All accounts can be restored but permanently deleted accounts that has email of string in format: `{true random 8 characters string}deleted{id}@upstars.com` cannot not be edited.

> Sample response:

```json
{
  "status": "success",
  "token": "eyJhbGciO...(truncated)",
  "user": {
    "_id": "593aade537b3456c90e510e8",
    "name": "YuujinA",
    "roles": [
      "Tutor"
    ],
    "email": "aaa@aaa.com"
  }
}
```
### HTTP Request
**Note: Please send the token only through using special headers: Cache-Control: no-cache** and **Pragma: no-cache**

`POST http://localhost:3000/api/register`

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

*Note: This is the minimum to fill up a model without prompting a failure response or error. One could either fill in the minimum level during registration (to ease the process and to fill in the remaining at a later stage) or to fill in everything.

## 2. Login
> Sample request:

```json
{ 
  "email": "windows2@gmail.com",
  "password": "password",
}
```
> Sample response:

```
{
    "token": "eyJhbGciO(trunc)",
    "_id": "5a1111574f52053930820a42",
    "email": "windows2@gmail.com",
    "roles": [
        "Tutor",
        "Admin",
        "SuperAdmin"
    ],
    "name": "Admin1"
}
```
### HTTP Request
`POST http://localhost:3000/api/login`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
email     | true    | Used to login to the system
password  | true    | Used to login to the system

## 3. Token check (Temp solution until the access token and refresh token schemes are completed)

This endpoint is just to check the authenticity of the token.

> Sample response:

```json
{
  "auth": _'Status'_
}
```

'Status' could be either *true* or *false*
### HTTP Request
`GET http://localhost:3000/api/check`

### Query Parameters
Set header **x-access-token** value with the token you want to check.