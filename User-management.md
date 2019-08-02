# User service
Endpoints for retrieving information about users or to run tasks that involves a user.

**Base URL:** `{{site_url}}/nameless_log.php/users`

## Available Services

|Verbose|---|---|---|---|---|---|
|---|---|---|---|---|---|---|
| **POST** | [login](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#login)|[logout](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#logout)|[session](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#check-session)|[list](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#list-users)|[get](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#get-user)|[get](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#get-user)|[update](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#update-user)
|**PUT**|[register](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#register-user)|-|-|-|-|-|
|**DELETE**|[delete](https://github.com/ANamelessWolf/nameless-log/wiki/User-management#delete-user)|-|-|-|-|-|

## Login 

Sends a web request with the login credentials that allows to connect in to the chat system. If the system identifies the user the system retrieves a token. This token will be used in future transactions.

**Base URL:** `{{site_url}}/nameless_log.php/users?uAction=login`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

| PARAMS||
|---|---|
| uAction | login |

**Body:** 

```json
{
    "username": "nameless",
    "pass": "pass123"
}
```
**Response:**

`Ok Response`

```json
{
    "succeed": true,
    "token": "0eab83606f92785f7411ce5342adbe5ca5dbcdc4"
}
```

`Error Response`

```json
{
    "succeed": false,
    "error": "Invalid login, check your credentials"
}
```

## Logout

Sends a web request that logouts the current user from the system. 

**Base URL:** `{{site_url}}/nameless_log.php/users?uAction=logout`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

| PARAMS||
|---|---|
| uAction | logout|

**Body:** `NONE`

**Response:**

`Ok Response`

```json
{
    "succeed": true,
    "message": "Logged out from the system"
}
```

## Check Session

Sends a web request to select the user access token. When the user is not logged this request
returns null.

**Base URL:** `{{site_url}}/nameless_log.php/users?uAction=check_session`

**Verbose:** `POST`

| PARAMS||
|---|---|
| uAction | check_session|

**Body:** `NONE`

**Response:** `961663b6f80212d09190459bb59cf0932889a5f9`

## List Users

Sends a web request to select all user data. Only the system administrator can execute this command.

**Base URL:** `{{site_url}}/nameless_log.php/users?uAction=list`

**Verbose:** `POST`

| PARAMS||
|---|---|
| uAction | list|

**Body:** `NONE`

**Response:** 

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "message": "Selection succeed",
    "result": [
        {
            "userId": 1,
            "username": "nameless",
            "pass": "Necron98"
        }
        {
            "userId": 2,
            "username": "testUser",
            "pass": "pass123"
        }
    ],
    "size": 3,
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "Error executing the service.You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Get User

Sends a web request to select the user data by its id. Only the system administrator can view any user, otherwise the logged user can only select his data.

**Base URL:** `{{site_url}}/nameless_log.php/users?uAction=get_user`

**Verbose:** `POST`

| PARAMS||
|---|---|
| uAction | get_user|

**Body:** 

```
{
   "userId" : 16
}
```

**Response:** 

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "message": "Selection succeed",
    "result": [
        {
            "userId": 16,
            "username": "nameless",
            "pass": "dafb02df0abdcd65dfc8150241652b0018206300"
        }
    ],
    "size": 1,
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "Error executing the service.You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Update User

Sends a web request that allows to update the user data. The user is selected by its id, the condition parameter from the body stores the user id. Only the system administrator can update any user, otherwise the logged user can only update his data. Currently the user table only allows to update the user password. 

**Base URL:** `{{site_url}}/nameless_log.php/users

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```
{
  "values": {
	"pass": "Necron98"
  },
  "condition": 16
}
```

**Response:** 

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "succeed": true,
    "affected_rows": 0,
    "result": [],
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "Error executing the service.You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Register User

Sends a web request that allows to create a new user data. Only the system administrator can create new users.
The system validate user name duplicates

**Base URL:** `{{site_url}}/nameless_log.php/users

**Verbose:** `PUT`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```
{
  "values": {
	"pass": "Necron98"
  },
  "condition": 16
}
```

**Response:** 

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "succeed": true,
    "affected_rows": 0,
    "result": [],
    "error": null
}
```

`Duplicate user`

**Status Code:** `200 OK`

```json
{
    "succeed": false,
    "error": "The username is already registered",
    "affected_rows": 0,
    "result": []
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "Error executing the service.You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Delete User

Sends a web request that allows to deletes an user. User deletion is run in cascade, will erase all messages written by this user an be removed from all chats. Only the system administrator can delete users. The body receives the id of the user to be deleted as the condition parameter value.

**Base URL:** `{{site_url}}/nameless_log.php/users

**Verbose:** `DELETE`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```
{
  "condition": 16
}
```

**Response:** 

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "succeed": true,
    "affected_rows": 1,
    "result": [],
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "Error executing the service.You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```






