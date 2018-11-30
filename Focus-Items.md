# Focus Items
### Get all
Route: `/api/focusitem`  
Method: `GET`  
*Empty request body*  
Example response body:  
*This will always turn at least an empty array*
```javascript
    {
        "status": "ok",
        "focusitems": [
            {
             "name": "A Focus Item",
             "program": {
                         "name": "Sample Program",
                         "description": "Providing sample programs",
                         "type": "website"
                         },
             "unit": "unit",
             "subunit": "subunit"
             },
            {
             "name": "Another Focus Item",
             "program": {
                         "name": "Another Program",
                         "description": "Providing the other sample programs",
                         "type": "mobile game"
                         },
             "unit": "unit",
             "subunit": "subunit"
             },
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
        "status": "ok",
        "focusitem": {
                      "name": ,
                      "program": {
                                 "name": "Sample Program",
                                 "description": "Providing sample programs",
                                 "type": "website"
                                 },
                      "unit": "unit",
                      "subunit": "subunit"
                      }
    }
```

Or if there was an error in the focusitem lookup:
```javascript
    {
        "status": "error",
        "error": err,
        "message": "An unexpected internal server error has occurred!"
    }
```

### Create
Route: `/api/focusitem`  
Method: `POST`  
Example request body
```javascript
    {
        "name": "New Focus Item",
        "program": program,
        "unit": "unit",
        "sub_unit": "subunit"
    }
```
Example response body
```javascript
    {
        "status": "ok",
        "focusitem": {
                      "name": "New Focus Item",
                      "program": {
                                 "name": "Sample Program",
                                 "description": "Providing sample programs",
                                 "type": "website"
                                 },
                      "unit": "unit",
                      "subunit": "subunit"
                      }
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
        "name": "Updated Focus Item",
        "program": program,
        "unit": "unit",
        "sub_unit": "subunit"
    }
```

Example reponse body
```javascript
    {
        "status": "ok",
        "focusitem": {
                      "name": "Updated Focus Item",
                      "program": {
                                 "name": "Sample Program",
                                 "description": "Providing sample programs",
                                 "type": "website"
                                 },
                      "unit": "unit",
                      "subunit": "subunit"
                      }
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
        "status": "ok"
    }
```