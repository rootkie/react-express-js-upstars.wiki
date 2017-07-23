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

Refer to schema above and remember your token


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