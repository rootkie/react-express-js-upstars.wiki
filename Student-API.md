Student is a separate model from the users. Students does not have access to the management system. They are documents of students information which can be updated and changed by admin or above user.

```
Change log:
1. Added 2 responsive API routes for students (Active) and otherStudents (other status)
2. Change Models to allow indexing for important details
```

## Student Schema

```javascript
const StudentSchema = new Schema({
  profile: {
    name: {
      type: String,
      required: true,
      trim: true,
      index: true
    },

    icNumber: {
      type: String,
      unique: true,
      required: true,
      trim: true
    },

    dob: {
      type: Date,
      required: true
    },

    address: {
      type: String,
      required: true
    },

    gender: {
      type: String,
      required: true,
      enum: ['M', 'F']
    },

    nationality: {
      type: String,
      required: true
    },

    classLevel: {
      type: String,
      required: true
    },

    schoolName: {
      type: String,
      required: true
    }
  },

  father: {
    name: {
      type: String
    },
    icNumber: {
      type: String,
      trim: true
    },
    nationality: {
      type: String
    },
    contactNumber: {
      type: Number
    },
    email: {
      type: String,
      trim: true
    },
    occupation: {
      type: String
    },
    income: {
      type: Number
    }
  },

  mother: {
    name: {
      type: String
    },
    icNumber: {
      type: String
    },
    nationality: {
      type: String
    },
    contactNumber: {
      type: Number
    },
    email: {
      type: String,
      trim: true
    },
    occupation: {
      type: String
    },
    income: {
      type: Number
    }
  },

  otherFamily: [{
    _id: false,
    name: {
      type: String
    },
    relationship: {
      type: String
    },
    age: {
      type: Number
    }
  }],

  misc: {
    fas: [{
      type: String,
      enum: ['MOE', 'Mendaki', 'Others', 'FSC', 'None'],
      default: ['None']
    }],

    fsc: {
      type: String
    },

    tuition: [{
      type: String,
      enum: ['CDAC', 'Mendaki', 'Private', 'None'],
      default: ['None']
    }],

    academicInfo: [{
      _id: false,
      year: {
        type: Number
      },
      term: {
        type: Number
      },
      english: {
        type: Number
      },
      math: {
        type: Number
      },
      motherTongue: {
        type: Number
      },
      science: {
        type: Number
      },
      overall: {
        type: Number
      }
    }]
  },

  classes: [{
    type: Schema.ObjectId,
    ref: 'Class'
  }],

  admin: {
    interviewDate: {
      type: Date
    },
    interviewNotes: {
      type: String
    },
    commencementDate: {
      type: Date
    },
    adminNotes: {
      type: String
    },
    exitDate: {
      type: Date
    },
    exitReason: {
      type: String
    }
  },

  status: {
    type: String,
    default: 'Active',
    required: true
  }

}, {
  timestamps: true,
  minimize: false
})

```

## 1. Get students

This is to display all information of students. The students must have status `'Active'` and not `Deleted` or `Suspended`

### HTTP Request
**GET** `http://localhost:3000/api/students`

### Response
```json
{
    "students":[
        {
            "profile":{
                "name":"seewithoutacdemicinfo",
                "icNumber":"Certainlyafreshicnumberthatisnotduplicated",
                "dob":"2017-07-01T16:00:00.000Z",
                "gender":"M"
            },
            "_id":"597c76e16b88c64e1f01d3a6"
        },
        {
            "profile":{
                "name":"final",
                "icNumber":"finalt",
                "dob":"2017-07-08T16:00:00.000Z",
                "gender":"M"
            },
            "_id":"597ca945b1e5100a320d289f"
        },
        {
            "profile":{
                "gender":"M",
                "dob":"2017-07-29T15:29:11.643Z",
                "icNumber":"dankemsfjkl",
                "name":"newdank"
            },
            "_id":"597ca9dfb1e5100a320d28a1"
        }
    ]
}
```

***
## 2. Get students that are not covered in Part 1

This is to display all information of students. The students must have status other than `'Active'` such as `Deleted` or `Suspended`

### HTTP Request
**GET** `http://localhost:3000/api/otherStudents`

### Response
```json
{
    "students":[
        {
            "profile":{
                "name":"addNew",
                "icNumber":"Saass22D",
                "dob":"2018-04-02T16:00:00.000Z",
                "gender":"F"
            },
            "status":"Deleted",
            "_id":"5ac4c511bd9e68308bcabdcd"
        }
    ]
}
```

***
## 3. Get single student

This is to display the information of a single student. This is to reduce bandwidth in the case of large student base and you only need information on one student. Regardless of status their information can be retrieved.

*Note: Populated classes would show their status as either `Active` or `Stopped`. Front end should proceed and sort them individually.

### HTTP Request
**GET** `http://localhost:3000/api/students/:id`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
id        | true    | _id of the student

### Response
```json
{
    "student":{
        "profile":{
            "name":"final",
            "icNumber":"finalt",
            "dob":"2017-07-08T16:00:00.000Z",
            "address":"1",
            "gender":"M",
            "nationality":"1",
            "classLevel":"1",
            "schoolName":"1"
        },
        "father":{
            "name":"1",
            "icNumber":"1",
            "nationality":"citizen",
            "contactNumber":1,
            "email":"1@3.2",
            "occupation":"1",
            "income":11
        },
        "mother":{
            "name":"1",
            "icNumber":"1",
            "nationality":"citizen",
            "contactNumber":1,
            "email":"1@1.21",
            "occupation":"1",
            "income":1
        },
        "misc":{
            "fas":[
                "MOE",
                "Mendaki"
            ],
            "tuition":[

            ],
            "academicInfo":[

            ]
        },
        "admin":{

        },
        "classes":[
            {
                "status":"Active",
                "_id":"598095aa9d45460de3767106",
                "className":"16S67: DO NOT DELETED"
            },
            {
                "status":"Active",
                "_id":"5981d01d23b9b068b184dd0c",
                "className":"dabj"
            },
            {
                "status":"Active",
                "_id":"5a8539855cb603284762bae5",
                "className":"Testsss"
            },
            {
                "status":"Active",
                "_id":"5a8538d45cb603284762bae4",
                "className":"Hawk Coy"
            }
        ],
        "status":"Active",
        "otherFamily":[

        ],
        "_id":"597ca945b1e5100a320d289f",
        "__v":0
    }
}
```

***
## 4. Add student particulars

This endpoint allows create student document. The default status of a student is `Active`

### HTTP Request
**POST** `http://localhost:3000/api/students`

### Query Parameters

The full complete student model in JSON:
```
{
	"profile": {
		"name": "StudentWhoStudyHard",
		"icNumber": "S9999995A",
		"contactNumber": 123,
		"dob": "2017-01-01T00:00:00.000Z",
		"address": "Blk 999",
		"gender": "F",
		"nationality": "SG",
		"classLevel": "P3",
		"schoolName": "ABC"
	},
	"father": {
		"name": "Father1",
		"icNumber": "S8888888C",
		"nationality": "SG",
		"contactNumber": 92292292,
		"email": "father@email.com",
		"occupation": "Manager",
		"income": 5500
	},
	"mother": {
		"name": "Mother1",
		"icNumber": "S2888888C",
		"nationality": "SG",
		"contactNumber": 93292292,
		"email": "mother@email.com",
		"occupation": "Housewife",
		"income": 0
	},
	"otherFamily": [{
		"name": "Sister1",
		"relationship": "Sister",
		"age": 12
	}],
	"misc": {
		"fas": ["MOE"],
		"tuition": ["CDAC"],
		"academicInfo": [{
			"year": 2016,
			"term": 1,
			"english": "90",
			"math": "90",
			"science": "90",
			"motherTongue": "90",
			"overall": "360"
		}]
		
	},
	"admin": {
		"adminNotes": "Yeah, passed the interview well. Industrious, ingenious and capable student",
		"interviewDate": "2017-01-01T00:00:00.000Z",
		"interviewNotes": "Yeah that girl is good!",
		"commencementDate": "2017-01-01T00:00:00.000Z",
		"exitDate": "2017-01-01T00:00:00.000Z",
		"exitReason": ""
	},
        "captchaCode": "03AJIzXZ4X_OX48vCtzimqB-yf-..."
}
```
 - Note: Only profile object is compulsory. The rest are optional. Admin field is only allowed (by back-end) when a token that has admin rights is provided (or simply ignored during an instance of insufficient rights)

## 5. Edit student particulars

This endpoint allows create and edit of student document.

### HTTP Request
**PUT** `http://localhost:3000/api/students`

### Query Parameters

Refer to schema above and studentId and token. It has the exact same as student creation.

Sample:
{

...The one in [Add student](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#query-parameters-2),

status: 'Suspended'

}


## 6. Delete student

This endpoint soft removes a student model. Moreover there are a few functions to be elaborated in the deletion process wiki.

### HTTP Request
**DELETE** `http://localhost:3000/api/students`

### Query Parameters

Parameter  | Required | Description
---------  | -------  | -----------
studentId  | true     | The _id of the student document.

Sample: (JSON)
```
{
	"studentId": ["5a124ef40b71de2444f5e55c", "5a124ef40b71de2444f5e55a", "and many more..."]
}
```
***
## 7. Get students (Responsive - NEW)

This is to display specific information of students whose name are searched in real-time. The students must have status `'Active'` and not `Deleted` or `Suspended`. This function is **Case Insensitive**.

### HTTP Request
**GET** `http://localhost:3000/api/studentsResponsive/:name`

### Response (Example of searching name === 'se')
```json
{
    "studentsFiltered":[
        {
            "profile":{
                "name":"seewithoutacdemicinfo"
            },
            "_id":"597c76e16b88c64e1f01d3a6"
        }
    ]
}
```

***
## 8. Get otherStudents (Responsive - NEW)

This is to display specific information of students whose name are searched in real-time. The students must have status not equal to `'Active'` such as `Deleted` or `Suspended`. This function is **Case Insensitive**.

### HTTP Request
**GET** `http://localhost:3000/api/otherStudentsResponsive/:name`

### Response (Example of searching name === 'a')
```json
{
    "studentsFiltered":[
        {
            "profile":{
                "name":"Andy Chan"
            },
            "_id":"5ac4c511bd9e68308bcabdcd"
        }
    ]
}
```
