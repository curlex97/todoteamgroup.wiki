# Plan And Do API documentation

## USER

### /user/register:  
POST  _request_  
```
{
    "name": "osovskaya", 
    "email": "osovskaya@example.com", 
    "password": "12345"
} 
```  
UserController add()  
_response_  
```
{
    "status": 200,
    "data": {
             "id": 1
            }
} 
```  

###/user/login:  
GET  _request_  
```
empty
```  
UserController login()  
_response_  
```
{
    "status": 200
}
```  
GET ?token=abc...123&device_id=456aaa  
_request_  
 ```
 empty
 ```  
UserController login()  
_response_   
```
{
    "status": 200
}
```  

###/user/authorize:  
POST _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa", 
    "email": "osovskaya@example.com", 
    "password": "12345"
}  
```  
UserController authorize()  
_response_  
```
{
    "status": 200
}
```  
 
###/user/logout:  
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
UserController logout()  
_response_  
```
{
    "status": 200
}
```  

###/user/profile/{id}:  
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
UserController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "name": "osovskaya",
            "email": "osovskaya@gmail.com",
            "created_at": "09/10/2016",
            "lastvisit_date": "09/10/2016",
            "user_sync_status": 14254564,
        }
    }
}
```  

###/user/edit/{id}:  
GET ?token=abc...123&device_id=456aaa  
_request_  
  ```
  empty
  ```  
UserController getOne($id)  
_response_  
```
{
    "status": 200,
    "data": {
        {
            "id": "1",
            "name": "osovskaya",
            "email": "osovskaya@gmail.com",
            "created_at": "09/10/2016",
            "lastvisit_date": "09/10/2016",
            "user_sync_status": 14254564,
        }
    }
}
```  

###/user/update:  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "id": 1, 
    "name": "tatyana osovskaya", 
} 
```  
UserController update()   
_response_  
```
{
    "status": 200
} 
```  

###/user/changepassword:  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "email": "tatyana.osovskaya@gmail.com", 
} 
```  
UserController changePassword($email)   
_response_  
```
{
    "status": 200
} 
```  
###/user/cleardata  
POST  _request_  
```
{
    "token": "abc...123", 
    "device_id": "456aaa",
    "id": 1, 
} 
```  
UserController cleardata()   
_response_  
```
{
    "status": 200
} 
```  