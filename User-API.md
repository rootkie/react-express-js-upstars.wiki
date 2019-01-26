# User API

Users includes super admin, admin, advisors, volunteers. Basically anyone who has access to the back-end system. They are differentiated by the roles field which is returned when the user logs in. The permissions are role based and status based. A pending user technically does not have any permissions other than editing his own information and wait for approval. 

```
Change log:
1. Change the default user status to "Unverified"
2. Moved some stuff from the DB.
(v0.2.0-beta)
3. Added indexing to user name
4. Added real-time API to searching user's name
```

## User Schema
```javascript
const UserSchema = new Schema({
  email: {
    type: String,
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
      required: true,
      index: true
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
      type: String
    },

    schoolLevel: {
      type: String
    },

    schoolClass: {
      type: String
    }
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
        type: String
      }],
      subjects: [{
        type: String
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
    type: String
  }],

  status: {
    type: String,
    default: 'Unverified',
    required: true
  },

  roles: [{
    type: String,
    required: true,
    enum: ['SuperAdmin', 'Tutor', 'Admin', 'SuperVisor', 'Mentor', 'Adhoc', 'Temporary', 'Helper']
  }],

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

}, {
  timestamps: true,
  minimize: false
})
```

***
## 1. Get all users

This is to display all information of users that the user has permission to view. Note, the users displayed will only be users whose status is `Active`.

### HTTP Request
**GET** `http://localhost:3000/api/users`

### Response
```json
{
    "users":[
        {
            "profile":{
                "name":"Admin",
                "gender":"M",
                "dob":"1970-01-01T00:00:00.123Z",
                "nric":"S1102s"
            },
            "status":"Active",
            "roles":[
                "SuperAdmin"
            ],
            "_id":"59c65c7d860b5d3fce0096b2"
        },
        {
            "profile":{
                "name":"User1",
                "gender":"M",
                "dob":"1970-01-01T05:36:10.101Z",
                "nric":"S1102s"
            },
            "status":"Active",
            "roles":[
                "Tutor"
            ],
            "_id":"5aaa379e5cb603284762bae6"
        },
        {
            "profile":{
                "name":"User2",
                "gender":"M",
                "dob":"1970-01-01T05:36:10.101Z",
                "nric":"S1102s"
            },
            "status":"Active",
            "roles":[
                "Tutor"
            ],
            "_id":"5aaa38555cb603284762bae7"
        }
    ]
}
```

***
## 2. Get single user

This is to display the information of a single user. This is to reduce bandwidth in the case of large user base and you only need information on one user. 
* Note, the user can have any status. 
* Even `Deleted` or `Suspended` users' profiles can be retrieved for consideration in terms of changing Status if required. 
* Non `Active` users are not able to log in thus unable to use this function at all. Only Admin have the ability to view profiles of `Deleted or Suspended` users.
* The populated classes (if any) would show the status of the class as either `Active` or `Stopped`

### HTTP Request
**GET** `http://localhost:3000/api/users/:id`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
id        | true    | _id of the user

### Response
```json
{
    "user":{
        "profile":{
            "name":"Won Y.K.",
            "gender":"M",
            "nric":"S9922222D",
            "address":"Blk 892",
            "postalCode":730000,
            "handphone":84241313,
            "homephone":63326622,
            "schoolClass":"NS 1-1",
            "schoolLevel":"143"
        },
        "father":{

        },
        "mother":{

        },
        "misc":{
            "hobbies":[

            ],
            "formalEducation":[

            ],
            "coursesSeminar":[

            ],
            "achievements":[

            ],
            "cca":[

            ],
            "cip":[

            ],
            "workInternExp":[

            ],
            "competence":[
                {
                    "languages":[
                        ""
                    ],
                    "subjects":[
                        ""
                    ],
                    "interests":[
                        ""
                    ]
                }
            ]
        },
        "admin":{
        },
        "preferredTimeSlot":[
            "Monday 7-9.30pm",
            "Tuesday 7-9.30pm"
        ],
        "status":"Active",
        "roles":[
            "Tutor"
        ],
        "classes":[

        ],
        "_id":"5b1caa7a5da815767b0a6be1",
        "exitDate":"2018-11-23T16:00:00.000Z",
        "__v":0
    }
}
```

## 3. Edit user particulars

* This endpoint allows user to edit only his/her own particulars after registration. 
* Conversely, Admin is able to edit particulars of all the users. 
* Note, this does not allow for status or classes to be edited. 

### Sample Input

```json
{
	"userId": "5a10436e2f3eac1b3868f4a9",
	"profile": {
		"name": "MrStudent1",
		"nric": "T02302323A",
		"gender": "M",
		"dob": 02022002,
		"nationality": "SG",
		"address": "Blk Hwa Chong Instution",
		"postalCode": 999999,
		"homephone": 999999,
		"handphone": 999999,
		"schoolName": "HCI",
		"schoolClass": "17S78",
		"schoolLevel": "J3"
	},
	"misc": {
		"formalEducation": {
			"startDate": "02012006"
		},
		"hobbies": ["Test"],
		"coursesSeminar": {
			"year": "2017"
		}
	}
}
```

### HTTP Request
**POST** `http://localhost:3000/api/users`

***
## 4. Change Password

This endpoint allows user to change his/her own password. Similarly, passwords need to have a length of at least 6 characters.

### HTTP Request
`POST http://localhost:3000/api/users/changePassword`

### Query Parameters
Parameter | Required | Description
--------- | ------- | -----------
userId    | true    | _id of the user
oldPassword| true   | The old password of the user to authenticate the user
newPassword| true   | The new password to be set for the user

***
## 5. Delete users' own personal account
This API allows users to delete their account in times they feel they want to either recreate a new account or to shut down the account permanently.

### Sample request
```
{
	"userId": "5a23e690f99e7538b49c5169"
}
```
***
## 6. Get User based on names (Responsive - NEW)

This is to display all information of users that the user has permission to view. Note, the users displayed will only be users whose status is `Active`. This function is **Case Insensitive**

### HTTP Request
**GET** `http://localhost:3000/api/usersResponsive/:name`

### Response (Example name === 'a')
```json
{
    "users":[
        {
            "profile":{
                "name":"Admin"
            },
            "_id":"59c65c7d860b5d3fce0096b2"
        }
    ]
}
```

