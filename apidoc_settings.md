# Plan And Do API documentation

## SETTINGS

### /settings
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
SettingsController getMany()  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,            
            "start_page": "today",
            "page_type": "box",
            "date_format": "dd/mm/yyyy",
            "time_format": "24",
            "settings_sync_status": 14254564,
        }
    }
}
```  

### /settings/edit/{id}:   
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
SettingsController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,            
            "start_page": "today",
            "page_type": "box",
            "date_format": "dd/mm/yyyy",
            "time_format": "24",
            "settings_sync_status": 14254564,
        }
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
    "id": 1,
    "start_page": "week",
}
```  
SettingsController update()   
_response_   
```
{
    "status": 200
}  
```   
