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