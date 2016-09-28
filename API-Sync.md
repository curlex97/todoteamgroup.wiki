## Sync ##
Процесс синхронизации клиента и сервера регламентируется классом **Sync**. Инициализация процесса синхронизации производиться методом **startSync**. Проанализировав ответ сервера, приложение принимает решение о необходимости  синхронизации устройства с сервером и инициализирует этот процесс.

Синхронизациия устройства производиться путем последовательного вызова методов данного класса в определенном порядке и зависит от степени рассинхронизации мобильного устройства и сервера.

Метод **startSync**  – Инициализирует процесс синхронизации. Ответ данного метода позволяет принять решение о необходимости проведения той или иной процедуры синхронизации в случае если такая необходимость присутствует.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"startSync",
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController startSync()

**Server response**

     {
       "status":"succsess",
       "data":
           {
                "syncUsers":1,
                "syncSettings ":1,
                "syncCategories ":1,
                "syncTasks ":1,
                "syncSubtasks ":1
            }
    }
*В данном случае синхронизация не требуется. Если какой-либо ключ массива data вернет 0 - необходимо провести синхронизацию. При этом необходимо помнить, что если в базе данных рассинхронизированы несколько таблиц - таблицы содержащие внешние ключи вызываются в последнюю очередь. (Например, при рассинхронизации таблиц Tasks и Subtasks вначале вызывается метод syncTasks и лишь затем метод syncSubtasks)

----------

Метод **syncUsers**  – Применяется для получения изменившихся данных из таблицы `users`.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"syncUsers",
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController syncUsers()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
				"id":"1",
				"name":"Johny Doe",
				"email":"johndoe@mailinator.com",
				"salt":"$2a$10$Yb.A81uZXP4qGvsnRXVzEw$",
				"password":"$2a$10$Yb.A81uZXP4qGvsnRXVzEuu5claObVzPT1.69tnJC0UOijEnPXBmm",
				"created_at":1474707323,
				"lastvisit_date":1474707323,
				"user_sync_status":1474708765
			}
	}

----------

Метод **syncSettings**  – Применяется для получения изменившихся данных из таблицы `settings`.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"syncSettings"
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController syncSettings()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
				"id":"1",
				"user_id":"1",
				"start_page":"today",
				"page_type":"box",
				"date_format":"dd\/mm\/yy",
				"time_format":"12",
				"start_day":"monday",
				"settings_sync_status":1474706543
			}
	}

----------

Метод **syncCategories**  – Применяется для получения изменившихся данных из таблицы `categories`.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"syncCategories"
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController syncCategories()

**Server response**

    {
    	"status":"succsess",
    	"data":
			[
		      {
		         "id":"1",
		         "category_name":"shoping",
		         "user_id":"1",
		         "is_deleted":"0",
		         "category_sync_status":1474706543
		      },
		      {
		         "id":"6",
		         "category_name":"flat and home",
		         "user_id":"1",
		         "is_deleted":"0",
		         "category_sync_status":1474706765
		      }
		   ]
	}

----------


Метод **syncTasks**  – Применяется для получения изменившихся данных из таблицы `tasks`.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"syncTasks"
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController syncTasks()

**Server response**

    {
    	"status":"succsess",
    	"data":
			[
		      {
		         "id":"4",
		         "user_id":"1",
		         "category_id":"1",
		         "task_type":"0",
		         "task_name":"call mom",
		         "task_description":null,
		         "created_at":1474704323,
		         "task_reminder_time":null,
		         "task_priority":"1",
		         "is_completed":"0",
		         "task_completion_time":1474707543,
		         "is_deleted":"0",
		         "task_sync_status":1474704323
		      },
		      {
		         "id":"9",
		         "user_id":"1",
		         "category_id":"1",
		         "task_type":"0",
		         "task_name":"call mom",
		         "task_description":null,
		         "created_at":1474704003,
		         "task_reminder_time":null,
		         "task_priority":"1",
		         "is_completed":"0",
		         "task_completion_time":1474707773,
		         "is_deleted":"0",
		         "task_sync_status":1474704323
		      }
		   ]
	}

----------



Метод **syncSubtasks**  – Применяется для получения изменившихся данных из таблицы `subtasks`.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"567-567-567-567",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"sync",
    	"method":"syncSubtasks"
		"data":
    		{
    			"lst":1474708765
    		}
    }

**Backend**

SyncController syncSubtasks()

**Server response**

    {
    	"status":"succsess",
    	"data": 
			[
		        {
		            "id": "1",
		            "user_id": 1,
		            "task_id": 8,
		            "name": "bread and cake",
		            "is_completed": 0,
		            "is_deleted": 0,
		            "subtask_sync_status": 14254564,
		        },
		        {
		            "id": "2",
		            "user_id": 1,
		            "task_id": 8,
		            "name": "cabbage",
		            "is_completed": 1,
		            "is_deleted": 0,
		            "subtask_sync_status": 14254564,
		        }
	    	]
	}

----------