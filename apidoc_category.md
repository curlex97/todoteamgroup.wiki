# Plan And Do API documentation

## CATEGORIES

### /categories
GET ?token=abc...123&device_id=456aaa  

>  передаём также user_id

_request_  
  ```
  empty
  ```  
CategoryController getMany()  

> Нам не нужен is_deleted

_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_name": "work",
            "is_deleted": 0,
            "category_sync_status": 14254564,
        },
        {
            "id": "2",
            "user_id": 1,
            "category_name": "home",
            "is_deleted": 0,
            "category_sync_status": 14254564,
        }        
    }
}
```  

### /category/{id}:   
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
CategoryController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_name": "work",
            "is_deleted": 0,
            "category_sync_status": 14254564,
        },
    }
}
```  

### /category/add  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "user_id": 1,
    "category_name": "movies",
} 
```  
CategoryController add()  
_response_  
```
{
    "status": 200,
    "data": {
             "id": 3
            }
} 
```  

###/category/edit/{id}  
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
CategoryController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "user_id": 1,
            "category_name": "work",
            "is_deleted": 0,
            "category_sync_status": 14254564,
        },
    }
} 
```  

###/category/update  
POST  _request_  
```
{
    "token": "abc...123",
    "device_id": "456aaa",
    "user_id": 1,
    "id": 3,
    "category_name": "films",
} 
```  
CategoryController update()   
_response_  
```
{
    "status": 200
} 
```  

###/category/delete  
POST  _request_  
```
{
    "token": "abc...123",
    "device_id": "456aaa",
    "user_id": 1,
    "id": 3, 
} 
```  
CategoryController delete()   
_response_  
```
{
    "status": 200
} 
```  

