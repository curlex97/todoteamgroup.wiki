## SUBTASK ##
Работа с подзадачами осуществляется посредством класса **subtask**.

Метод **getOne** – чтение одной подзадачи по id.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"subtask",
   "method":"getOne",
   "data":{
      "id":"13",
      "task_id":"47"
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
      "id":"13",
      "task_id":"47",
      "name":"milk",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":"1475417865"
   }
}
```


Метод **getMany** – чтение всех подзадач

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"subtask",
   "method":"getMany",
   "data":{"task_id":47}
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
         "id":"13",
         "task_id":"47",
         "name":"milk",
         "is_completed":"0",
         "is_deleted":"0",
         "subtask_sync_status":"1475417865"
      },
      {
         "id":"14",
         "task_id":"47",
         "name":"water",
         "is_completed":"0",
         "is_deleted":"0",
         "subtask_sync_status":"1475418033"
      }
   ]
}
```

Метод **add** – добавление подзадачи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"subtask",
   "method":"add",
   "data":{
      "task_id":"47",
      "name":"milk",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":null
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
   "data":{
      "id":"13",
      "task_id":"47",
      "name":"milk",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":"1475417865"
   }
}
```

Метод **update** – обновление подзадачи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"subtask",
   "method":"update",
   "data":{
      "id":"13",
      "task_id":"47",
      "name":"chocolate milk",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":"1475417865"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController update()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"13",
      "task_id":"47",
      "name":"chocolate milk",
      "is_completed":"0",
      "is_deleted":"0",
      "subtask_sync_status":"1475418150"
   }
}
```

Метод **delete** – удаление подзадачи.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"subtask",
   "method":"delete",
   "data":{
      "id":"13",
      "task_id":"47",
      "name":"chocolate milk",
      "is_completed":"0",
      "is_deleted":"1",
      "subtask_sync_status":"1475418150"
   }
}

```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
SubtaskController delete()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"13",
      "task_id":"47",
      "name":"chocolate milk",
      "is_completed":"0",
      "is_deleted":"1",
      "subtask_sync_status":"1475418150"
   }
}
``` 