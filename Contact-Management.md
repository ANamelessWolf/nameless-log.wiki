# Contacts

Contacts acts as a public list for registered users, the administrator manage the access from a users to the contact list. Once a user is in the contact list, the user can be added to chats and appear visible to other users.

This services manage the access to the contact list.


**Base URL:** `{{site_url}}/nameless_log.php/contacts`

## Available Services

|Verbose|---|
|---|---|
|**GET**| [list](https://github.com/ANamelessWolf/nameless-log/wiki/Contact-management#List-contacts)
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