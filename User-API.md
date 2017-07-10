# User API

Users includes super admin, admin, advisors, volunteers. Basically anyone who has access to the back-end system. They are differentiated by the roles field which is returned when the user logs in. The permissions are role based and status based. A pending user technically does not have any permissions other than editing his own information and wait for approval. 

## User Schema
```javascript
const UserSchema = new Schema({
  email: {
    type: String,
    lowercase: true,
    unique: true,
    trim: true,
    required: true
  },

  password: {
    type: String,
    required: true
  },
  profile: {
    name: {
      type: String,
      trim: true,
      required: true
    },

    dob: {
      type: Date,
      required: true
    },

    gender: {
      type: String,
      enum: ['M', 'F'],
      required: true
    },

    nationality: {
      type: String,
      required: true
    },

    nric: {
      type: String,
      trim: true,
      required: true
    },

    address: {
      type: String,
      required: true
    },

    postalCode: {
      type: Number,
      required: true
    },

    handphone: {
      type: Number,
      required: true
    },

    homephone: {
      type: Number,
      required: true
    },

    schoolName: {
      type: String,
      required: true
    },

    schoolLevel: {
      type: String,
      required: true
    },

    schoolClass: {
      type: String,
      required: true
    },
  },

  father: {
    name: {
      type: String
    },
    occupation: {
      type: String
    },
    email: {
      type: String,
      trim: true
    }
  },

  mother: {
    name: {
      type: String
    },
    occupation: {
      type: String
    },
    email: {
      type: String,
      trim: true
    }
  },

  misc: {
    hobbies: { // array of hobbies
      type: [String]
    },

    careerGoal: {
      type: String
    },

    formalEducation: [{
      _id: false,
      dateFrom: { // MMYYYY
        type: Date
      },
      dateTo: {
        type: Date
      },
      school: {
        type: String
      },
      highestLevel: {
        type: String
      }
    }],

    coursesSeminar: [{
      _id: false,
      year: { // YYYY only
        type: Date
      },
      courseAndObjective: {
        type: String
      }
      }],

    achievements: [{
      _id: false,
      dateFrom: { // MMYYYY
        type: Date
      },
      dateTo: {
        type: Date
      },
      organisation: {
        type: String
      },
      description: {
        type: String
      }
    }],

    cca: [{
      _id: false,
      dateFrom: { // MMYYYY
        type: Date
      },
      dateTo: {
        type: Date
      },
      organisation: {
        type: String
      },
      rolePosition: {
        type: String
      }
    }],

    cip: [{
      _id: false,
      dateFrom: { // MMYYYY
        type: Date
      },
      dateTo: {
        type: Date
      },
      organisation: {
        type: String
      },
      rolePosition: {
        type: String
      }
    }],

    workInternExp: [{
      _id: false,
      dateFrom: { // MMYYYY
        type: Date
      },
      dateTo: {
        type: Date
      },
      organisation: {
        type: String
      },
      rolePosition: {
        type: String
      }
    }],

    competence: [{
      _id: false,
      languages: [{
        type: String,
      }],
      subjects: [{
        type: String,
      }],
      interests: [{
        type: String
      }]
    }],

    purposeObjectives: {
      type: String
    },

    developmentGoals: {
      type: String
    }
  },

  commencementDate: {
    type: Date,
    required: true
  },

  exitDate: {
    type: Date,
    required: true
  },

  preferredTimeSlot: [{
    type: String,
    required: true
  }],

  status: {
    type: String,
    default: 'Pending',
    required: true
  },

  roles: {
    type: [String],
    required: true,
    // enum: ['SuperAdmin', 'Tutor', 'Admin', 'SuperVisor', 'Mentor', 'External', 'Adhoc', 'Temporary', 'Helper'] //Mongoose error, can't use enum with required. Chose required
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
    }
  },

  resetPasswordToken: {
    type: String
  },

  resetPasswordExpires: {
    type: Date
  }

}, {
  timestamps: true,
  minimize: false
})
```
## Get all users

This is to display all information of users that the user has permission to view

### HTTP Request
`GET http://localhost:3000/api/admin/getAllUsers`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header



## Get single user

This is to display the information of a single user. This is to reduce bandwidth in the case of large user base and you only need information on one user.

### HTTP Request
`GET http://localhost:3000/api/admin/getUser/:id`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
token     | true    | Obtained from login or register. Place in x-access-token header
id        | true    | _id of the user
