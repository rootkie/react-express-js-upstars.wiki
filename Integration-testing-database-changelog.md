## Introduction
This tutorial provides details on how the database is mutated during the whole testing process in series accordingly. For development purposes, you could refer to these to make changes.

```
Change log for this page:
1. Edited the routes for the tests regarding reCaptcha
2. Added tests for cloning of classes
(v0.5.0-beta)
```

## Change log
### AuthController.js (testing auth related API mostly without token)
1. Create user `testuser10@upstars.com`
- [x] **testing user registration > registration working**
2. `testuser6@upstars.com` deleted account recreated
- [x] **testing user registration > Recreating new account for deleted users**
3. `testuser5@upstars.com` status from _Unverified_ to _Pending_ 
- [x] **verify email address exist using links > verify email using a valid token**
4. `testuser3@upstars.com` password change request
- [x] **Password Changes by the User > proper requests returns success**
5. `testuser3@upstars.com` password changed from 'password' to 'password123'
- [x] **reset password tests > proper reset password returns success**

### AdminController.js (testing admin related APIs)
1. Deleted `testuser@upstars.com` with classes removing him name
- [x] **mass deletion of users using ID > deleting current users**
2. Change `testuser@upstars.com` to 'Active' and assign him as ['SuperAdmin', 'Admin'] with classes user list updated 
- [x] **changing role and status of user > correct userId shows success and changes classes accordingly**
3. `testuser@upstars.com` changed to ['SuperAdmin', 'Admin', 'Tutor']
- [x] **changing role and status of user > works with either one of the 2 fields**

### ClassController.js (testing class related APIs)
1. Add a new class of name 'Upstars Class B'
- [x] **add a new class > correct fields successfully add class**
2. Stopped Class A
- [x] **stopping aka delete a class > stopping a class using valid Ids returns success**
3. Edited Class A (Making it Active and changing fields)
- [x] **edit a class by Admin and above > editing a class with correct ID returns success**

### User-side APIs (testing user side APIs)
1. Change `testuser3@upstars.com` password from 'password123' to 'password'
- [x] **changing user password > changing password properly returns success**
2. `testuser3@upstars.com` details changed, class name changed to 'Sec 3-4'
- [x] **editing user particulars > non-admin editing own account returns success**
3. `testuser3@upstars.com` details changed, admin fields are edited
- [x] **editing user particulars > admin editing other account returns success**
4. `testuser@upstars.com && testuser3@upstars.com` removed from Class A
- [x] **deleting users from class > correct classId and userId succeed**
5. `testuser@upstars.com && testuser3@upstars.com` added back to Class A
- [x] **adding users to class > correct classId and userIds returns success**
6. `testuser3@upstars.com` account self-deleted
- [x] **deleting their own account > non-admin deleting own account succeed**

### Student-side APIs (testing student side APIs)
1. Created new student "Lee Huu Min"
- [x] **adding student API > registration success**
2. Admin create another student "Lao Shu Min"
- [x] **admin API to add student > registration success**
3. Delete "Lingxin Long" from "Upstars Class A 2018"
- [x] **deleting students from a class > correct parameters returns success**
4. Add non-existent student to class A
-[x] **adding students to a class > wrong studentId returns none modified**
5. Add back "Lingxin Long" to "Class A"
- [x] **adding students to a class > correct parameters returns success**
6. Delete "Lingxin Long" & "Yi Jia Yi"
- [x] **deleting a student by changing status to deleted > deleting mass number of studentId returns success**
7. Edit "Lingxin Long"'s SchoolName and Status to Active
- [x] **edit a student data > proper edit changes classes and students**

### AttendanceController.js (testing attendance related APIs)
1. Adds attendance for Class A
- [x] **add attendance for a class > all fields present returns success**
2. Edits attendance added in part {1}
- [x] **add attendance for a class > editing an attendance works**
3. Delete one of the attendance
- [x] **deleting attendance > proper token returns success**

### Misc (testing stats and misc related APIs)
1. Cloned Class B
- [x] **cloning a new class > proper classId returns success**
