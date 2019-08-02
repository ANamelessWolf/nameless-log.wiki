# Chats

Chats group users by a given thematic. Any registered user can create a chat and add any of the user in the contact list. The administrator can edit any chat.

For chat management

**Base URL:** `{{site_url}}/nameless_log.php/chat`

For chat member management

**Base URL:** `{{site_url}}/nameless_log.php/chat_member`

## Available Services

|Verbose|---|
|---|---|
|**GET**| [members](https://github.com/ANamelessWolf/nameless-log/wiki/Contact-management#List-members)
|**POST**| [list](https://github.com/ANamelessWolf/nameless-log/wiki/Contact-management#List-members)
|**PUT**|[add](https://github.com/ANamelessWolf/nameless-log/wiki/Contact-management#Add-contact)
|**DELETE**|[remove](https://github.com/ANamelessWolf/nameless-log/wiki/Contact-management#Remove-contact)

## List contacts

Sends a web request that list all registered users on the contact list. Any registered user can view this list.

**Base URL:** `{{site_url}}/nameless_log.php/contacts`

**Verbose:** `GET`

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
            "userId": 17,
            "username": "anima"
        },
        {
            "userId": 19,
            "username": "testUser"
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

## Add contact

Sends a web request that adds a registered user to the contact list. Only the administrator can add a registered
user to the list. The web request receive the id of a registered user.

**Base URL:** `{{site_url}}/nameless_log.php/contacts`

**Verbose:** `PUT`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```json
{
  "insert_values": {
    "columns": [
      "userId"
    ],
    "values": {
      "userId":19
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

**Status Code:** `400 Bad Request`

```json
{
    "message": "Error processing the request. The user id is not valid.",
    "result": [],
    "size": 0,
    "error": null
}
```

## Remove contact

Sends a web request that removes an user from the contact list. Only the administrator can remove users.
The web request receive the id of a registered user.

**Base URL:** `{{site_url}}/nameless_log.php/contacts`

**Verbose:** `DELETE`

| HEADERS ||
|---|---|
| Content-Type |application/json |

**Body:** 

```json
{
  "condition": 19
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