# User API

Users includes super admin, admin, advisors, volunteers. Basically anyone who has access to the back-end system. They are differentiated by the roles field which is returned when the user logs in. The permissions are role based and status based.

```
Change log:
1. Change the default user status to "Unverified"
2. Moved some stuff from the DB.
(v0.2.0-beta)
3. Added indexing to user name
4. Added real-time API to searching user's name
(v0.6.0-beta)
5. Adapted the response to new schema designs
(v0.6.1-beta)
6. Added more details and restrictions to User Edit function
```

## Content List
0. [User Schema](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#user-schema)
1. [Get all users](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#1-get-all-users)
2. [Get single user](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#2-get-single-user)
3. [Edit user particulars](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#3-edit-user-particulars)
4. [Change password](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#4-change-password)
5. [Delete users' own account](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#5-delete-users-own-personal-account)
6. [Get users based on name - RESPONSIVE](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#6-get-user-based-on-names-responsive)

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

  schoolLevel: {
    type: String
  },

  schoolClass: {
    type: String
  },

  fatherName: {
    type: String
  },
  fatherOccupation: {
    type: String
  },
  fatherEmail: {
    type: String,
    trim: true
  },

  motherName: {
    type: String
  },
  motherOccupation: {
    type: String
  },
  motherEmail: {
    type: String,
    trim: true
  },

  hobbies: {
    type: String
  },

  careerGoal: {
    type: String
  },

  formalEducation: [{
    _id: false,
    dateFrom: {
      type: Date,
      required: true
    },
    dateTo: {
      type: Date,
      required: true
    },
    school: {
      type: String,
      required: true
    },
    highestLevel: {
      type: String,
      required: true
    }
  }],

  coursesSeminar: [{
    _id: false,
    year: {
      type: Number,
      required: true
    },
    courseAndObjective: {
      type: String,
      required: true
    }
  }],

  achievements: [{
    _id: false,
    dateFrom: {
      type: Date,
      required: true
    },
    dateTo: {
      type: Date,
      required: true
    },
    organisation: {
      type: String,
      required: true
    },
    description: {
      type: String,
      required: true
    }
  }],

  cca: [{
    _id: false,
    dateFrom: {
      type: Date,
      required: true
    },
    dateTo: {
      type: Date,
      required: true
    },
    organisation: {
      type: String,
      required: true
    },
    rolePosition: {
      type: String,
      required: true
    }
  }],

  cip: [{
    _id: false,
    dateFrom: {
      type: Date,
      required: true
    },
    dateTo: {
      type: Date,
      required: true
    },
    organisation: {
      type: String,
      required: true
    },
    rolePosition: {
      type: String,
      required: true
    }
  }],

  workInternExp: [{
    _id: false,
    dateFrom: {
      type: Date,
      required: true
    },
    dateTo: {
      type: Date,
      required: true
    },
    organisation: {
      type: String,
      required: true
    },
    rolePosition: {
      type: String,
      required: true
    }
  }],

  languages: {
    type: String
  },

  subjects: {
    type: String
  },

  interests: {
    type: String
  },

  purposeObjectives: {
    type: String
  },

  developmentGoals: {
    type: String
  },

  commencementDate: {
    type: Date,
    required: true
  },

  exitDate: {
    type: Date,
    required: true
  },

  preferredTimeSlot: {
    type: Array,
    required: true
  },

  status: {
    type: String,
    default: 'Unverified',
    required: true
  },

  roles: [{
    type: String,
    required: true,
    enum: ['SuperAdmin', 'Tutor', 'Admin', 'SuperVisor', 'Mentor', 'Adhoc', 'Temporary']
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
  }

}, {
  timestamps: true,
  minimize: false
})
```

***
## 1. Get all users

This is to display all information of users that the user has permission to view. Note, the users displayed will only be users whose status is `Active`. For example, for non-Admins, this API only return their own personal profile. Admins and Mentors will be able to see the entire array of Users available in the system (limit to 200).

### HTTP Request
**GET** `http://localhost:3000/api/users`

### Response
```json
{
    "users": [
        {
            "_id": "5b912ba72b9ec042a58f88a4",
            "name": "Wuying Kong",
            "gender": "M",
            "nric": "S923456F",
            "dob": "2004-03-09T16:00:00.000Z",
            "status": "Active",
            "roles": [
                "SuperAdmin",
                "Admin",
                "Tutor"
            ]
        }
    ]
}
```

***
## 2. Get single user

This is to display the information of a single user. This is to reduce bandwidth in the case of large user base and you only need information on one user. 
* Note, the user can have any status. 
* Even `Deleted` or `Suspended` users' profiles can be retrieved for consideration in terms of changing Status if required. 
* Non `Active` users are not able to log in thus unable to use this function. Only Admin have the ability to view profiles of `Deleted or Suspended` users.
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
    "user": {
        "_id": "5b9255700333773af993ae9c",
        "name": "Mr. Cristian Bartell",
        "gender": "M",
        "nric": "S925556F",
        "nationality": "singaporean",
        "dob": "2004-03-09T16:00:00.000Z",
        "address": "486 Schmitt Drive",
        "postalCode": 623411,
        "handphone": 84720133,
        "homephone": 60437898,
        "schoolClass": "Sec 3-4",
        "schoolLevel": "UPStars Secondary",
        "fatherName": "Sam Kong",
        "fatherEmail": "samkong@upstars.com",
        "fatherOccupation": "Manager",
        "motherName": "Yahui Geng",
        "motherOccupation": "Poultry cutter",
        "motherEmail": "yahuigeng@upstars.com",
        "hobbies": "Running. Studying",
        "careerGoal": "Economist",
        "formalEducation": [
            {
                "dateFrom": "2014-12-31T16:00:00.000Z",
                "dateTo": "2015-12-30T16:00:00.000Z",
                "school": "Upstars Secondary",
                "highestLevel": "Sec 4"
            }
        ],
        "coursesSeminar": [
            {
                "year": 2016,
                "courseAndObjective": "Upstars Institute"
            }
        ],
        "achievements": [
            {
                "dateFrom": "2018-09-06T13:43:33.359Z",
                "dateTo": "2018-09-06T13:43:33.359Z",
                "organisation": "Upstars",
                "description": "Great performance award"
            }
        ],
        "cca": [
            {
                "dateFrom": "2015-01-01T16:00:00.000Z",
                "dateTo": "2015-12-30T16:00:00.000Z",
                "organisation": "Upstars",
                "rolePosition": "Volunteer"
            }
        ],
        "cip": [
            {
                "dateFrom": "2015-01-31T16:00:00.000Z",
                "dateTo": "2018-09-06T13:45:56.027Z",
                "organisation": "Upstars",
                "rolePosition": "Volunteer"
            }
        ],
        "workInternExp": [
            {
                "dateFrom": "2015-01-01T16:00:00.000Z",
                "dateTo": "2018-09-06T13:46:12.164Z",
                "organisation": "Upstars",
                "rolePosition": "Volunteer"
            }
        ],
        "languages": "English, Chinese",
        "subjects": "Math, Science, English, Chinese",
        "interests": "Everything",
        "admin": {
            "interviewDate": "2018-09-06T16:00:00.000Z",
            "interviewNotes": "Great person with strong ambition",
            "adminNotes": "Would become a great tutor. Classification: Tutor",
            "commencementDate": "2018-09-06T16:00:00.000Z"
        },
        "preferredTimeSlot": [
            "Tuesday 7-9.30pm",
            "Wednesday 7-9.30pm"
        ],
        "status": "Deleted",
        "roles": [
            "Tutor"
        ],
        "classes": [
            {
                "_id": "5b97b8f2adfb2e018c64d372",
                "status": "Active",
                "className": "Upstars Class A 2018"
            }
        ],
        "exitDate": "2018-12-27T16:00:00.000Z",
        "createdAt": "2018-09-06T13:29:11.685Z",
        "updatedAt": "2019-03-01T06:24:23.804Z",
        "__v": 9
    }
}
```

## 3. Edit user particulars

* This endpoint allows user to edit only his/her own particulars after registration. 
* Conversely, Admin is able to edit particulars of all the users. 
* This does not allow for the following fields to be edited, subjected to change:
```
1. Status
2. Classes
3. Name, NRIC, Gender, DOB
``` 
* Only Admin and above are able to successfully edit the `admin` object. Even if a non-admin places it in the request body, the back-end will ignore that field.

### Sample Input

```json
{
    "userId": "5b9255700333773af993ae9c",
    "address": "486 Schmitt Drive",
    "postalCode": 623411,
    "handphone": 84720133,
    "homephone": 60437898,
    "schoolClass": "Sec 3-4",
    "schoolLevel": "UPStars Secondary",
    "fatherName": "Sam Kong",
    "fatherEmail": "samkong@upstars.com",
    "fatherOccupation": "Manager",
    "motherName": "Yahui Geng",
    "motherOccupation": "Poultry cutter",
    "motherEmail": "yahuigeng@upstars.com",
    "hobbies": "Running. Studying",
    "careerGoal": "Economist",
    "formalEducation": [
        {
            "dateFrom": "2014-12-31T16:00:00.000Z",
            "dateTo": "2015-12-30T16:00:00.000Z",
            "school": "Upstars Secondary",
            "highestLevel": "Sec 4"
        }
    ],
    "coursesSeminar": [
        {
            "year": 2016,
            "courseAndObjective": "Upstars Institute"
        }
    ],
    "achievements": [
        {
            "dateFrom": "2018-09-06T13:43:33.359Z",
            "dateTo": "2018-09-06T13:43:33.359Z",
            "organisation": "Upstars",
            "description": "Great performance award"
        }
    ],
    "cca": [
        {
            "dateFrom": "2015-01-01T16:00:00.000Z",
            "dateTo": "2015-12-30T16:00:00.000Z",
            "organisation": "Upstars",
            "rolePosition": "Volunteer"
        }
    ],
    "cip": [
        {
            "dateFrom": "2015-01-31T16:00:00.000Z",
            "dateTo": "2018-09-06T13:45:56.027Z",
            "organisation": "Upstars",
            "rolePosition": "Volunteer"
        }
    ],
    "workInternExp": [
        {
            "dateFrom": "2015-01-01T16:00:00.000Z",
            "dateTo": "2018-09-06T13:46:12.164Z",
            "organisation": "Upstars",
            "rolePosition": "Volunteer"
        }
    ],
    "languages": "English, Chinese",
    "subjects": "Math, Science, English, Chinese",
    "interests": "Everything",
    "preferredTimeSlot": [
        "Tuesday 7-9.30pm",
        "Wednesday 7-9.30pm"
    ],
    "exitDate": "2018-12-27T16:00:00.000Z",
    "admin": {
        "interviewDate": "2018-09-06T16:00:00.000Z",
        "interviewNotes": "Great person with strong ambition",
        "adminNotes": "Would become a great tutor. Classification: Tutor",
        "commencementDate": "2018-09-06T16:00:00.000Z"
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
## 6. Get User based on names (Responsive)

This is to display all information of users that the user has permission to view. Note, the users displayed will only be users whose status is `Active`. This function is **Case Insensitive**. Limits to 30 per search.

### HTTP Request
**GET** `http://localhost:3000/api/usersResponsive/:name`

### Response (Example name === 'wu')
```json
{
    "users": [
        {
            "_id": "5b912ba72b9ec042a58f88a4",
            "name": "Wuying Kong"
        }
    ]
}
```

