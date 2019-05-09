```
Change log:
1. Removed a lot of unnecessary data response since front end does not require it.
2. Added ability to view the info of one single attendance via its ID
(v0.6.0-beta)
3. The response aligns to the new DB schema
4. Fixed the response to match actual API calls (including population of data) [rev 2]
```
## Content List
1. [Add / Edit Attendance](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#1-add--edit-attendance)
2. [Delete Attendance](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#2-delete-attendance)
3. [Get Attendance for ADMIN and SUPERADMIN](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#3-get-attendance-for-admin-and-superadmin)
4. [GET a User's or Student's attendance](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#4-get-a-users-or-students-attendance)
5. [Get Class Attendance summary](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#5-get-class-attendance-summary)
6. [Get All Class Attendance summary](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#6-get-all-class-attendance-summary)
7. [View a single attendance information](https://github.com/rootkie/react-express-js-upstars/wiki/Attendance#7-view-a-single-attendance-information)

## 1. Add / Edit Attendance
The API receives the info in req.body and returns the attendance ID if the add or edit is successful.

API: **POST** `http://localhost:3000/api/attendance`

Sample Input:
```
{
   "date":"2017-01-01T00:00:00.000Z",
   "hours":0,
   "classId":"59662a143a8dff1add4e9ae1",
   "users":[{
   		"user": "5908abfad4d25a79a80a9c53",
   		"status": 0
   }, {
   	"user": "593d30589ac96b19e0fbd6ef",
   	"status": 0
   }, {
   	"user": "5961f6a81efa9f1a21fd7187",
   	"status": 0
   }],
   "students":[{
   		"student": "593ce8a63077e15bf094f0c1",
   		"status": 0
   }],
   "type": "PHoliday"
 }
```
Sample response:

```
{
    "attendanceId": "5b97b8f2adfb2e018c64d372"
}
```

***
## 2. Delete Attendance
This function permanently deletes the attendance. Soft delete is not used since attendance is independent of other DBs and does not need to preserve it.

API: **DELETE** `http://localhost:3000/api/attendance`

Sample input:
```
{
    "attendanceId": "591231dwssd9818318d43"
    "classId": "59186dd287cd4c8cb8a277f8"
}
```
This API only returns an empty object as a response.

***
## 3. Get Attendance for ADMIN and SUPERADMIN
API: **GET** `http://localhost:3000/api/attendance/class/:classId?/dateStart/:dateStart?/dateEnd/:dateEnd?`

### Query URI Parameters

Parameter | Required | Description
--------- | ------- | -----------
classId   | optional    | Any specific class to search
dateStart  | optional    | Date to start searching (inclusive)
dateEnd      | optional    | Date to end the search (inclusive) 

1. `http://localhost:3000/api/attendance/class/dateStart/01012019/dateEnd`. This searches for attendance after 1st Jan 2019 in all classes.
2. `http://localhost:3000/api/attendance/class/12345/dateStart/01012019/dateEnd/01072019` searches for attendance in classId `12345` after 1st Jan 2019 and before 1st July 2019 (both inclusive)
3. `http://localhost:3000/api/attendance/class/dateStart/dateEnd` returns every single attendance available (limits to 200 max)

Sample response: 
```
{
    "foundAttendances": [
        {
            "_id": "5942a62d79a6570b0c0cb923",
            "class": {
                        "_id": "59186dd287cd4c8cb8a277f8",
                        "className": "Class1"
            },
            "hours": 2,
            "type": "Class",
            "__v": 0,
            "date": "2019-01-05T00:00:00.000Z"
        }
    ]
}
```

***
## 4. GET a User's or Student's attendance
API: 
 - **GET** `http://localhost:3000/api/attendance/user/:userId/:dateStart-:dateEnd/:classId?` for user
 - **GET** `http://localhost:3000/api/attendance/student/:studentId/:dateStart-:dateEnd/:classId?` for student

### Requirements
 1. Token in header. A tutor can only see his / her own attendance
 2. Admins and above have no such restrictions

### Query Parameters

Parameter | Required | Description
--------- | ------- | -----------
classId   | optional    | Any specific class to search
dateStart  | true    | Date to start searching (inclusive)
dateEnd      | true    | Date to end the search (inclusive)
userId or studentId | true | Query for the person's attendance

Sample API: **GET** `http://localhost:3000/api/attendance/user/12345/01012019-01072019` search for userId `12345`'s attendance within that time period
***
Sample input: 
```
http://localhost:3000/api/attendance/user/5961f6a81efa9f1a21fd7187/01012018-01072018/59186dd287cd4c8cb8a277f8
```
Sample Response:
```
{
    "attendances": [
        {
            "_id": "5961f6a81efa9f1a21fd7187",
            "userAttendance": [
                {
                    "status": 1,
                    "date": "2018-02-11T00:00:00.000Z",
                    "duration": 5,
                    "classType": "Class",
                    "className": ["Class1"],
                    "classId": ["59186dd287cd4c8cb8a277f8"]
                },
                {
                    "status": 1,
                    "date": "2018-01-11T00:00:00.000Z",
                    "duration": 0,
                    "classType": "PHoliday",
                    "className": ["Class1"],
                    "classId": ["59186dd287cd4c8cb8a277f8"]
                },
                {
                    "date": "2018-01-07T00:00:00.000Z",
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
API: **GET** `http://localhost:3000/api/attendance/:classId/summary`

### Query Params
Parameter | Required | Description
--------- | ------- | -----------
classId   | true    | A specific class to search

While the data might seem weird, the wiki will explain how the data is exactly used.

* Firstly, it consists of the necessary statistics for the entire class, like the number of tutors and students as well as the student-tutor ratio.
* Next, the compiledStudent and compiledUser attendance are in the format of JSON array. Each object (in the array) contains the name, _id and individual statistics such as number of classes attended and percentage etc.
* The details array will be present for every tutor and student. Refer to the sample response, the array length is 6 since there are a total of 6 sessions held by that class. Regardless if one is part of that class or not, if one has some any attendance in the class, regardless of number, their details array will have a length of 6.
* Using User1 example below: The first 5 are numbers which denote if he is absent or present. The last entry is a dash (-), symbolising that he is no longer in that class (removed / exited). People who are added late would also see dashes in the earlier dates since they are not a class member during those dates.
* This format allows for easy sorting and eventually export to csv (future feature)
* Lastly attendanceDates, a compilation of all dates that the class took attendance. The dates are to be used as the headers of the table. The details of any user / tutor would contain the status corresponding to that date, placed at the table body.
***
Sample response:
```
{
    "studentNumber": 1,
    "tutorNumber": 2,
    "studentTutorRatio": 0.5,
    "compiledStudentAttendance": [
        {
            "studentID": "5a124ef40b71de2444f5e55b",
            "studentName": [
                "Saitama"
            ],
            "total": 5, // In this case the total is 5 is because one of the dates is a PHoliday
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
            "total": 4, // Since 1 day is a PHol and the student left before the most recent attendance is taken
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
            "date": "2018-01-01T05:36:10.111Z"
        },
        {
            "_id": "5a16c7494125cf6f543777a1",
            "type": "Class",
            "date": "2018-01-01T05:36:10.112Z"
        },
        {
            "_id": "5a17b84cde21e4cb7dd98460",
            "type": "Class",
            "date": "2018-01-01T05:36:10.113Z"
        },
        {
            "_id": "5a4cdc72e31476039ccc7251",
            "type": "Class",
            "date": "2018-12-17T16:00:00.000Z"
        },
        {
            "_id": "5a460aac87c5e702c3afd8c9",
            "type": "PHoliday",
            "date": "2018-12-21T16:00:00.000Z"
        },
        {
            "_id": "5a44f38f87b57fd0135c04c6",
            "type": "Class",
            "date": "2018-12-28T13:36:19.000Z"
        }
    ]
}
```

***
## 6. Get All Class Attendance summary
API: **GET** `http://localhost:3000/api/attendance/summary/all`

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

***
## 7. View a single attendance information
This function allows the full details of 1 single attendance to be called and viewed (while also allowing editing)

API: **GET** `http://localhost:3000/api/attendance/:id`

Sample URI:
```
http://localhost:3000/api/attendance/59662a143a8dff1add4e9ae1
```

Sample response:

```
{
    "attendances": {
        "_id": "5b990733cef48424966ed0eb",
        "class": {
            "_id": "5b97b8f2adfb2e018c64d372",
            "className": "Upstars Class A"
        },
        "date": "2018-09-18T16:00:00.000Z",
        "updatedAt": "2018-09-12T12:32:22.636Z",
        "type": "Class",
        "students": [
            {
                "student": {
                    "_id": "5b936ce7defc1a592d677008",
                    "name": "Lingxin  Long"
                },
                "status": 0
            }
        ],
        "users": [
            {
                "user": {
                    "_id": "5b912ba72b9ec042a58f88a4",
                    "name": "Wuying Kong"
                },
                "status": 1
            }
        ],
        "hours": 4,
        "__v": 0,
        "createdAt": "2018-09-12T12:31:47.174Z"
    }
}
```