Student is a separate model from the users. Students does not have access to the management system. They are documents of students information which can be updated and changed by admin or above user.

```
Change log:
1. Added 2 responsive API routes for students (Active) and otherStudents (other status)
2. Change Models to allow indexing for important details
(v0.6.0-beta)
3. Edited responses to match new schemas
4. Added new API that allows Admin to add Students in the admin dashboard
(0.6.1-beta)
5. Changed few schema types from `Number` to `String` to fix front-end React issues
6. Changed allowed input fields for StudentEdit
7. Remove the need for captchaCode for in-house student adding and editing
```

## Content Listing
0. [Student Schema](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#student-schema)
1. [Get students](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#1-get-students)
2. [Get students not covered in part 1](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#2-get-students-that-are-not-covered-in-part-1)
3. [Get single student](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#3-get-single-student)
4. [Add student particulars](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#4-add-student-particulars)
5. [Add student by superAdmin](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#5-add-student-by-superadmin)
6. [Edit student particulars](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#6-edit-student-particulars)
7. [Delete student](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#7-delete-student)
8. [Get students Responsive](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#8-get-students-responsive)
9. [Get otherStudents Responsive](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#9-get-otherstudents-responsive)

## Student Schema

```javascript
const StudentSchema = new Schema({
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
  },

  fatherName: {
    type: String
  },
  fatherIcNumber: {
    type: String,
    trim: true
  },
  fatherNationality: {
    type: String
  },
  fatherContactNumber: {
    type: String
  },
  fatherEmail: {
    type: String,
    trim: true
  },
  fatherOccupation: {
    type: String
  },
  fatherIncome: {
    type: String
  },

  motherName: {
    type: String
  },
  motherIcNumber: {
    type: String
  },
  motherNationality: {
    type: String
  },
  motherContactNumber: {
    type: String
  },
  motherEmail: {
    type: String,
    trim: true
  },
  motherOccupation: {
    type: String
  },
  motherIncome: {
    type: String
  },

  otherFamily: [{
    _id: false,
    name: {
      type: String,
      required: true
    },
    relationship: {
      type: String,
      required: true
    },
    age: {
      type: Number,
      required: true
    }
  }],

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
      type: Number,
      required: true
    },
    term: {
      type: Number,
      required: true
    },
    english: {
      type: Number,
      required: true
    },
    math: {
      type: Number,
      required: true
    },
    motherTongue: {
      type: Number,
      required: true
    },
    science: {
      type: Number,
      required: true
    },
    overall: {
      type: Number,
      required: true
    }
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
    "students": [
        {
            "name": "Mr A",
            "icNumber": "T01222222H",
            "dob": "2017-07-01T16:00:00.000Z",
            "gender": "M",
            "_id": "597c76e16b88c64e1f01d3a6"
        },
        {
            "name": "Mr B",
            "icNumber": "S1100202D",
            "dob": "2017-07-08T16:00:00.000Z",
            "gender": "M",
            "_id": "597ca945b1e5100a320d289f"
        },
        {
            "gender": "M",
            "dob": "2017-07-29T15:29:11.643Z",
            "icNumber": "T0322973K",
            "name": "Mr C",
            "_id": "597ca9dfb1e5100a320d28a1"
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
    "students": [
        {
            "name": "Mr D",
            "icNumber": "T03223328D",
            "dob": "2008-04-02T16:00:00.000Z",
            "gender": "F",
            "status": "Deleted",
            "_id": "5ac4c511bd9e68308bcabdcd"
        }
    ]
}
```

***
## 3. Get single student

This is to display the information of a single student. This is to reduce bandwidth in the case of large student base and you only need information on one student. Their information can be retrieved regardless of current status.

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
    "student": {
        "_id": "5b936ce7defc1a592d677008",
        "name": "Lingxin  Long",
        "icNumber": "T0299228D",
        "dob": "2002-09-04T16:00:00.000Z",
        "address": "Upstars Road 123",
        "gender": "F",
        "nationality": "Singaporean",
        "classLevel": "Primary 6",
        "schoolName": "Upstars Primary School",
        "fatherName": "Long Lai La",
        "fatherIcNumber": "S7382913D",
        "fatherNationality": "citizen",
        "fatherEmail": "longlaila@upstars.com",
        "fatherOccupation": "Manager",
        "fatherContactNumber": 91231234,
        "motherName": "Foo Fa Hui",
        "motherIcNumber": "S7892838F",
        "motherNationality": "citizen",
        "motherEmail": "foofahui@upstars.com",
        "motherOccupation": "Housewife",
        "motherContactNumber": 81231234,
        "motherIncome": 0,
        "fas": [
            "MOE"
        ],
        "tuition": [
            "CDAC",
            "Mendaki",
            "Private"
        ],
        "academicInfo": [
            {
                "year": 2018,
                "term": 3,
                "english": 60,
                "math": 60,
                "motherTongue": 60,
                "science": 60,
                "overall": 60
            },
            {
                "year": 2018,
                "term": 2,
                "english": 65,
                "math": 65,
                "motherTongue": 65,
                "science": 65,
                "overall": 65
            }
        ],
        "fsc": "ABC FSC",
        "admin": {
            "interviewNotes": "Good!",
            "adminNotes": "Good!",
            "interviewDate": "2018-09-08T16:00:00.000Z",
            "commencementDate": "2018-09-08T16:00:00.000Z",
            "exitDate": null
        },
        "classes": [
            {
                "_id": "5b97b8f2adfb2e018c64d372",
                "status": "Active",
                "className": "Upstars Class A 2018"
            }
        ],
        "status": "Active",
        "otherFamily": [
            {
                "name": "Long Lai Le",
                "relationship": "Brother",
                "age": 12
            }
        ],
        "createdAt": "2018-09-08T06:32:07.641Z",
        "updatedAt": "2019-03-01T06:24:24.519Z",
        "__v": 5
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
    "name": "Laa Huu Min",
    "icNumber": "T0240435J",
    "dob": "2002-04-18T16:00:00.000Z",
    "address": "Singapore RedHill Block 377A #03-77 Lorong 7",
    "gender": "F",
    "nationality": "Singaporean",
    "classLevel": "Secondary 4",
    "schoolName": "Upstars Secondary",
    "fatherName": "Lai Ming Yuan",
    "fatherIcNumber": "S7571632Z",
    "fatherNationality": "citizen",
    "fatherContactNumber": "94623272",
    "fatherEmail": "laimingyuan@upstars.com",
    "fatherOccupation": "Teacher",
    "fatherIncome": "4000",
    "motherName": "Jin Rui Tong",
    "motherIcNumber": "S7904993Z",
    "motherNationality": "pr",
    "motherContactNumber": "84722333",
    "motherEmail": "jinruitong@upstars.com",
    "motherOccupation": "Housewife",
    "motherIncome": "0",
    "otherFamily": [
        {
            "name": "Lai Ruu Meng",
            "relationship": "Brother",
            "age": "12"
        }
    ],
    "fas": [
        "FSC"
    ],
    "fsc": "Singapore FSC",
    "tuition": [
        "Private"
    ],
    "academicInfo": [
        {
            "year": "2018",
            "term": "1",
            "english": "78",
            "math": "76",
            "motherTongue": "78",
            "science": "76",
            "overall": "77"
        },
        {
            "year": "2018",
            "term": "2",
            "english": "65",
            "math": "66",
            "motherTongue": "65",
            "science": "66",
            "overall": "66"
        },
        {
            "year": "2018",
            "term": "3",
            "english": "61",
            "math": "63",
            "motherTongue": "63",
            "science": "61",
            "overall": "62"
        }
    ],
    "captchaCode": "Jyun...(trunc)"
}
```
 - Note: Only student profile related objects are compulsory. The other fields related to family or personal achievements and results are optional. Admin field is not allowed in this non-token based API.

## 5. Add Student by SuperAdmin
This endpoint allows create student document that has an admin field object. The default status of a student is `Active`

### HTTP Request
**POST** `http://localhost:3000/api/admin/students`

### Query Parameters

The full complete student model in JSON:
```
{
    "name": "Laa Huu Min",
    "icNumber": "T0240435J",
    "dob": "2002-04-18T16:00:00.000Z",
    "address": "Singapore RedHill Block 377A #03-77 Lorong 7",
    "gender": "F",
    "nationality": "Singaporean",
    "classLevel": "Secondary 4",
    "schoolName": "Upstars Secondary",
    "fatherName": "Lai Ming Yuan",
    "fatherIcNumber": "S7571632Z",
    "fatherNationality": "citizen",
    "fatherContactNumber": "94623272",
    "fatherEmail": "laimingyuan@upstars.com",
    "fatherOccupation": "Teacher",
    "fatherIncome": "4000",
    "motherName": "Jin Rui Tong",
    "motherIcNumber": "S7904993Z",
    "motherNationality": "pr",
    "motherContactNumber": "84722333",
    "motherEmail": "jinruitong@upstars.com",
    "motherOccupation": "Housewife",
    "motherIncome": "0",
    "otherFamily": [
        {
            "name": "Lai Ruu Meng",
            "relationship": "Brother",
            "age": "12"
        }
    ],
    "fas": [
        "FSC"
    ],
    "fsc": "Singapore FSC",
    "tuition": [
        "Private"
    ],
    "admin": {
        "interviewDate": "2018-10-30T14:20:20+00:00",
        "interviewNotes": "Great Student",
        "commencementDate": "2018-11-03T00:00:00+00:00",
        "adminNotes": "Will make him a model student",
        "exitDate": "",
        "exitReason": ""
    },
    "academicInfo": [
        {
            "year": "2018",
            "term": "1",
            "english": "78",
            "math": "76",
            "motherTongue": "78",
            "science": "76",
            "overall": "77"
        },
        {
            "year": "2018",
            "term": "2",
            "english": "65",
            "math": "66",
            "motherTongue": "65",
            "science": "66",
            "overall": "66"
        },
        {
            "year": "2018",
            "term": "3",
            "english": "61",
            "math": "63",
            "motherTongue": "63",
            "science": "61",
            "overall": "62"
        }
    ]
}
```

## 6. Edit student particulars

This endpoint allows the editing of student document.

### HTTP Request
**PUT** `http://localhost:3000/api/students`

### Query Parameters

It is similar to admin student creation. In this API, the user can also edit the Student's `Status` directly. There is a need to include the `studentId` so that the backend knows which student to edit. However, fields we deemed might cause duplicates and errors are not editable such as:
* Student icNumber (Used for unique entries and student identification)

This means that even if the field is submitted to the back-end, it will be ignored and the old value will remain.

Sample:
```json
{
    "studentId": "5b936ce7defc1a592d677008",
    "name": "Lingxin  Long",
    "dob": "2002-09-04T16:00:00.000Z",
    "address": "Upstars Road 123",
    "gender": "F",
    "nationality": "Singaporean",
    "classLevel": "Primary 6",
    "schoolName": "Upstars Primary School",
    "fatherName": "Long Lai La",
    "fatherIcNumber": "S7382913D",
    "fatherNationality": "citizen",
    "fatherEmail": "longlaila@upstars.com",
    "fatherOccupation": "Manager",
    "fatherContactNumber": 91231234,
    "motherName": "Foo Fa Hui",
    "motherIcNumber": "S7892838F",
    "motherNationality": "citizen",
    "motherEmail": "foofahui@upstars.com",
    "motherOccupation": "Housewife",
    "motherContactNumber": 81231234,
    "motherIncome": 0,
    "fas": [
        "MOE"
    ],
    "tuition": [
        "CDAC",
        "Mendaki",
        "Private"
    ],
    "academicInfo": [
        {
            "year": 2018,
            "term": 3,
            "english": 60,
            "math": 60,
            "motherTongue": 60,
            "science": 60,
            "overall": 60
        },
        {
            "year": 2018,
            "term": 2,
            "english": 65,
            "math": 65,
            "motherTongue": 65,
            "science": 65,
            "overall": 65
        }
    ],
    "fsc": "ABC FSC",
    "admin": {
        "interviewNotes": "Good!",
        "adminNotes": "Good!",
        "interviewDate": "2018-09-08T16:00:00.000Z",
        "commencementDate": "2018-09-08T16:00:00.000Z",
        "exitDate": null
    },
    "status": "Suspended",
    "otherFamily": [
        {
            "name": "Long Lai Le",
            "relationship": "Brother",
            "age": 12
        }
    ]
}
```

## 7. Delete student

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
## 8. Get students (Responsive)

This is to display specific information of students whose name are searched in real-time. The students must have status `'Active'` and not `Deleted` or `Suspended`. This function is **Case Insensitive**. Limits to 30 every call.

### HTTP Request
**GET** `http://localhost:3000/api/studentsResponsive/:name`

### Response (Example of searching name === 'se')
```json
{
    "studentsFiltered": [
        {
            "name": "seewithoutacdemicinfo",
            "_id": "597c76e16b88c64e1f01d3a6"
        }
    ]
}
```

***
## 9. Get otherStudents (Responsive)

This is to display specific information of students whose name are searched in real-time. The students must have status not equal to `'Active'` such as `Deleted` or `Suspended`. This function is **Case Insensitive**. Limits to 30 every call.

### HTTP Request
**GET** `http://localhost:3000/api/otherStudentsResponsive/:name`

### Response (Example of searching name === 'a')
```json
{
    "studentsFiltered": [
        {
            "name": "Andy Chan",
            "_id": "5ac4c511bd9e68308bcabdcd"
        }
    ]
}
```
