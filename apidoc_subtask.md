# Plan And Do API documentation

## SUBTASKS

### /subtasks
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
TaskController getMany()  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "task_id": 8,
            "name": "bread",
            "is_completed": 0,
            "is_deleted": 0,
            "subtask_sync_status": 14254564,
        },
        {
            "id": "2",
            "user_id": 1,
            "task_id": 8,
            "name": "cabbage",
            "is_completed": 0,
            "is_deleted": 0,
            "subtask_sync_status": 14254564,
        },        
    }
}
```  

### /subtask/add  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1,
    "name": "milk",
} 
```  
SubtaskController add()  
_response_  
```
{
    "status": 200,
    "data": {
             "id": 6
            }
} 
```  

###/subtask/update  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1, 
    "id": 4,
    "name": "milk fat free", 
} 
```  
SubTaskController update()   
_response_  
```
{
    "status": 200
}  