## TASK ##
Работа с задачами осуществляется посредством класса **task**.

Метод **getOne** – чтение одной задачи по id.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"getOne",
        "data":
            {
                "id":1
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getOne()

**Server response**
```
    {
       "status":"success",
       "data":{
          "id":"26",
          "user_id":"1",
          "category_id":null,
          "task_type":"0",
          "task_name":"call mom",
          "task_description":null,
          "created_at":"2016-09-18 23:33:57",
          "task_reminder_time":null,
          "task_priority":"5",
          "is_completed":"0",
          "task_completion_time":null,
          "is_deleted":"0",
          "task_sync_status":null
       }
    }
```


Метод **getMany** – чтение всех задач без фильтра.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"getMany",
        "data":
            {
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"27",
         "user_id":"4",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-18 23:52:16",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":null
      }
   ]
}
```

Метод **getManyFilter** – чтение всех задач с фильтром.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"getManyFilter",
        "data":
            {
                "category_id": 1
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getManyFilter()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"4",
         "user_id":"1",
         "category_id":"1",
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-19 23:49:24",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"2016-09-18 22:14:54",
         "is_deleted":"0",
         "task_sync_status":null
      },
      {
         "id":"9",
         "user_id":"1",
         "category_id":"1",
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-19 23:49:24",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"2016-09-17 22:15:16",
         "is_deleted":"0",
         "task_sync_status":null
      }
   ]
}
```

Метод **add** – добавление задачи.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"add",
        "data":
            {
                "category_id": 1,
                "task_name": "call prandpa"
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController add()

**Server response**
```
{
    "status":"success",
    "data":"28"
}
```

Метод **update** – обновление задачи.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"update",
        "data":
            {
                "id": 1,
                "task_name": "call dad"
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController update()

**Server response**
```
{
   "status":"success"
}
```

Метод **delete** – удаление задачи.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"delete",
        "data":
            {
                "id": 4
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController delete()

**Server response**
```
{
   "status":"success"
}
``` 

Метод **getArchive** – чтение задач, находящихся в архиве.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"getArchive",
        "data":
            {
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getArchive()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"6",
         "user_id":"1",
         "category_id":"1",
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-19 23:49:24",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"2016-09-17 22:15:16",
         "is_deleted":"0",
         "task_sync_status":null
      },
      {
         "id":"7",
         "user_id":"1",
         "category_id":"1",
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-19 23:49:24",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"1",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":null
      }
      ]
}
``` 
Метод **getBacklog** – чтение задач без категории или времени завершения.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"task",
        "method":"getBacklog",
        "data":
            {
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getBacklog()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"5",
         "user_id":"1",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-19 23:49:24",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":null
      },
      {
         "id":"10",
         "user_id":"1",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":null,
         "created_at":"2016-09-17 21:02:41",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":null
      }
   ]
}