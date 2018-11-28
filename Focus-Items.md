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