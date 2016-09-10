# Plan And Do API documentation

## TASK

### /task/{id}:   
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "call mom",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 0,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        }
    }
}
```  

### /task/add  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1,
    "name": "call mom",
} 
```  
TaskController add()  
_response_  
```
{
    "status": 200,
    "data": {
             "id": 2
            }
} 
```  

###/task/edit/{id}  
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "call mom",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 0,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        }
    }
} 
```  

###/task/update  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1, 
    "id": 2,
    "name": "call my mother", 
}  
```  
TaskController update()   
_response_   
```
{
    "status": 200
} 
```  

###/task/delete  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1, 
    "id": 2, 
} 
```  
TaskController delete()   
_response_  
```
{
    "status": 200
} 
```  

### /tasks/today
### /tasks/week
### /tasks/category/{id}
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getMany($filter)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "call mom",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 0,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        },
        {
            "id": "2",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "buy shoes",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 0,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        }        
    }
}
```  

### /tasks/archive
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getArchive()  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "3",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "call mom",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 1,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        },
        {
            "id": "4",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "buy shoes",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 1,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        }        
    }
}
```  
### / (main page)
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getMainPage()  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "3",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "call mom",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 1,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        },
        {
            "id": "4",
            "user_id": 1,
            "category_id": "NULL",
            "task_type": 1,
            "task_name": "buy shoes",
            "task_description": "NULL",
            "task_creation_date": "09/10/2016",
            "task_priority": 1,
            "task_reminder_time": "NULL",
            "is_completed": 1,
            "is_deleted": 0,
            "task_sync_status": 14254564,
        }        
    }
} 
```  
