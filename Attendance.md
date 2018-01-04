## 1. Add Attendance
***
API: POST `api/attendance`

Sample Input:
```
{
   "date":"2017-01-01T00:00:00.000Z",
   "hours":0,
   "classId":"59662a143a8dff1add4e9ae1",
   "users":[{
   		"list": "5908abfad4d25a79a80a9c53",
   		"status": 0
   }, {
   	"list": "593d30589ac96b19e0fbd6ef",
   	"status": 0
   }, {
   	"list": "5961f6a81efa9f1a21fd7187",
   	"status": 0
   }],
   "students":[{
   		"list": "593ce8a63077e15bf094f0c1",
   		"status": 0
   }],
   "type": "PHoliday"
 }
```
Sample response:

```
{
    "status": "success",
    "attendance": {
        "_id": "596993ec7aa8b5ef05eee9ae",
        "class": "59662a143a8dff1add4e9ae1",
        "updatedAt": "2017-07-22T05:48:19.586Z",
        "hours": 0,
        "type": "PHoliday",
        "__v": 0,
        "createdAt": "2017-07-15T04:02:52.906Z",
        "students": [
            {
                "status": 0,
                "list": "593ce8a63077e15bf094f0c1"
            }
        ],
        "users": [
            {
                "status": 0,
                "list": "5908abfad4d25a79a80a9c53"
            },
            {
                "status": 0,
                "list": "593d30589ac96b19e0fbd6ef"
            },
            {
                "status": 0,
                "list": "5961f6a81efa9f1a21fd7187"
            }
        ],
        "date": "2017-01-11T00:00:00.000Z"
    }
}
```
***
## 2. Delete Attendance
This function permanently deletes the attendance
API: DELETE `api/attendance`

Sample input:
```
{
    "date": 20170101
    "classId": "59186dd287cd4c8cb8a277f8"
}
```
***

## 3. Get Attendance for ADMIN and SUPERADMIN
API: GET `/api/attendance/class/:classId?/dateStart/:dateStart?/dateEnd/:dateEnd?`

### Query Parameters

Parameter | Required | Description
--------- | ------- | -----------
classId   | optional    | Any specific class to search
dateStart  | optional    | Date to start searching (inclusive)
dateEnd      | optional    | Date to end the search (inclusive) 

1. `/api/attendance/class/dateStart/20170101/dateEnd` This searches for attendance after 2017-01-01 in all classes.
2. `/api/attendance/class/12345/dateStart/20170101/dateEnd/20170701` searches for attendance in class `12345` after 2017-01-01 and before 2017-07-01
3. `/api/attendance/class/dateStart/dateEnd` returns every single attendance (limits to 100)

Sample response: 
```
{
    "status": "success",
    "foundAttendances": [
        {
            "_id": "5942a62d79a6570b0c0cb923",
            "class": {
                        "_id": "59186dd287cd4c8cb8a277f8",
                        "className": "Class1"
            "updatedAt": "2017-06-15T15:22:21.266Z",
            "hours": 2,
            "type": "Class",
            "__v": 0,
            "createdAt": "2017-06-15T15:22:21.266Z",
            "students": [
                {
                    "status": 1,
                    "list": "593ce8a63077e15bf094f0c1"
                }
            ],
            "users": [
                {
                    "status": 1,
                    "list": "5908abfad4d25a79a80a9c53"
                },
                {
                    "status": 0,
                    "list": "593d30589ac96b19e0fbd6ef"
                }
            ],
            "date": "2017-01-05T00:00:00.000Z"
        }
    ]
}
```

***
## 4. GET a User's or Student's attendance
API: 
 - `api/attendance/user/:userId/:dateStart-:dateEnd/:classId?` for user
 - `/api/attendance/student/:studentId/:dateStart-:dateEnd/:classId?` for student

### Requirements
 1. Token in header. A tutor can only see his / her own attendance
 2. Admins have no such restrictions

### Query Parameters

Parameter | Required | Description
--------- | ------- | -----------
classId   | optional    | Any specific class to search
dateStart  | true    | Date to start searching (inclusive)
dateEnd      | true    | Date to end the search (inclusive)
userId or studentId | true | Query for the person's attendance

Sample API: GET `api/attendance/user/12345/20170101-20170701` search for user `12345`'s attendance within that time period
***
Sample input: 
```
api/attendance/user/5961f6a81efa9f1a21fd7187/20170101-20170707/59186dd287cd4c8cb8a277f8
```
Sample Response:
```
{
    "status": "success",
    "attendances": [
        {
            "_id": "5961f6a81efa9f1a21fd7187",
            "userAttendance": [
                {
                    "status": 1,
                    "date": "2017-02-11T00:00:00.000Z",
                    "duration": 5,
                    "classType": "Class",
                    "className": ["Class1"],
                    "classId": ["59186dd287cd4c8cb8a277f8"]
                },
                {
                    "status": 1,
                    "date": "2017-01-11T00:00:00.000Z",
                    "duration": 0,
                    "classType": "PHoliday",
                    "className": ["Class1"],
                    "classId": ["59186dd287cd4c8cb8a277f8"]
                },
                {
                    "date": "2017-01-07T00:00:00.000Z",
                    "duration": 5,
                    "classType": "Class",
                    "className": ["Class1"],
                    "classId": ["59186dd287cd4c8cb8a277f8"]
                }
            ],
            "total": 3,
            "attended": 2,
            "totalHours": 5,
            "percentage": 0.6666666666666666
        }
    ]
}
```
The same goes for students

***
## 5. Get Class Attendance summary
API: GET `/api/attendance/:classId/summary`

### Query Params
Parameter | Required | Description
--------- | ------- | -----------
classId   | true    | A specific class to search

While the data might seem weird, it will be explained on how the data is exactly used.

* Firstly, the start consists of the necessary statistics for the entire class, like the number of tutors and students as well as the student-tutor ratio.
* Next, the compiledStudent and compiledUser attendance are in the format of arrays of JSON. Each object contains the name, id, the individual attendance statistics like number of classes attended and percentage etc.
* The details segment contains an array of a fixed length for all users and students. In this case is 6 since there are a total of 6 sessions held by that class. Regardless if one is part of that class or not, if they have some sort of attendance with it, even if it is just for 1 session, their details array will have length of 6.
* Take the example of User1 below. The first 5 are numbers which denotes if he is absent or present. The last entry is a dash (-) symbolises that he is no longer in that class and thus having a dash. People who are added late would also see dashes in the early dates since one is not a class member at that time.
* This format allows for easy sorting and eventually export to csv (future feature)
* The last is attendanceDates, a compilation of all dates that the class took attendance. The dates are to be used as the headers of the table. The details of any user / tutor would contain the status corresponding to that date, placed at the body.
***
Sample response:
```
{
    "status": "success",
    "studentNumber": 1,
    "tutorNumber": 2,
    "studentTutorRatio": 0.5,
    "compiledStudentAttendance": [
        {
            "studentID": "5a124ef40b71de2444f5e55b",
            "studentName": [
                "Saitama.com"
            ],
            "total": 5,
            "attended": 4,
            "percentage": 0.8,
            "details": [
                1,
                1,
                1,
                0,
                0,
                1
            ]
        }
    ],
    "compiledUserAttendance": [
        {
            "userID": "5a16745e39225c42886ebf10",
            "userName": ["User1"],
            "total": 4,
            "attended": 0,
            "percentage": 0,
            "details": [
                0,
                0,
                0,
                0,
                0,
                "-"
            ]
        },
        {
            "userID": "5a1111574f52053930820a42",
            "userName": [
                "Admin1"
            ],
            "total": 5,
            "attended": 5,
            "percentage": 1,
            "details": [
                1,
                1,
                1,
                1,
                0,
                1
            ]
        }
    ],
    "attendanceDates": [
        {
            "_id": "5a16c72c4125cf6f54377798",
            "type": "Class",
            "date": "1970-01-01T05:36:10.111Z"
        },
        {
            "_id": "5a16c7494125cf6f543777a1",
            "type": "Class",
            "date": "1970-01-01T05:36:10.112Z"
        },
        {
            "_id": "5a17b84cde21e4cb7dd98460",
            "type": "Class",
            "date": "1970-01-01T05:36:10.113Z"
        },
        {
            "_id": "5a4cdc72e31476039ccc7251",
            "type": "Class",
            "date": "2017-12-17T16:00:00.000Z"
        },
        {
            "_id": "5a460aac87c5e702c3afd8c9",
            "type": "PHoliday",
            "date": "2017-12-21T16:00:00.000Z"
        },
        {
            "_id": "5a44f38f87b57fd0135c04c6",
            "type": "Class",
            "date": "2017-12-28T13:36:19.000Z"
        }
    ]
}
```

***
## 6. Get All Class Attendance summary (Awaiting PR but completed)
API: GET `/api/attendance/summary/all`

This works in a way requested in the docs. In the event that there are no users or students, the system will display 0 as a default value.
***
Sample response:
```
{
    "editedActiveClass": [
        {
            "userNumber": 0,
            "studentNumber": 0,
            "className": "16S71",
            "dayAndTime": "2017 Monday 7pm",
            "id": "5a124ea90b71de2444f5e559",
            "STRatio": 0,
            "usersPercentage": 0,
            "studentsPercentage": 0
        },
        {
            "userNumber": 2,
            "studentNumber": 3,
            "className": "16S72",
            "dayAndTime": "2017 Monday 7pm",
            "id": "5a124ec30b71de2444f5e55a",
            "STRatio": 1.5,
            "usersPercentage": 0.5,
            "studentsPercentage": 0.8
        },
        {
            "userNumber": 0,
            "studentNumber": 2,
            "className": "16S74",
            "dayAndTime": "2017 Monday 7pm",
            "id": "5a2548e5fc613553d8f4a52e",
            "STRatio": 0,
            "usersPercentage": 0,
            "studentsPercentage": 1
        }
    ]
}
```


