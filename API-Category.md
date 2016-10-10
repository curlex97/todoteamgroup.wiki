## CATEGORY ##
Работа с категориями осуществляется посредством класса **category**.

Метод **getOne** – чтение одной категории по id.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"category",
   "method":"getOne",
   "data":{
      "id":17,
      "user_id":"8"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController getOne()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"17",
      "category_name":"Personal",
      "user_id":"8",
      "is_deleted":"0",
      "category_sync_status":"1475349875"
   }
}
```


Метод **getMany** – чтение всех категорий пользователя

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"category",
   "method":"getMany",
   "data":{
      "user_id":"8"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController getMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"17",
         "category_name":"Personal",
         "user_id":"8",
         "is_deleted":"0",
         "category_sync_status":"1475349875"
      },
      {
         "id":"18",
         "category_name":"Shopping",
         "user_id":"8",
         "is_deleted":"0",
         "category_sync_status":"1475349875"
      },
      {
         "id":"19",
         "category_name":"Work",
         "user_id":"8",
         "is_deleted":"0",
         "category_sync_status":"1475349875"
      }
   ]
}
```

Метод **add** – добавление категории.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"category",
   "method":"add",
   "data":{
      "category_name":"Movies",
      "user_id":"8",
      "is_deleted":"0",
      "category_sync_status":null
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController add()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"20",
      "category_name":"Movies",
      "user_id":"8",
      "is_deleted":"0",
      "category_sync_status":"1475418715"
   }
}
```
Метод **addMany** – добавление категории.

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"category",
   "method":"addMany",
   "data":[
      {
         "id":null,
         "category_name":"Movies",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":null
      },
      {
         "id":null,
         "category_name":"Shopping",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":null
      }
   ]
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController addMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"7",
         "category_name":"Movies",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038522"
      },
      {
         "id":"8",
         "category_name":"Shopping",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038523"
      }
   ]
}
```

Метод **update** – обновление категории.

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"category",
   "method":"update",
   "data":{
      "id":"20",
      "category_name":"Films",
      "user_id":"8",
      "is_deleted":"0",
      "category_sync_status":"1475418715"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController update()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"20",
      "category_name":"Films",
      "user_id":"8",
      "is_deleted":"0",
      "category_sync_status":"1475418902"
   }
}
```
Метод **updateMany** – обновление категории.

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"category",
   "method":"updateMany",
   "data":[
      {
         "id":"7",
         "category_name":"My Movies",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038522"
      },
      {
         "id":"8",
         "category_name":"My Shopping",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038523"
      }
   ]
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController updateMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"7",
         "category_name":"My Movies",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038625"
      },
      {
         "id":"8",
         "category_name":"My Shopping",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":"1476038625"
      }
   ]
}
```
Метод **delete** – удаление категории

**Server request**
```
{
   "user_id":"8",
   "device_id":"web",
   "token":"JDJhJDEwJFpIU0V1eUI0V05NbFJ4clpVaUFHYUEk",
   "class":"category",
   "method":"delete",
   "data":{
      "id":"20",
      "category_name":"Films",
      "user_id":"8",
      "is_deleted":"1",
      "category_sync_status":"1475418902"
   }
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController delete()

**Server response**
```
{
   "status":"success",
   "data":{
      "id":"20",
      "category_name":"Films",
      "user_id":"8",
      "is_deleted":"1",
      "category_sync_status":"1475418902"
   }
}
``` 
Метод **deleteMany** – удаление категории

**Server request**
```
{
   "user_id":"1",
   "device_id":"web",
   "token":"JDJhJDEwJEdna3NGVE5wMnY1NUcxcXJlYUR4QXck",
   "class":"category",
   "method":"deleteMany",
   "data":[
      {
         "id":"7",
         "category_name":"My Movies",
         "user_id":"1",
         "is_deleted":"1",
         "category_sync_status":"1476038722"
      },
      {
         "id":"8",
         "category_name":"My Shopping",
         "user_id":"1",
         "is_deleted":"1",
         "category_sync_status":"1476038723"
      }
   ]
}
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController deleteMany()

**Server response**
```
{
   "status":"success",
   "data":[
      {
         "id":"7",
         "category_name":"My Movies",
         "user_id":"1",
         "is_deleted":"1",
         "category_sync_status":"1476038625"
      },
      {
         "id":"8",
         "category_name":"My Shopping",
         "user_id":"1",
         "is_deleted":"1",
         "category_sync_status":"1476038625"
      }
   ]
}
```