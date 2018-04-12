Student is a separate model from the users. Students does not have access to the management system. They are documents of students information which can be updated and changed by admin user.

## Student Schema

```javascript
const StudentSchema = new Schema({
  profile: {
    name: {
      type: String,
      required: true,
      trim: true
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
`GET http://localhost:3000/api/students`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header

## 2. Get students that are not covered in Part 1

This is to display all information of students. The students must have status other than `'Active'` such as `Deleted` or `Suspended`

### HTTP Request
`GET http://localhost:3000/api/otherStudents`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header


## 3. Get single student

This is to display the information of a single student. This is to reduce bandwidth in the case of large student base and you only need information on one student. Regardless of status their information can be retrieved.

*Note: Populated classes would show their status as either `Active` or `Stopped`. Front end should proceed and sort them individually.

### HTTP Request
`GET http://localhost:3000/api/students/:id`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
id        | true    | _id of the student

## 4. Add student particulars

This endpoint allows create student document. The default status of a student is `Active`

### HTTP Request
`POST http://localhost:3000/api/students`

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
`PUT http://localhost:3000/api/students`

### Query Parameters

Refer to schema above and studentId and token. It has the exact same as student creation. Other than that, the field `status` is compulsory and additional

Sample:
{

...The one in [Add student](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#query-parameters-2),

status: 'Suspended'

}


## 6. Delete student

This endpoint soft removes a student model. Moreover there are a few functions to be elaborated in the deletion process wiki.

### HTTP Request
`DELETE http://localhost:3000/api/students`

### Query Parameters

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
studentId  | true     | The _id of the student document.

Sample: (JSON)
```
{
	"studentId": ["5a124ef40b71de2444f5e55c", "5a124ef40b71de2444f5e55a", "and many more..."]
}
```