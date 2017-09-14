## Registration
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
`POST http://localhost:3000/api/register`

### Query Parameters

Parameter | Required | Description
--------- | ------- | -----------
email     | true    | Used to login to the system
password  | true    | Used to login to the system
name      | true    | The displayed name



## Authentication
> Sample request:

```json
{ 
  "email": "a@a.com",
  "password": "a",
}
```
> Sample response:

```json
{
  "token": "eyJhbGciO...(truncated)",
  "user": {
    "_id": "5913271185c3ea1cdd425b65",
    "firstName": "a",
    "lastName": "a",
    "role": "Member",
    "email": "a@a.com"
  },
  "status": "success"
}
```
### HTTP Request
`POST http://localhost:3000/api/login`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
email     | true    | Used to login to the system
password  | true    | Used to login to the system

## Token check

This endpoint is just to check the authenticity of the token.

> Sample response:

```json
{
  "auth": false
}
```

### HTTP Request
`GET http://localhost:3000/api/check`

### Query Parameters
Set header **x-access-token** value with the token you want to check.