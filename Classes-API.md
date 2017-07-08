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

## Get All Classes
This end point retrieves all classes with all information and the newly created classes are the top entries.

### HTTP Request
`GET http://localhost:3000/api/admin/getClasses`
### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register.



## Get Class by ID
This end point allows you get the information on a single class by id
### HTTP Request
`GET http://localhost:3000/api/admin/getClass/:id`
Example:
`GET http://localhost:3000/api/admin/getClass/5e0c1271185c3ea1cdd425b65`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register.
id        | true    | The id of the class you are querying



## Add or Edit Class

This end point allows you to add or edit a class description. Just populate the required fields. If you do not wish to change any field, do not include it in your json request. If you want to clear a field, makes the value of the field "" instead of null.

### HTTP Request
`POST http://localhost:3000/api/admin/addEditClass`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
className  | true     | The name of the class. If the class name exists, you would be updating the class. If the class name does not exist, you would create a new class.
classType  | true     | It can be "Tuition" or "Enrichment".
venue      | true     | Just a string to describe the place where lessons take place
dayAndTime | true     | Just a string to indicate the schedule of lessons
startDate  | true     | The first day of lesson. Please enter in the format of DD/MM/YYYY. e.g 16/02/2017



## Add Student To Class

This end point allows you to add multiple or a single student to a single class.

### HTTP Request
`POST http://localhost:3000/api/admin/addStudentsToClass`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The id of the class.
studentIds | true     | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']



## Delete Students From Class

This end point allows you to delete students from a class

### HTTP Request
`POST http://localhost:3000/api/admin/deleteStudentsFromClass`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The id of the class.
studentIds  | true    | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']

## Add Users/Tutors To Class

This end point allows you to add users to a single class.

### HTTP Request
`POST http://localhost:3000/api/admin/addUsersToClass`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentids)



## Delete Users/Tutors From Class

This end point allows you to delete users from a class

### HTTP Request
`POST http://localhost:3000/api/admin/deleteUsersFromClass`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentids)

## Assign External Personnel To Class

This end point allows you to create or edit an existing external personnel and adding them to a class.

### HTTP Request
`POST http://localhost:3000/api/admin/assignExternalPersonnelToClass`

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
name       | true     | The name of the external personnel
nric       | true     | The NRIC of the external personnel. It has to be unique.
organisation| false   | The organisation the person represent.
relationTo | false    | Student or Volunteer or ""
nameOfRelatedPersonnel| false | The name of the person that is related to the external personnel


## Remove External Personnel From Class

This end point allows you to remove an external personnel from the class. Note this does not delete the information of the external personnel.

### HTTP Request
`POST http://localhost:3000/api/admin/removeExternalPersonnelFromClass`

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
externalId | true     | The _id of the external personnel (NOT NRIC)