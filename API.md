# External Developer's API Guide for Brainy Kids Applications
#### Last updated 11/15/18 by Luke Senseney

# Authentication
All routes on this page require JWT authentication. To get started with authentication, please see the [authentication page](https://github.com/jvt/Brainy-Kids/wiki/Authentication).


## Focus Items, Students, and Programs
Thankfully, each of these items follow the same straight forward CRUD pattern of interaction. Here you will find details of each


# Students
### Get all
Route: `/api/student`  
Method: `GET`  
*Empty request body*  
Example response body:  
*This will always turn at least an empty array*
```javascript
    {
        status: 'ok',
        student: [
            student1,
            student2,
            ...
        ]
    }
```
### Get One
Route: `/api/student/:id`  
Method: `GET`  
Parameters:  
* `id` is the 3 digit student id 

Example response body:
```javascript
    {
        status: 'ok',
        student: studentObject
    }
```

Or if there was an error in the student lookup:
```javascript
    {
        status: 'error',
        error: err,
        message: 'An unexpected internal server error has occurred!',
    }
```

### Create
Route: `/api/student`  
Method: `POST`  
Example request body
```javascript
    {
        teacher: teacherObjectID,
        student_id: '333', // The 3 Digit student ID of the new student
        deleted: false // Optional. Will almost always be false. Just specifies if the new student should be marked as deleted or not
    }
```
Example reponse body
```javascript
    {
        status: 'ok',
        student: studentObject
    }
```

### Update
Route: `/api/student/:id`  
Method: `PUT`  
Parameters:  
* `id` is the 3 digit student id  

Example request body  
*All members are optional*
```javascript
    {
        student_id: '412',
        deleted: true,
        teacher: teacherObjectID,
    }
```

Example reponse body
```javascript
    {
        status: 'ok',
        student: updatedStudent,
    }
```

### Delete
Route: `/api/student/:id`  
Method: `DELETE`  
Parameters:  
* `id` is the 3 digit student id  

*Empty request body*  
Example response body:  
```javascript
    {
        status: 'ok'
    }
```

# Focus Items
### Get all
Route: `/api/focusitem`  
Method: `GET`  
*Empty request body*  
Example response body:  
*This will always turn at least an empty array*
```javascript
    {
        status: 'ok',
        focusitems: [
            item1,
            item2,
            ...
        ]
    }
```
### Get One
Route: `/api/focusitem/:id`  
Method: `GET`  
Parameters:  
* `id` is the focus item object

Example response body:
```javascript
    {
        status: 'ok',
        focusitem: focusitemObject
    }
```

Or if there was an error in the focusitem lookup:
```javascript
    {
        status: 'error',
        error: err,
        message: 'An unexpected internal server error has occurred!',
    }
```

### Create
Route: `/api/focusitem`  
Method: `POST`  
Example request body
```javascript
    {
        name: name,
        program: program,
        unit: unit,
        sub_unit: subunit
    }
```
Example response body
```javascript
    {
        status: 'ok',
        student: focusitemObject
    }
```

### Update
Route: `/api/focusitem/:id`  
Method: `PUT`  
Parameters:  
* `id` is the focus item object id

Example request body  
*All members are optional*
```javascript
    {
        name: name,
        program: program,
        unit: unit,
        sub_unit: subunit
    }
```

Example reponse body
```javascript
    {
        status: 'ok',
        focusitem: updatedFocusitem,
    }
```

### Delete
Route: `/api/focusitem/:id`  
Method: `DELETE`  
Parameters:  
* `id` is the id of the focus item

*Empty request body*  
Example response body:  
```javascript
    {
        status: 'ok'
    }
```

# Programs
### Get all
Route: `/api/program`  
Method: `GET`  
*Empty request body*  
Example response body:  
*This will always turn at least an empty array*
```javascript
    {
        status: 'ok',
        programs: [
           program1,
           program2,
            ...
        ]
    }
```
### Get One
Route: `/api/focusitem/:id`  
Method: `GET`  
Parameters:  
* `id` is the program object id

Example response body:
```javascript
    {
        status: 'ok',
        program: programObject
    }
```

Or if there was an error in the program lookup:
```javascript
    {
        status: 'error',
        error: err,
        message: 'An unexpected internal server error has occurred!',
    }
```

### Create
Route: `/api/program`  
Method: `POST`  
Example request body
```javascript
    {
		name: name,
		description: description,
		type: type,
    }
```
Example reponse body
```javascript
    {
        status: 'ok',
        program: program
    }
```

### Update
Route: `/api/program/:id`  
Method: `PUT`  
Parameters:  
* `id` is the program object id

Example request body  
*All members are optional*
```javascript
    {
		name: name,
		description: description,
		type: type,
    }
```

Example reponse body
```javascript
    {
        status: 'ok',
        program: updatedProgram,
    }
```

### Delete
Route: `/api/program/:id`  
Method: `DELETE`  
Parameters:  
* `id` is the id of the focus item

*Empty request body*  
Example response body:  
```javascript
    {
        status: 'ok'
    }
```

# Analytics
Analytics are the backbone of all the reporting and processing that Brainy Kids does. The analytics creation routes are below:

### Hearatale
Route: `/api/analytics/hearatale`  
Method: `POST`  
Example request body:
```javascript
    {
        student: studentObject,
        program: programObject,
        focus_item: focusitemObject,
        time_watching: 115, // Time in seconds spent watching 
        total_video_time: 130 // Time in seconds of the duration of the video
    }
```
Example response body:  
```javascript
    {
        status: 'ok',
        analytic: analyticObject
    }
```

### Application
Route: `/api/analytics/application`  
Method: `POST`  
Example request body:
```javascript
    {
        student: studentObject,
        program: programObject,
        focus_item: focusitemObject,
        correct_on: 2, // The number of times it took get the question correct
        time_spent: 65 // The time spent looking at the question
    }
```
Example response body:  
```javascript
    {
        status: 'success',
        analytic: analyticObject
    }
```