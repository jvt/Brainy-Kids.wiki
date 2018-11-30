# Students
### Get all
Route: `/api/student`  
Method: `GET`  
*Empty request body*  
Example response body:  
*This will always turn at least an empty array*
```javascript
    {
        "status": "ok",
        "student": [
            {
             "student_id": "5bb1495f63240ad534d40f6f",
             "teacher": "43b1795f63240cd534940f2f",
             "deleted": "false"
             },
            {
             "student_id": "7bb1395f63141ad534d90a6f",
             "teacher": "13b2795f33245cd53694072c",
             "deleted": "false"
             },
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
        "status": "ok",
        "student": {
                    "student_id": "5bb1495f63240ad534d40f6f",
                    "teacher": "43b1795f63240cd534940f2f",
                    "deleted": "false"
                    }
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
        "teacher": "123",
        "student_id": "456", // The 3 Digit student ID of the new student
        "deleted": "false" // Optional. Will almost always be false. Just specifies if the new student should be marked as deleted or not
     }
```
Example reponse body
```javascript
    {
        "status": "ok",
        "student": {
                    "student_id": "5bb1495f63240ad534d40f6f",
                    "teacher": "43b1795f63240cd534940f2f",
                    "deleted": "false"
                    }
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
        "student_id": "456",
        "deleted": "true",
        "teacher": "123"
    }
```

Example reponse body
```javascript
    {
        "status": "ok",
        "student": {
                    "student_id": "5bb1495f63240ad534d40f6f",
                    "teacher": "43b1795f63240cd534940f2f",
                    "deleted": "true"
                   }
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
        "status": "ok"
    }
```