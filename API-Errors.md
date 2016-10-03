## ERRORS ##

Неправльный id записи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getOne",
   "data":{
      "id":"480"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getOne()

**Server response**
```
{"status":"error","message":"No record found"}
```


Неправльное поле "name" в запросе.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"add",
   "data":{
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "name":"buy products",
      "task_description":null,
      "created_at":null,
      "task_reminder_time":1475602263,
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":1475688663,
      "is_deleted":"0",
      "task_sync_status":null
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController add()

**Server response**
```
{"status":"error","message":"Invalid field input"}
```

Невалидное поле "task_reminder_time" в запросе.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"add",
   "data":{
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy products",
      "task_description":null,
      "created_at":null,
      "task_reminder_time":0,
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":1475688663,
      "is_deleted":"0",
      "task_sync_status":null
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController add()

**Server response**
```
{"status":"error","message":"Invalid task_reminder_time input"}
```