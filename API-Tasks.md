## TASK ##
Работа с задачами осуществляется посредством класса **task**.

Метод **getOne** – чтение одной задачи по id.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getOne",
   "data":{
      "id":"48"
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
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy products",
      "task_description":null,
      "created_at":"1475425051",
      "task_reminder_time":"1475591463",
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":"1475677863",
      "is_deleted":"0",
      "task_sync_status":"1475414251",
      "subtasks":[]
   }
}
```


Метод **getMany** – чтение всех задач без фильтра.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getMany",
   "data":{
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
         "id":"48",
         "user_id":"8",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products",
         "task_description":null,
         "created_at":"1475425051",
         "task_reminder_time":"1475591463",
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"1475677863",
         "is_deleted":"0",
         "task_sync_status":"1475414251"
      },
      {
         "id":"49",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":"call mother today",
         "created_at":"1475425226",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"1475418663",
         "is_deleted":"0",
         "task_sync_status":"1475414426"
      }
   ]
}
```

Метод **getManyFilter** – чтение всех задач с фильтром.

**Server request**
```
Formatted JSON Data
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getManyFilter",
   "data":{
      "task_completion_time":"today"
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
         "id":"49",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":"call mother today",
         "created_at":"1475425226",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"1475418663",
         "is_deleted":"0",
         "task_sync_status":"1475414426"
      }
   ]
}
```

Метод **getMainPage** – чтение всех задач с фильтром.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getMainPage",
   "data":{}
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController getMainPage()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"49",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":"call mother today",
         "created_at":"1475425226",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":"1475418663",
         "is_deleted":"0",
         "task_sync_status":"1475414426"
      }
   ]
}
```

Метод **add** – добавление задачи.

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
      "created_at":1475280010,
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
{
   "status":"success",
   "data":{
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy products",
      "task_description":null,
      "created_at":"1475425051",
      "task_reminder_time":"1475591463",
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":"1475677863",
      "is_deleted":"0",
      "task_sync_status":"1475414251"
   }
}
```

Метод **addMany** – добавление задачи.

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"task",
   "method":"addMany",
   "data":[
      {
         "id":null,
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products",
         "task_description":null,
         "created_at":1476037410,
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":null
      },
      {
         "id":null,
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products",
         "task_description":null,
         "created_at":1476037410,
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
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController addMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"1",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037342"
      },
      {
         "id":"2",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037342"
      }
   ]
}
```

Метод **update** – обновление задачи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"update",
   "data":{
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy food products",
      "task_description":null,
      "created_at":1475425051,
      "task_reminder_time":1475591463,
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":1475677863,
      "is_deleted":"0",
      "task_sync_status":1475414251
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController update()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy food products",
      "task_description":null,
      "created_at":"1475414251",
      "task_reminder_time":"1475580663",
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":"1475667063",
      "is_deleted":"0",
      "task_sync_status":"1475414899"
   }
}

```
Метод **updateMany** – обновление задачи.

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"task",
   "method":"updateMany",
   "data":[
      {
         "id":"1",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037342"
      },
      {
         "id":"2",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037342"
      }
   ]
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController updateMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"1",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037527"
      },
      {
         "id":"2",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037527"
      }
   ]
}
```

Метод **delete** – удаление задачи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"delete",
   "data":{
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy food products",
      "task_description":null,
      "created_at":1475425051,
      "task_reminder_time":1475591463,
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":1475677863,
      "is_deleted":"1",
      "task_sync_status":1475414899
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController delete()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"48",
      "user_id":"8",
      "category_id":null,
      "task_type":"1",
      "task_name":"buy food products",
      "task_description":null,
      "created_at":"1475425802",
      "task_reminder_time":"1475580663",
      "task_priority":"1",
      "is_completed":"0",
      "task_completion_time":"1475667063",
      "is_deleted":"1",
      "task_sync_status":"1475414899"
   }
}
``` 
Метод **deleteMany** – удаление задачи.

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"task",
   "method":"deleteMany",
   "data":[
      {
         "id":"1",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"1",
         "task_sync_status":"1476037342"
      },
      {
         "id":"2",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"1",
         "task_sync_status":"1476037342"
      }
   ]
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController deleteMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"1",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037527"
      },
      {
         "id":"2",
         "user_id":"1",
         "category_id":null,
         "task_type":"1",
         "task_name":"buy products for birthday",
         "task_description":null,
         "created_at":"1476037410",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1476037527"
      }
   ]
}
``` 

Метод **getArchive** – чтение задач, находящихся в архиве.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getArchive",
   "data":{}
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
         "id":"50",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"call mom",
         "task_description":"call mother today",
         "created_at":"1475415086",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"1",
         "task_completion_time":"1475407863",
         "is_deleted":"0",
         "task_sync_status":"1475415114"
      }
   ]
}
``` 
Метод **getBacklog** – чтение задач без категории или времени завершения.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"getBacklog",
   "data":{}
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
         "id":"41",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"",
         "task_description":null,
         "created_at":"1475420296",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1475409496"
      },
      {
         "id":"42",
         "user_id":"8",
         "category_id":null,
         "task_type":"0",
         "task_name":"",
         "task_description":null,
         "created_at":"1475420337",
         "task_reminder_time":null,
         "task_priority":"1",
         "is_completed":"0",
         "task_completion_time":null,
         "is_deleted":"0",
         "task_sync_status":"1475409537"
      }
   ]
}
```
Метод **search** – посик задач и подзадач

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"task",
   "method":"search",
   "data":{"search":"buy"}
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
TaskController search()

**Server response**
```
{
   "status":"success",
   "data":{
      "task":[         
         {
            "id":"48",
            "user_id":"8",
            "category_id":null,
            "task_type":"1",
            "task_name":"buy food products",
            "task_description":null,
            "created_at":"1475425802",
            "task_reminder_time":"1475580663",
            "task_priority":"1",
            "is_completed":"0",
            "task_completion_time":"1475667063",
            "is_deleted":"1",
            "task_sync_status":"1475414899"
         }
      ],
      "subtask":[]
   }
}
