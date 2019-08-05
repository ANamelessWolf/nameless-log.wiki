# Chats

Chats group users by a given thematic. Any registered user can create a chat and add any of the user in the contact list. The administrator can edit any chat.

For chat management

**Base URL:** `{{site_url}}/nameless_log.php/chat`

For chat member management

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

## Available Services

|Verbose|---|---|---|
|---|---|---|---|
|**GET**| [members](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#List-members)|-|-|
|**POST**| [list](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#List-chats)|[update](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Update-chat)|[chats](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Get-chats)
|**PUT**|[create](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Create-chat)|[add](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Add-member)|-|
|**DELETE**|[delete](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Delete-chat)|[remove](https://github.com/ANamelessWolf/nameless-log/wiki/Chat-Management#Remove-member)|-|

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

## Create chat

Sends a web request that creates a new chat. The chat is created under the current logged user and also the logged user becomes the first member of the chat. The body receives the insertion values.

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

Sends a web request that updates a chat. Currently only the chat name is updated.
The chat can only be renamed by its owner or the administrator. The condition parameter stores the id of the chat to update.

**Base URL:** `{{site_url}}/nameless_log.php/chat`

**Verbose:** `POST`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:**

```json
{
    "values": {
    "name": "chat_edited"
    },
    "condition": 5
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

## Delete chat

Sends a web request that deletes a chat.
The chat can only be deleted by its owner or the administrator. The condition parameter stores the id of the chat to be deleted.

**Base URL:** `{{site_url}}/nameless_log.php/chat`

**Verbose:** `DELETE`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:**

```json
{
  "condition": 5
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

## Get chats

Sends a web request that list all chats in which the logged user is member.

**Base URL:** `{{site_url}}/nameless_log.php/chat_member?uAction=get_chats`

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
            "chatId": 11,
            "name": "chat_name"
        },
        {
            "chatId": 14,
            "name": "chat_name"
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

## Add member

Sends a web request that adds a member to chat. Only the owner or the administrator can add members to a chat.
The body receives the chat id and user id relation as insert values.

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

**Verbose:** `PUT`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:**

```json
 {
  "chatId":2,
  "insert_values": {
    "columns": [
      "chatId",
      "userId"
    ],
    "values": {
      "chatId": "2",
      "userId": "17"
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

## Remove member

Sends a web request that removes a member from a chat. Only the owner or the administrator can remove members from a chat.
The body receives the chat id and user id relation as insert values. The member id is store in the condition parameter

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

**Verbose:** `DELETE`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:**

```json
{
  "chatId": 11,
  "condition": 6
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
