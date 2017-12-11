# Classes
Most of the end points here need a token.

Token can be stored in request body using json `{ "token":"jsadifjiasdjifjdsi" }`.

token can be stored in `x-access-token:jsadifjiasdjifjdsi` header as well.

## Class Schema
```javascript
  className: {
    type: String,
    required: true
  },
  classType: {
    type: String,
    enum: ['Tuition','Enrichment'],
    require: true
  },
  venue: {
    type: String,
    require: true
  },
  dayAndTime: {
    type: String,
    require: true
  },
  startDate: {
    type: Date,
    require: true
  },
  // Refs to other models
  students: [{
    type: Schema.ObjectId,
    ref: 'Student'
  }],
  users: [{
    type: Schema.ObjectId,
    ref: 'User'
  }],
  externalPersonnel: [{
    type: Schema.ObjectId,
    ref: 'External'
  }]
```

## 1. Get All Classes
This end point retrieves all classes with all information and the newly created classes are the top entries. It is sorted to both `Active` and `Stopped` classes.

### HTTP Request
`GET http://localhost:3000/api/class`
### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register.



## 2. Get Class by ID
This end point allows you get the information on a single class by id
### HTTP Request
`GET http://localhost:3000/api/class/:id`
Example:
`GET http://localhost:3000/api/class/5e0c1271185c3ea1cdd425b65`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register.
id        | true    | The id of the class you are querying



## 3. Add Class

This end point allows you to add a class. The className and dayAndTime has to be unique.

### Sample Input
```json
{
    "className":"an awesome new class2",
    "classType":"Tuition",
    "venue":"somewhere",
    "dayAndTime":"wednesday",
    "startDate":"2017-07-03T16:00:00.000Z"
}
```

### HTTP Request
`POST http://localhost:3000/api/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
className  | true     | The name of the class. If the class name exists, you would be updating the class. If the class name does not exist, you would create a new class.
classType  | true     | It can be "Tuition" or "Enrichment".
venue      | true     | Just a string to describe the place where lessons take place
dayAndTime | true     | Just a string to indicate the schedule of lessons
startDate  | true     | The first day of lesson. Please enter in the format of YYYYMMDD . e.g 20170216

## 4. Edit Class

This end point allows you to edit anything about a class. The most important features includes:
* Editing the class location or time
* Editing the status
* The process of deletion would be explained in another wiki page

### Sample Input
```json
{
    "classId":"596c7193f9801c5ea3582dd5",
    "className":"an awesome new class2",
    "classType":"Enrichment",
    "venue":"somewhere",
    "dayAndTime":"wednesday",
    "startDate":"2017-01-01T00:00:00.000Z",
    "status": "Stopped"
}
```

### HTTP Request
`PUT http://localhost:3000/api/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | _id of the class you are trying to edit
className  | true     | The name of the class. If the class name exists, you would be updating the class. If the class name does not exist, you would create a new class.
classType  | true     | It can be "Tuition" or "Enrichment".
venue      | true     | Just a string to describe the place where lessons take place
dayAndTime | true     | Just a string to indicate the schedule of lessons
startDate  | true     | The first day of lesson. Please enter in ISODATE format.

## 5. Add Student To Class

This end point allows you to add multiple or a single student to a single class.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "studentIds": ["591062e9edea5d1ce9fef38d","596cc65b31d23ba8ca74ed5c"]
}
```

### HTTP Request
`POST http://localhost:3000/api/students/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The id of the class.
studentIds | true     | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']



## 6. Delete Students From Class

This end point allows you to delete students from a class

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "studentIds": ["591062e9edea5d1ce9fef38d","596cc65b31d23ba8ca74ed5c"]
}
```

### HTTP Request
`DELETE http://localhost:3000/api/students/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The id of the class.
studentIds  | true    | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']

## 7. Add Users/Tutors To Class

This end point allows you to add users to a single class.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "userIds": ["596cd142274ebd6d526bd664","596ccd390d32ad690af845c9"]
}
```

### HTTP Request
`POST http://localhost:3000/api/users/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentids)



## 8. Delete Users/Tutors From Class

This end point allows you to delete users from a class

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "userIds": ["596cd142274ebd6d526bd664","596ccd390d32ad690af845c9"]
}
```

### HTTP Request
`DELETE http://localhost:3000/api/users/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentids)

## 9. Assign External Personnel To Class

This end point allows you to create or edit an existing external personnel and adding them to a class.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "name":"jon snow",
    "nric":"s0987654334567G",
    "organisation":"night watch",
    "nameOfRelatedPersonnel":"sansa stark",
    "relationTo":"Student"
}
```
### HTTP Request
`POST http://localhost:3000/api/external/class`

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
name       | true     | The name of the external personnel
nric       | true     | The NRIC of the external personnel. It has to be unique.
organisation| false   | The organisation the person represent.
relationTo | false    | Student or Volunteer or ""
nameOfRelatedPersonnel| false | The name of the person that is related to the external personnel


## 10. Remove External Personnel From Class

This end point allows you to remove an external personnel from the class. Note this does not delete the information of the external personnel.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "externalId":"596d892031d23ba8ca74f3a7"
}
```

### HTTP Request
`DELETE http://localhost:3000/api/external/class`

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
externalId | true     | The _id of the external personnel (NOT NRIC)

## 11. Delete Class (Soft delete)
There are only soft delete function. This function allows for mass deletion of class by simply keying in an array of classes. Their individual status would be changed to `'Stopped'`

### Request
```
{
	"classId": ["5a16c17e2cbf6e2e4cea545a", "and many more if needed"]
}
```