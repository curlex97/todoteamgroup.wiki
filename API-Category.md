## CATEGORY ##
Работа с категориями осуществляется посредством класса **category**.

Метод **getOne** – чтение одной категории по id.

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"category",
        "method":"getOne",
        "data":
            {
                "id":1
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
      "id":"1",
      "category_name":"shop",
      "user_id":"1",
      "is_deleted":"0",
      "category_sync_status":null
   }
}
```


Метод **getMany** – чтение всех категорий пользователя

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"category",
        "method":"getMany",
        "data":
            {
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
         "id":"1",
         "category_name":"shop",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":null
      },
      {
         "id":"6",
         "category_name":"home",
         "user_id":"1",
         "is_deleted":"0",
         "category_sync_status":null
      }
   ]
}
```

Метод **add** – добавление категории.

**Server request**
```
    {
        "user_id":"4",
        "device_id":"web",
        "token":"111",
        "class":"category",
        "method":"add",
        "data":
            {
                "name": "shopping"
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
    "data":"11"
}
```

Метод **update** – обновление категории.

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"category",
        "method":"update",
        "data":
            {
                "id": 11,
                "name": "shoplist"
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController update()

**Server response**
```
{
   "status":"success"
}
```

Метод **delete** – удаление категории

**Server request**
```
    {
        "user_id":"1",
        "device_id":"web",
        "token":"111",
        "class":"category",
        "method":"delete",
        "data":
            {
                "id": 11
            }
    }
```  
*В примере используется вэб браузер "device_id":"web"

**Backend**
CategoryController delete()

**Server response**
```
{
   "status":"success"
}
``` 