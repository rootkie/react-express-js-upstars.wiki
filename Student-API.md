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

    contactNumber: {
      type: Number,
      required: true
    },

    dob: {
      type: Number,
      required: true
    },

    address: {
      type: String,
      required: true
    },

    gender: {
      type: String,
      required: true,
      enum: ['M', 'F'],
    },

    nationality: {
      type: String,
      required: true
    },

    schoolType: {
      type: String,
      enum: ['Primary', 'Secondary'],
      default: 'Primary'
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
      enum: ['MOE', 'Mendaki', 'Others', 'None']
  }],

    tuition: [{
      type: String,
      enum: ['CDAC', 'Mendaki', 'Private', 'None']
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
    default: 'Active'
  }

}, {
  timestamps: true,
  minimize: false
})
```

## Get students

This is to display all information of students.

### HTTP Request
`GET http://localhost:3000/api/students`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header


## Get single student

This is to display the information of a single student. This is to reduce bandwidth in the case of large student base and you only need information on one student.

### HTTP Request
`GET http://localhost:3000/api/students/:id`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
id        | true    | _id of the student

## Add student particulars

This endpoint allows create student document.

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
		"schoolType": "Primary",
		"schoolName": "HCI"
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
	}
}
```
 - Note: Only profile object is compulsory. The rest are optional. Admin is only limited (by backend) when a token that has admin rights is provided.

## Edit student particulars

This endpoint allows create and edit of student document.

### HTTP Request
`PUT http://localhost:3000/api/students`

### Query Parameters

Refer to schema above and studentId and token.


## Delete student

This endpoint permanently remove a student document

### HTTP Request
`DELETE http://localhost:3000/api/students`

### Query Parameters

Parameter  | Required | Description
---------  | -------  | -----------
token      | true     | Obtained from login or register.
studentId  | true     | The _id of the student document.