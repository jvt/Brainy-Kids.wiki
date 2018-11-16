# External Developer's Authentication Guide for Brainy Kids Applications
#### Last updated 11/15/18 by Luke Senseney

# Introduction
Our application uses A JSON Web Token(JWT) to track and authenticate each user. Most routes require a valid JWT in the `Authorization` header as `Bearer [JWT]`. This guide provides explanations and details on each related route related to getting JWTs.
## Getting a JWT token
Note: every user is considered either a "Teacher" or a "Student". Developers or Admins will sign in as teachers.

Route: `/api/session/login`  
Method: `POST`  
This route requires no JWT.
Example request body:
```javascript
    {
        email: "teacher@school.edu",
        // The bcrypt generated hash for "iLoveCats!!"
        password: "$2y$12$4iM.4WX.d/S4dvzEaJMBLurjK7sTz4XYgqx0zPENmVFKK0Cy6hU5K"
        
    }
```

If the user/pass is found in our database, you'll be given a response like this:
```javascript
    {
        status: 'ok',
        token: jwtToken, // this is your JWT Token, be sure to save it!
        teacher: cleanTeacher // This is your Teacher object for reference
    }
```

Otherwise, expect a response like this:
```javascript
    {
        status: 'error',
        message: 'Your email / password combination is incorrect.'
    }
```

## Registering
Well you're able to sign in now, but what about registering in the first place? That would look something like this:

Route: `/api/session/register`  
Method: `POST`  
This route requires no JWT.
Example request body:
```javascript
    {
        name: 'Jane Doe',
        email: 'teacher@school.edu',
        password: 'iLoveCats!!'
    }
```

If the teacher is not already found in the databse and everything checks out, expect a response like this:
```javascript
    {
        status: 'ok',
        teacher: teacherObject, // Object representation you as a teacher
        token: yourJWTtoken // Your JWT token
    }
```

## Student Login

Route: `/api/session/student`  
Method: `POST`  
This route requires no JWT
Example request body:
```javascript
    {
        student_id: '503' // The 3-Digit student ID
    }
```

Example response body:
```javascript
    {
        status: 'ok',
        token: jwtToken,
        student: student
    }
```
Note: students are created using the [students API](https://github.com/jvt/Brainy-Kids/wiki/API#create)

## Reset Teacher Password
This route changes the password for the logged in teacher.

Route: `/api/session/resetpassword`  
Method: `POST`  
This route requires a Teacher JWT
Example request body:
```javascript
    {
        password: "NewPassword", //The new password, must be at least 7 characters
        confirm_passport: "NewPassword" //Same password again, no client side validation here!
    }
```

Example response body:
```javascript
    {
        status: 'ok',
    }
```

## Get Teacher Info
This route gets the information stored on the logged in teacher.

Route: `/api/session/info`  
Method: `GET`
This route requires a Teacher JWT
Example request body:
```javascript
    {
    }
```

Example response body:
```javascript
    {
        status: 'ok',
        teacher: {
            name: "LoggedInTeachers Name",
            email: "teachersEmail@aol.com",
            teacher_id: "007", //Three digit teacher id as a string
            _id: "23234a344e9304f909b09c" //Internal id used for API calls
        }
    }
```

## Get Student Info
This route gets the information stored on the logged in student.

Route: `/api/session/studentinfo`  
Method: `GET`
This route requires a Student JWT
Example request body:
```javascript
    {
    }
```

Example response body:
```javascript
    {
        status: 'ok',
        teacher: {
            teacher: "398593284923a0099e0099d0", //Internal id of the Teacher this student is associated with
            student_id: "007", //Three digit student id as a string
            _id: "23234a344e9304f909b09c", //Internal id used for API calls
            deleted: false //True if this student has been deleted
        }
    }
```