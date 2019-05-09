The endpoints here are available to all Users to have nice Stats in the Home page of their dashboard when they login.

```
Change log:
(0.5.0-beta)
1. Added an overall stats counter that is basic and useful
```

## Content Page
1. [Retrieve overall Stats](https://github.com/rootkie/react-express-js-upstars/wiki/Statistics-API#1-retrieve-overall-stats)

## 1. Retrieve overall Stats

This API GETs all the stats such as the following:
* Total Estimate No. of Users
* No. of new Users Registered (Last 30 days)
* Total Estimate No. of Students
* No. of Students Joined (Last 30 days)
* Total Estimate Classes we have
* Total No. of Classes Held Estimate
* No. of new Classes Held (Last 30 days)

### HTTP Request
**GET** `http://localhost:3000/api/stats/dashboard`