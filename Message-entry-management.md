# Message entries service

Endpoints for listing, adding or removing message entries in to a chat.

**Base URL:** `{{site_url}}/nameless_log.php/chat_entry`

## Available Services

|Verbose|---|---|
|---|---|---|
| **POST** | [list](https://github.com/ANamelessWolf/nameless-log/wiki/Message-entry-management#list-entries)|[last-ten](https://github.com/ANamelessWolf/nameless-log/wiki/Message-entry-management#last-ten-entries)
|**PUT**|[add](https://github.com/ANamelessWolf/nameless-log/wiki/Message-entry-management#add-entry)|-|-|
|**DELETE**|[remove](https://github.com/ANamelessWolf/nameless-log/wiki/Message-entry-management#remove-entry)|-|-|

## List entries

Sends a web request that retrieves all entries for the given chat. The system validates the logged user and only retrieves the messages if the user is a member of the chat. The messages are sorted from older to newest.
The chat id is passed on the URL.

**Base URL:** `{{site_url}}/nameless_log.php/chat_entry?chatId=11&uAction=list`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

| PARAMS||
|---|---|
| chatId| 11 |
| uAction | login |

**Body:** `None`

**Response:**

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "message": "Selection succeed",
    "result": [
        {
            "username": "anima",
            "entryId": 1,
            "entry": "Mensaje de prueba",
            "creation_time": "08-06-19",
            "memberId": 5
        },
        {
            "username": "anima",
            "entryId": 2,
            "entry": "Mensaje de prueba 2",
            "creation_time": "08-06-19",
            "memberId": 5
        }
    ],
    "size": 2,
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

`For invalid chat or not a member of the chat`

**Status Code:** `400 Bad Request`

```json
{
    "message": "Error executing the service.It seems you are not a member of the current chat, or the chat does not exists.",
    "result": [],
    "size": 0,
    "error": null
}
```

## Last ten entries

Sends a web request that retrieves the last ten messages for the given chat. Similar to the list the system validates the logged user and only retrieves the messages if the user is a member of the chat. The messages are sorted from older to newest.
The chat id is passed on the URL.

**Base URL:** `{{site_url}}/nameless_log.php/chat_entry?chatId=11&uAction=last_ten`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

| PARAMS||
|---|---|
| chatId| 11 |
| uAction | login |

**Body:** `None`

**Response:**

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "message": "Selection succeed",
    "result": [
        {
            "username": "anima",
            "entryId": 1,
            "entry": "Mensaje de prueba",
            "creation_time": "08-06-19",
            "memberId": 5
        },
        {
            "username": "anima",
            "entryId": 2,
            "entry": "Mensaje de prueba 2",
            "creation_time": "08-06-19",
            "memberId": 5
        }
    ],
    "size": 2,
    "error": null
}
```

`Error Response`

**Status Code:** `403 Forbidden`

```json
{
    "message": "You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

`For invalid chat or not a member of the chat`

**Status Code:** `400 Bad Request`

```json
{
    "message": "Error executing the service.It seems you are not a member of the current chat, or the chat does not exists.",
    "result": [],
    "size": 0,
    "error": null
}
```

## Add entry

Sends a web request that allows to adds a message entry to the given chat. The system validates the logged user and only allows to add entries if the user is a member of the chat. 
The chat id is passed on the URL. The member id and the creation time is created by the server, it is ignored from the body.

**Base URL:** `{{site_url}}/nameless_log.php/chat_entry?chatId=11`

**Verbose:** `PUT`

| HEADERS ||
|---|---|
| Content-Type |application/json |

| PARAMS||
|---|---|
| chatId| 11 |

**Body:**

```json
 {
  "insert_values": {
    "columns": [
		"memberId",
		"entry", 	
		"creation_time" 
    ],
    "values": {
		"memberId": 0,
		"entry":"Mensaje de prueba 2",
		"creation_time": ""
		}
  }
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

## Remove entry

Sends a web request that allows to deletes an entry. The system validates that only the entry writer can delete it. 
The chat id is passed on the URL. The entry id is passed in the condition parameter of the body.

**Base URL:** `{{site_url}}/nameless_log.php/chat_entry?chatId=11`

**Verbose:** `DELETE`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:**

```json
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

`When trying to delete an entry of another user`

**Status Code:** `400 Bad Request`

```json
{
    "message": "Error executing the service.The entry can not be deleted with the current user",
    "result": [],
    "size": 0,
    "error": null
}
```