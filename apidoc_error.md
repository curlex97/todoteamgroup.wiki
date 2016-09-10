# Plan And Do API documentation

## ERRORS STATUSES

### /settings/update  
POST  _request_
```
{
    "token": "abc...123",
    "device_id": "456aaa",
    "user_id": 1,
    "id": 1,
    "start_page": "month",
}
```
SettingsController update()   
_response_ 
```
{
    "status": 406,
    "error_message": {
        "start_page": "invalid value use one of today, tommorrow, week, category/{id}"
        }
} 
``` 

### /settings/update  
POST  _request_
```
{
    "token": "abc...123",
    "device_id": "456aaa",
    "user_id": 1,
    "id": 1000,
    "start_page": "week",
}
```
SettingsController update()   
_response_ 
```
{
    "status": 404
} 
``` 
