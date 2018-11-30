# Analytics
Analytics are the backbone of all the reporting and processing that Brainy Kids does. The analytics creation routes are below:

### Hearatale
Route: `/api/analytics/hearatale`  
Method: `POST`  
Example request body:
```javascript
    {
        "student": studentObject,
        "program": programObject,
        "focus_item": focusitemObject,
        "time_watching": 115, // Time in seconds spent watching 
        "total_video_time": 130 // Time in seconds of the duration of the video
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