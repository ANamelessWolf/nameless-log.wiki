# Project structure

## SQL folder

A copy of the SQL folder can be found on the [../SQL](https://github.com/ANamelessWolf/nameless-log/tree/master/sql) folder.
 
## Backend structure

### End point

Project end point and include definition is defined in the file `nameless_log.php`. This file is the end point for all services on the nameless-log back end application. The end point is manage using the [URABE REST API](https://github.com/ANamelessWolf/urabe). 

The end point has the following structure

`{{site_url}}/{src_folder}/nameless_log.php/{service_name}?{get_variables}`

**Example:** `http://localhost:1750/nameless_log/src/nameless_log.php/chat_entry?chatId=11`

|Name|Description|
|---|---|
|**site_url**|http://localhost:1750/|
|**src_folder**|nameless_log/src|
|**service_name**|chat_entry|
|**get_variables**|chat_Id|

Some services needs content data on its body, all `Content-Type` is of type `application/json`. All request response are in JSON even exceptions are treated as JSON response via `URABE` that manage errors.

To select the service to execute, the service name is obtained from the URL using the following code.

```php
$content = new WebServiceContent();
$service_name = $content->url_params[0];
```

Then a switch is used to select the service to execute, for more information you can check the [nameless-log.php](https://github.com/ANamelessWolf/nameless-log/blob/master/src/nameless_log.php) file.

### Service folder

Located on the `src/services/` this folder store the back end application services. All services implement the class `HasamiWrapper` from [URABE REST API](https://github.com/ANamelessWolf/urabe). The default configuration for the services can be edited on the `URABE` configuration file located on `src\lib\urabe\UrabeSettings.php`.

By default we have the `GET` verbose blocked, `POST` verbose available, `PUT` and `DELETE` verbose just for logged users.

Validate the file has the following configuration

```php
    "default_GET_status" => ServiceStatus::BLOCKED,
    "default_POST_status" => ServiceStatus::AVAILABLE,
    "default_PUT_status" => ServiceStatus::LOGGED,
    "default_DELETE_status" => ServiceStatus::LOGGED,
```


The services has the name nomenclature `<task>Service.php`. **Example:** The task to manage users should be called `UserService.php`.

The available services are

|Name|Description|File|
|---|---|---|
|**users**|Manage users and access to the application via user access|`UserService.php`
|**contacts**|Manage the list of public user data|`ContactsService.php`
|**chat**|Manage the CRUD for chats|`ChatService.php`
|**chat_member**|Manage the CRUD for chat members|`ChatMembersService.php`
|**chat_entry**|Manage the message entry|`ChatEntryService.php`

### Config folder

Located on the `src/config/`, this folder store the configuration of the application in the `properties.php` file, such settings include the configuration to MySQL database and the name of the administrator.

The file `server_response.php` includes the response messages return from the web services.

Also the application exceptions are stored here.

### Lib folder

Located on the `src/lib/`, this folder include the php external libraries such as the `[URABE REST API](https://github.com/ANamelessWolf/urabe)` this library is needed to run the application.

### Utils folder

Located on the `src/utils/`, this folder saves utility functions and classes. Here we have a class called `Caterpillar` used for encryption and the `ServiceUtils` file that stores the common functions available to all classes.

### CMD folder

Located on the `src/cmd/` contains PHP scripts used to install the application

### Model folder

Located on the `src/model/`, contains the model data used inside the services. Currently used for the chat and user access.

### Table definition folder

Located on the `src/table_definitions/` contains the JSON table definition created from URABE API. The path to this folder can be configured on the `UrabeSettings.php` file.

By default it has to be configured with the following path.

```php
    "table_definitions_path" =>$_SERVER['DOCUMENT_ROOT'].DIRECTORY_SEPARATOR. "nameless_log". DIRECTORY_SEPARATOR."src". DIRECTORY_SEPARATOR ."table_definitions". DIRECTORY_SEPARATOR,
```



