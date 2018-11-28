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
