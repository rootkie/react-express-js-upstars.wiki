# Classes
Most of the end points here need a token.

Token can be stored in request body using json `{ "token":"jsadifjiasdjifjdsi" }`.

token can be stored in `x-access-token:jsadifjiasdjifjdsi` header as well.

```
Change log:
1. More filtering for getAll function in classes. Refer to it for more information.
2. Added Status for classes.
3. Remove support for external users, since they might as well be a user with less permissions.
(0.5.0-beta)
4. Added ability to clone a class as required by the organisation
```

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
  }],
  status: {
    type: String,
    default: 'Active',
    required: true
  }
```

***
## 1. Get All Classes
This end point retrieves all classes with all information and the newly created classes are the top entries. It is sorted to both `Active` and `Stopped` classes.

### HTTP Request
**GET** `http://localhost:3000/api/class`

### Sample Response
```
{
    "activeClasses":[
        {
            "status":"Active",
            "_id":"5a8538d45cb603284762bae4",
            "className":"Hawk Coy",
            "classType":"Tuition",
            "venue":"BMTC Sch 2",
            "dayAndTime":"Everyday",
            "__v":0
        },
        {
            "status":"Active",
            "_id":"5a8539855cb603284762bae5",
            "className":"Testsss",
            "classType":"Tuition",
            "venue":"s",
            "dayAndTime":"sss",
            "__v":0
        }
    ],
    "stoppedClasses":[]
}
```

***
## 2. Get Class by ID
This end point allows you get the information on a single class by id
### HTTP Request
**GET** `http://localhost:3000/api/class/:id`
Example:
`http://localhost:3000/api/class/5a8539855cb603284762bae5`

### Query URI Parameters
Parameter | Required | Description
--------- | ------- | -----------
id        | true    | The id of the class you are querying

### Sample Response
```
{
    "class":{
        "students":[
            {
                "profile":{
                    "name":"final"
                },
                "_id":"597ca945b1e5100a320d289f"
            }
        ],
        "users":[
            {
                "profile":{
                    "name":"Admin"
                },
                "_id":"59c65c7d860b5d3fce0096b2"
            }
        ],
        "externalPersonnel":[],
        "status":"Active",
        "_id":"5a8539855cb603284762bae5",
        "className":"Testsss",
        "classType":"Tuition",
        "venue":"s",
        "dayAndTime":"sss",
        "startDate":"2018-02-17T07:40:16.000Z",
        "__v":0
    }
}
```

***
## 3. Add Class

This end point allows you to add a class. The className and dayAndTime has to be unique.

### Sample Input
```json
{
    "className":"Math Class batch 72th 2018",
    "classType":"Tuition",
    "venue":"somewhere",
    "dayAndTime":"wednesday",
    "startDate":"2017-07-03T16:00:00.000Z"
}
```

### HTTP Request
**POST** `http://localhost:3000/api/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
className  | true     | The name of the class. If the class name exist, you will be prompted an error. Best to add unique verifies such as year or batch to it.
classType  | true     | It can be "Tuition" or "Enrichment".
venue      | true     | Just a string to describe the place where lessons take place
dayAndTime | true     | Just a string to indicate the schedule of lessons
startDate  | true     | The first day of lesson. Please enter in the format of YYYYMMDD . e.g 20170216

***
## 4. Edit Class

This end point allows you to edit anything about a class. The most important features includes:
* Editing the class location or time
* Editing the status
* The process of deletion would be explained in another wiki page
* Since status is involved, only superAdmin is allowed this function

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
**PUT** `http://localhost:3000/api/class`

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

***
## 5. Add Student To Class

This end point allows you to add multiple or a single student to a single class.
* This works both way of adding students to class and class to student profile. So that 2 way data is binded and grouped (similarly to linking / SQL Joins)

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "studentIds": ["591062e9edea5d1ce9fef38d","596cc65b31d23ba8ca74ed5c"]
}
```

### HTTP Request
**POST** `http://localhost:3000/api/students/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
classId    | true     | The id of the class.
studentIds | true     | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']

***
## 6. Delete Students From Class

This end point allows you to perform soft deletion students from a class.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "studentIds": ["591062e9edea5d1ce9fef38d","596cc65b31d23ba8ca74ed5c"]
}
```

### HTTP Request
**DELETE** `http://localhost:3000/api/students/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
classId    | true     | The id of the class.
studentIds  | true    | an array of ids of students. E.g. ["studentid1","studentid2"]. Even if it's just one student, put it in an array like ['studentid']

***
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
**POST** `http://localhost:3000/api/users/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentIds)

***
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
**DELETE** `http://localhost:3000/api/users/class`

### Query Parameters
Parameter  | Required | Description
---------  | -------  | -----------
classId    | true     | The _id of the class.
userIds    | true     | The ids of the user. (refer to top, similar to studentids)

## 9. Assign External Personnel To Class (NOT USED, likely to be deprecated)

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
**POST** `http://localhost:3000/api/external/class`

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
classId    | true     | The _id of the class.
name       | true     | The name of the external personnel
nric       | true     | The NRIC of the external personnel. It has to be unique.
organisation| false   | The organisation the person represent.
relationTo | false    | Student or Volunteer or ""
nameOfRelatedPersonnel| false | The name of the person that is related to the external personnel


## 10. Remove External Personnel From Class (NOT USED, likely to be deprecated)

This end point allows you to remove an external personnel from the class. Note this does not delete the information of the external personnel.

### Sample Input

```json
{
    "classId":"59098787aa54171143d3f3ae",
    "externalId":"596d892031d23ba8ca74f3a7"
}
```

### HTTP Request
**DELETE** `http://localhost:3000/api/external/class`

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

### Request API
**DELETE** `http://localhost:3000/api/class`

## 12. Clone a Class

This API allows an admin to clone a class in a new year. The class will be quick and automatically adds a "Clone" word at the back of the class name. The admin will then receive a link to visit and update the class accordingly.

### HTTP Request
**GET** `http://localhost:3000/api/class/clone/:id`