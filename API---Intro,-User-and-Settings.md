## Основные положения ##
В данном разделе рассмотрены основные правила работы с API: управление доступом, формирование запросов и обработка ответов.

**Доступ к API**

При каждом запросе к API необходимо передавать авторизационные переменные: 

- Идентификатор учетной записи пользователя **user_id**
- Идентификатор устройства **device_id**
- Cпециальный токен доступа **token**

*device_id вэб браузера - **web**

**Отправка запросов**
Чтобы сделать запрос к API, необходимо отправить POST запрос с указанием соответствующих параметров по адресу: https://plan-and-do.pro/api
Все параметры запросов можно разделить на общие параметры для всех запросов и специфичные для конкретной операции. Параметры могут быть обязательными и необязательными.
**Общие параметры:**


- user_id: (int) id учетной записи пользователя, обязательный параметр.
- device_id: (string) идентификатор устройства пользователя, обязательный параметр.
- token: (string) специальный токен доступа к API. Обязательный параметр.
- class: (string) класс операции. Все операции API разделены на логические классы. Обязательный параметр.
- method: (string) непосредственно название самой операции. Обязательный параметр.
- data (array) дополнительные данные. Необязательный параметр.

Детальную информацию по каждому классу и их методам, а также соответствующим специфичным параметрам, смотрите далее в документации.
Чтобы выполнить POST-запрос для передачи данных на сервер, необходимо использовать  JSON формат (**при этом важно помнить, что JSON работает только с кодировкой UTF-8**).

**Обработка ответов**

Ответ на POST запрос всегда возвращается в кодировке UTF-8  в формате JSON. Ответ всегда содержит поле status, которое может принимать значения **error** или **success**. 

**error:** означает, что при попытке выполнить запрос произошла ошибка. При этом детальное описание ошибки будет возвращено в поле message. 
    
    {
    	"status":"error",
    	"message":"Autorization required"
    }
**success:** запрос выполнен успешно. При этом, в зависимости от выполненной операции, сервер может возвратить дополнительные данные в поле data. В поле data может содержаться массив.

    {
		"status":"succsess",
		"data":
			{
				"user_id":"1",
				"user_name":"John Doe",
				"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk"
			}
	}
## User ##
Работа с пользователями осуществляется посредством класса **user**.
Метод **register** – осуществляет регистрацию пользователя на сервисе.

**Server request**

    {
    	"user_id":"",
    	"device_id":"web",
    	"token":"",
    	"class":"user",
    	"method":"register",
    	"data":
    		{
    			"name":"John Doe",
    			"email":"johndoe@mail.com",
    			"password":"123456"
    		}
    }

*В примере используется вэб браузер "device_id":"web" 

**Backend**
UserController register()

**Server response**

    {
    	"status":"succsess",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"data":
    		{
    			"users":
    				{
    					"user_id":"1",
    					"name":"John Doe",
    					"email":"johndoe@mail.com",
    					"salt":"$2a$10$QEyURWmALdMFS38QeS.KcA$",
    					"password":"$2a$10$QEyURWmALdMFS38QeS.Kc.gHj4DEefLl04IdsAt5e.oS6jS1K.Mbe",
    					"created_at":"2016-09-22 20:30:54",
    					"lastvisit_date":"2016-09-22 20:30:54",
    					"user_sync_status":"2016-09-22 20:30:54"
    				},
    			"settings":
    				{
    					"id":"1",
    					"user_id":"1",
    					"start_page":"today",
    					"page_type":"box",
    					"date_format":"dd\/mm\/yy",
    					"time_format":"24",
    					"time":"2016-09-22 20:30:54"
    				},
    			"categories":
    				[
    					{
    						"id":"1",
    						"category_name":"Personal",
    						"user_id":"1",
    						"is_deleted":"0",
    						"category_sync_status":"2016-09-22 20:30:54"
    					},
    					{
    						"id":"2",
    						"category_name":"Shopping",
    						"user_id":"1",
    						"is_deleted":"0",
    						"category_sync_status":"2016-09-22 20:30:54"
    					},
    					{
    						"id":"3",
    						"category_name":"Work",
    						"user_id":"1",
    						"is_deleted":"0",
    						"category_sync_status":"2016-09-22 20:30:54"
    	

----------
Метод **login**  – осуществляет авторизацию пользователя на сервисе.

**Server request**

    {
    	"user_id":"1",
	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"user",
    	"method":"login",
    	"data":
			{
				"email":"johndoe@mail.com",
				"password":"TcxbToQ33f"
			}
    }

*В случае неудачной попытки авторизации по токену, будут использоваться данные из поля data

**Backend**

UserController login()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"user_id":"1",
    			"user_name":"John Doe",
    			"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk"
    		}
    }

----------

Метод **logout**  – осуществляет разлогинивание  пользователя на сервисе.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"user",
    	"method":"logout"
    }

**Backend**

UserController logout()

**Server response**

    {
    	"status":” success”,
    }

----------

Метод **getProfile**  – применяется для получения данных пользователя из базы.

**Server request**

    {
	    "user_id":"1",
	    "device_id":"web",
	    "token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
	    "class":"user",
	    "method":"getProfile"
    }

**Backend**

UserController getProfile()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"name":"John Doe",
    			"email":"johndoe@mail.com"
    		}
    }

----------

Метод **changePassword**  – осуществляет сброс текущего пароля, генерацию и отправку нового пароля на email указанный пользователем.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"user",
    	"method":"changePassword",
    	"data":
    		{
    			"email":"johndoe@mail.com"
    		}
    }

**Backend**

UserController changePassword()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"id":"1",
    			"name":"John Doe",
    			"email":"johndoeyui@mail.com",
    			"salt":"$2a$10$dp9GMmJykcJEwMu3fmvhpw$",
    			"password":"$2a$10$dp9GMmJykcJEwMu3fmvhpumM0oprj44FGytSa2ZK.EPkcGOKlVmgC",
    			"created_at":"2016-09-19 18:43:13",
    			"lastvisit_date":"2016-09-19 18:43:13",
    			"user_sync_status":"2016-09-19 19:11:56"
    		}
    }

----------

Метод **changeEmail**  – осуществляет смену электронного адреса пользователем.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"user",
    	"method":"changeEmail",
    	"data":
    		{
    			"current_email":"johndoe@mail.com",
    			"new_email":"johndoe_new@mail.com"
    		}
    }

**Backend**

UserController changeEmail()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"id":"1",
    			"name":"John Doe",
    			"email":"johndoe_new@mail.com",
    			"salt":"$2a$10$YpROEADqrjpxggoUT.ubpA$",
    			"password":"$2a$10$YpROEADqrjpxggoUT.ubp.4NTS0P6x6KbzLjYI4SspbFjsO7d6L4W",
    			"created_at":"2016-09-17 23:41:42",
    			"lastvisit_date":"2016-09-19 20:25:52",
    			"user_sync_status":"2016-09-19 20:34:02"
    		}
    }

----------
## Settings ##
Работа с пользовательскими настройками осуществляется посредством класса **Settings**.

Метод **getSettings**  – Применяется для получения пользовательских настроек из базы.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"setting",
    	"method":"getSettings"
    }

**Backend**

SettingsController getSettings()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"start_page":"tomorrow",
    			"page_type":"box",
    			"date_format":"mm\/dd\/yy",
    			"time_format":"12",
    			"start_day":"sunday",
    			"user_categories":
    				{
    					"1":"Fishing",
    					"2":"Birthday"
    				}
    		}
    }

----------

Метод **setSettings**  – Применяется для обновления пользовательских настроек в базе.

**Server request**

    {
    	"user_id":"1",
    	"device_id":"web",
    	"token":"JDJhJDEwJEhMVG4veXpiYzA1VE1IbEVTTVFUcEEk",
    	"class":"setting",
    	"method":"setSettings",
    	"data":
    		{
    			"start_page":"tomorrow",
    			"date_format":"DD\/MM\/YY",
    			"time_format":"12",
    			"start_day":"monday"
    		}
    }

**Backend**

SettingsController setSettings()

**Server response**

    {
    	"status":"succsess",
    	"data":
    		{
    			"id":"1",
    			"user_id":"1",
    			"start_page":"tomorrow",
    			"page_type":"box",
    			"date_format":"DD\/MM\/YY",
    			"time_format":"12",
				"start_day":"sunday",
    			"settings_sync_status":"2016-09-19 23:03:01"
    		}
    }

----------