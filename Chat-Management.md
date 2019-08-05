# Chats

Chats group users by a given thematic. Any registered user can create a chat and add any of the user in the contact list. The administrator can edit any chat.

For chat management

**Base URL:** `{{site_url}}/nameless_log.php/chat`

For chat member management

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

## Available Services

|Verbose|---|---|
|---|---|---|
|**GET**| [members](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#List-members)|-|
|**POST**| [list](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#List-chats)|[update](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Update-chat)
|**PUT**|[create](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Create-chat)|[add](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Add-member)
|**DELETE**|[delete](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Delete-chat)|[remove](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Remove-member)

## List chats

Sends a web request that list all chats the user has created. The administrator can view any chats.

**Base URL:** `{{site_url}}/nameless_log.php/chat`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** `NONE`

**Response:**

`Ok Response`

**Status Code:** `200 OK`

```json
{
    "message": "Selection succeed",
    "result": [
        {
            "chatId": 2,
            "userId": 17,
            "name": "chat_name"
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
    "message": "You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## List members

Sends a web request that list all the members of the given chat. Only members of the chat can view the list of members. The administrator can view the list of members of any chat. The id of the chat is needed in the request body.

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

**Verbose:** `GET`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```json
{ 
    "chatId": 5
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
            "chatId": 2,
            "userId": 17,
            "name": "chat_name"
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
    "message": "You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Create chat

Sends a web request that creates a new chat. The cat is created under the current logged user and also the logged user becomes the first member of the chat. The body receives the insertion values.

**Base URL:** `{{site_url}}/nameless_log.php/chat`

**Verbose:** `PUT`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```json
{
  "insert_values": {
    "columns": [
      "name",
      "userId"
    ],
    "values": {
      "name": "chat_name"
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
    "message": "You don't have permission for accessing this service",
    "result": [],
    "size": 0,
    "error": null
}
```

## Update chat

## Add member
## Delete chat
## Remove member
