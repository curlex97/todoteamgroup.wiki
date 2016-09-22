## SUBTASK ##
Работа с подзадачами осуществляется посредством класса **subtask**.

Метод **getOne** – чтение одной подзадачи по id.

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"subtask",
        "method":"getOne",
        "data":
            {
                "id":1,
                "task_id": 1,
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController getOne()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"1",
      "task_id":"27",
      "name":"by phone",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":null
   }
}
```


Метод **getMany** – чтение всех подзадач

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"subtask",
        "method":"getMany",
        "data":
            {
                "task_id": 27
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController getMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"1",
         "task_id":"27",
         "name":"by phone",
         "is_completed":"0",
         "is_deleted":"0",
         "subtask_sync_status":null
      },
      {
         "id":"2",
         "task_id":"27",
         "name":"on mobile",
         "is_completed":"0",
         "is_deleted":"0",
         "subtask_sync_status":null
      }
   ]
}
```

Метод **add** – добавление подзадачи.

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"subtask",
        "method":"add",
        "data":
            {
                "task_id": 27,
                "name": "call in the evening"
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController add()

**Server response**
```
{
    "status":"success",
    "data":"3"
}
```

Метод **update** – обновление подзадачи.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"subtask",
        "method":"update",
        "data":
            {
                "id": 1,
                "task_id": 27,
                "name": "call dady too"
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController update()

**Server response**
```
{
   "status":"success"
}
```

Метод **delete** – удаление подзадачи.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"subtask",
        "method":"delete",
        "data":
            {
                "id": 4,
                "task_id": 27,
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController delete()

**Server response**
```
{
   "status":"success"
}
``` 