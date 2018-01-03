This wiki shows exactly what happens when a document is supposedly `deleted` or `suspended`.
***
## A. Admin
The admin has access to a few functions such as [changing status and roles](https://github.com/rootkie/react-express-js-upstars/wiki/Admin-API#2-change-user-status-and-roles) and [Mass deletion of users](https://github.com/rootkie/react-express-js-upstars/wiki/Admin-API#5-mass-deletion-of-users)
***
### 1. Changing roles and status
In this API, the SuperAdmin has the ability to change the status and roles of any user. We should just focus on the status.
* If the status is `Active` - The Admin could decide to change a user status from `Pending` to `Active`. Nothing special happens.
* If the status is `Suspended` - The admin might want to suspend a user to prevent log in to allow for further actions. In this case, the classes that the user belong in would continue to be present in the user's database records. However, the userID would be removed from the class. (Due to double bind nature of our database)
* If the status is `Deleted` - The admin might want to totally delete an account for any reason. The process is exactly the same as `Suspended`. 
* Upon account registration of an email of a deleted account, the old account will retain its _id so that attendance can be traced and won't break. The email and password, however, are changed to a true random string coded by the system. The system uses the nodejs native package **crypto** which provides for true randomness.

During the restoration of an account to `Active` from either `Deleted` or `Suspended`, if there are any classes that the user belongs in, their ID would be automatically added back to the classes models.

### 2. Mass deletion of users
Similarly, the mass deletion has the same process of soft delete for users and allows for large scale deletion only. There are no API for mass Suspension or such. Other status would have to be changed from the API above. 

## B. User
There are a few APIs such as [Delete own Personal Account](https://github.com/rootkie/react-express-js-upstars/wiki/User-API#5-delete-users-own-personal-account)

### 1. Delete own account
In this API, we utilise the same process. 
* A user is soft deleted from the system and is unable to log in with an error of `user not found`. In any case which the user wish to restore the account, he could contact the administrator to do so with little loss of information. 
* This is because classes would automatically add the user back to the list of users once the status is changed back to `Active`. 
* On the other hand, during deletion, the user is deleted from all classes that he previously has records with.

## C. Student
The student deletion is similar to user but more tricky. The API involved are [Edit student](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#4-edit-student-particulars) and [Delete students](https://github.com/rootkie/react-express-js-upstars/wiki/Student-API#5-delete-student)

### 1. Edit student
This allows the SuperAdmin to edit the student. We are more concerned with the editing of the status from `Active` to `Deleted` or vice versa.
* Once the student status is changed and is NOT `Active`, the student db would remain mostly the same except the status and the classes that the student is in (if any) would reflect the change by removing the student from the class automatically. 
* Upon restoring by admin to `Active`, the student would be added back to the class.

### 2. Mass delete students
Similar to the API above, this API simplifies the process by looping through and deleting every studentID from their respective classes. They could be restored.

## D. Class
Permanent deletion of class would likely break the front end and thus we decided to use Status based. They can be either `Active` or `Stopped`. [Edit class](https://github.com/rootkie/react-express-js-upstars/wiki/Classes-API#4-edit-class) and [Delete classes](https://github.com/rootkie/react-express-js-upstars/wiki/Classes-API#11-delete-class-soft-delete) are involved.

### 1. Edit class
This API allows the status of the class to be changed freely from `Active` to `Stopped` or vice versa. Even if they are changed, I decided not to remove the class from the users and or students DB. Instead, when the users populate the classes, their respective status would be shown. The front-end can then be manual sorting. Moreover, we don't delete a class everyday, so I believe this is the best arrangement. It could be changed easily to suit the needs.

### 2. Delete Class
Similarly, it is just another API for quick mass soft deletion of classes. 

## E. Attendance
There are no changes. Permanent delete is used because attendance is not depended by any other models. We can safely do a permanent delete.
