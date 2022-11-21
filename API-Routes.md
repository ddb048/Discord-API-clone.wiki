# Q-Cord
# API BACKEND ROUTES


# USER ROUTES:

## Get the current user
Returns the information about the current user that is logged in.

* Require Authentication: true
### Request
  * Method: GET
  * URL: /login
  * Body: none

### Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": "userId",
      "first name": "John",
      "last name": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "profile picture": "profile_pic_url"
    }
    ```

## LOG IN A USER

  * Require Authentication: false

### Request

  * Method: POST

  * URL: api/login

  * Request body:

``` json
{"email":"demo@aa.io",
"password":"password"}
```

### Successful Response:

  * Status code: 200
  * Response body:

```json
{
    "email": "demo@aa.io",
    "first_name": "Demo",
    "id": "userId",
    "last_name": "Smith",
    "profile_pic": "url.png",
    "username": "Demo"
}
```

### Error Response:

  * Status code: 401

  * Response body:

```json
{ 
  "Message": "Invalid credentials",
  "statusCode": 401
}
```


## SIGN UP A USER

  * Require Authentication: false

### Request:

  * Method: POST

  * URL: api/signup

  * Request body:

```json
{ 
  "first name": "john",
  "last name": "Doe",
  "email": "fake-User@email.com",
  "password": "secret password",
  "username": "tester01",
  "profile picture": "someurl.png"
}
```

### Error Response:

  * Status code: 404

  * Response body:

```json
{
  "Message": "Email is not valid",
  "statusCode": 401
}
```

```json
{ 
  "Message": "Username is already in use",
  "statusCode": 401
}
```



# SERVERS ROUTES

## GET ALL SERVERS
*this is for our discovery page*

  * Require Authentication: false

### Request:

  * Method: GET

  * URL: api/servers
  * Request body: None

### Response Body:

```json
{
  "servers": [{
    "id": "Server Id"
    "name": "Server Name",
    "Server_description": "description of the server",
     "preview_image": "Image Url",
     "private": "Boolean",
     "is_DM": "Boolean",
     "owner_id": "ownerId",
     "num_member": "number of members",
    "created_at": "TIMESTAMP",
    "updated_at": "TIMESTAMP",
    "messages": [messages],
    "mess_count": "number of messages",
    "num_member": "number of members",
    "members": [members],
    "channels": [channels]
  }]
}
```

### Error Response:

  * Status code: 404

  * Response body:

``` json
{
  "Message": "No Servers Found",
  "StatusCode": 404
}
```

## GET ALL SERVER BY CURRENT USER

 * Require Authentication: true

### Request:

 * Method: GET

 * URL: api/servers/@me
 * Request body: none

### Successful Response:

```json
{
  "servers": [{
    "id": "Server Id"
    "name": "Server Name",
    "Server_description": "description of the server",
     "preview_image": "Image Url",
     "private": "Boolean",
     "is_DM": "Boolean",
     "owner_id": "ownerId",
     "num_member": "number of members",
    "created_at": "TIMESTAMP",
    "updated_at": "TIMESTAMP",
    "messages": [messages],
    "mess_count": "number of messages",
    "num_member": "number of members",
    "members": [members],
    "channels": [channels]
  }]
}
```

### Error Response:

  * Status code: 404

 * Response body:

```json
{
  "Message": "No Servers Found",
  "statusCode": 404
}
```

## CREATE A SERVER

 * Require Authentication: true

### Request:
  * Method: POST
  * URL: api/servers/@me
  * Request body:
```json
{
 "name": "Server Name (Not Null)",
 "PreviewImage": "url",
 "Private": "Boolean",
 "is_DM": "Boolean",
 "OwnerId": "CurrentUserId"
}
```

### Successful Response:

```json
{
    "Server_description": null,
    "channels": [
        {
            "description": "General Chat",
            "id": channelId,
            "is_voice": false,
            "messages": [],
            "name": "General",
            "server_id": serverId
        },
        {
            "description": "Welcome all new members",
            "id": channelId,
            "is_voice": false,
            "messages": [],
            "name": "Welcome",
            "server_id": serverId
        }
    ],
    "created_at": "Mon, 21 Nov 2022 02:34:21 GMT",
    "id": serverId,
    "is_DM": true,
    "members": [
        {
            "joined": "Mon, 21 Nov 2022 02:34:21 GMT",
            "role": "Owner",
            "server_id": serverId,
            "user_id": "userId",
            "user_info": {
                "email": "demo@aa.io",
                "first_name": "Demo",
                "id": "memberId",
                "last_name": "Smith",
                "profile_pic": "url.png",
                "username": "Demo"
            }
        }
    ],
    "mess_count": number of messages,
    "messages": [],
    "name": "Server Name (Not Null)",
    "num_member": number of members,
    "owner_id": ownerId,
    "preview_image": "url.png",
    "private": "Boolean",
    "updated_at": "Mon, 21 Nov 2022 02:34:21 GMT"
}
```

### Error Response:

  * Status code: 404

  * Response body:

```json
{
 "Message": "That Server name is already being used",
 "StatusCode": 401
}
```
```json
{
 "Message": "Name is required",
 "StatusCode": 401
}
```
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```
## UPDATE A SERVER

  * Require Auth: true

  * URL: api/servers/@me/:serverId

  * Method: PUT

  * Request body:
```json
{
 "name": "Server Name (Not Null)",
 "PreviewImage": "url",
 "Private": "Boolean",
 "is_DM": "Boolean",
 "OwnerId": "CurrentUserId",
}
```

### Successful Response:

```json
{
    "Server_description": null,
    "channels": [
        {
            "description": "General Chat",
            "id": channelId,
            "is_voice": "boolean",
            "messages": [],
            "name": "General",
            "server_id": serverId
        },
        {
            "description": "Welcome all new members",
            "id": channelId,
            "is_voice": "boolean",
            "messages": [],
            "name": "Welcome",
            "server_id": serverId
        }
    ],
    "created_at": "Mon, 21 Nov 2022 02:34:21 GMT",
    "id": serverId,
    "is_DM": "Boolean",
    "members": [
        {
            "joined": "Mon, 21 Nov 2022 02:34:21 GMT",
            "role": "Owner",
            "server_id": serverId,
            "user_id": userId,
            "user_info": {
                "email": "demo@aa.io",
                "first_name": "Demo",
                "id": userId,
                "last_name": "Smith",
                "profile_pic": "url.png",
                "username": "Demo"
            }
        }
    ],
    "mess_count": number of messages,
    "messages": [],
    "name": "Server Name (Not Null)",
    "num_member": number of members,
    "owner_id": ownerId,
    "preview_image": url.png,
    "private": "Boolean",
    "updated_at": "Mon, 21 Nov 2022 02:34:21 GMT"
}
```

### Error Response:

  * Status code: 404

  * Response Body:

```json
{
 "Message": "That Server name is already being used",
 "StatusCode": 401
}
```
```json
{
 "Message": "Name is required", 
 "StatusCode": 401
}
```
```json
{
 "Message": "Server could not be found",
 "StatusCode": 404
}
```
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```
## DELETE A SERVER

  * Require Auth: true
  * Method: DELETE
  * URL: api/servers/@me/:serverId
  * Request body: None

### Successful Response:

```json
{
 "Message": "Server Successfully Deleted",
 "StatusCode": 200
}
```

### Error Response:
  * Status code: 404

  * Response Body:

```json
{
 "Message": "Server could not be found",
 "StatusCode": 404
}
```
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```
# CHANNELS

## GET ALL CHANNELS

  * Require Auth: true

  * Method: GET

  * URL: api/channels/:serverId

  * Request body: None

### Successful Response:
```json
{
 "channels": [
  {
    "description": General,
    "id": channelId,
    "is_voice": "boolean",
    "messages": [],
    "name": "Server Name (Not Null)",
    "server_id": serverId
}
 ]
}
```

### Error Response:

  * Status code: 404

  * Response body:

```json
{
 "Message": "Server could not be found",
 "StatusCode": 404
}
```
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```

```json
{
 "Message": "Channel not found",
 "StatusCode": 404
}
```

## GET ONE CHANNEL

  * Require Auth: true

  * Method: GET

  * URL: api/channels/:channelId

  * Request body: None

### Successful Response:
```json
{
 "id": "channelId",
 "name": "channelName",
 "isVoice": "Boolean",
 "description": "Channel description",
 "serverId": "serverId"
}
```

### Error Response:

  * Status code: 404

  * Response body:


```json
{
 "Message": "Access Forbidden", 
 "StatusCode": 403
}
```

```json
{
 "Message": "Channel not found",
 "StatusCode": 404
}
```

## CREATE A CHANNEL

  * Require Auth: true

  * Method: POST

  * URL: api/channels/:serverId/

  * Request body:

```json
{
 "name": "channel name (not null)",
 "previewImage": "url (nullable)",
 "isVoice": "Boolean",
 "description": "Channel description (nullable)"
 "server_id": "serverId"
}
```


### Successful Response:
```json
{
    "description": "Channel description (nullable)",
    "id": channelId,
    "is_voice": "Boolean",
    "messages": [],
    "name": "channel name (not null)",
    "server_id": serverId
}
```

### Error Response:

  * Status code: 404

  * Response body:

```json
{
 "Message": "Server could not be found",
 "StatusCode": 404
}
```
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```
```json
{
 "Message": "Name is required",
 "StatusCode": 401
}
```

## UPDATE A CHANNEL

  * Require Auth: true

  * Method: PUT

  * URL: api/channels/:serverId/:channelId

  * Request body:

```json
{
 "name": "channel name (not null)",
 "previewImage": "url (nullable)",
 "isVoice": "Boolean",
 "description": "Channel description (nullable)"
 "serverId": "serverId"
}
```

### Successful Response:
```json
{
    "description": "Channel description (nullable)",
    "id": channelId,
    "is_voice": "boolean",
    "messages": [],
    "name": "channel name (not null)",
    "server_id": serverId
}
```

### Error Response:

  * Status code: 404

### Successful Response:

 
```json
{
 "Message": "Access Forbidden",
 "StatusCode": 403
}
```
```
{
 "Message": "Name is required",
 "StatusCode": 401
}
```

## DELETE A CHANNEL

  * Require Authentication: true

  * Method: DELETE

  * URL: api/channels/:serverId/:channelId

  * Request body: None

### Successful Response:
```json
{
 "Message": "Channel Successfully Deleted",
 "StatusCode": 302
}
```

### Error Response:

  * Status code: 404

  * Response body:

```json
{
 "Message": "Server could not be found",
 "StatusCode": 404
}
```
```json
{
 "Message": "Access Forbidden", 
 "StatusCode": 403
}
```
```json
{
 "Message": "Channel could not be found",
 "StatusCode": 404
}
```

# MEMBERSHIPS

## Get all Members of a Server specified by server id

*Returns the members of a server specified by its id.*

  * Require Authentication: false
### Request
  * Method: GET

  * URL: /api/servers/:serverId/members

  * Request body: none

### Successful Response: 
*If you ARE the owner of the server. Shows all members in your server, as well as members with a status of 'pending'.*
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response body:

    ```json
    [
    {
        "email": "demo@aa.io",
        "first_name": "Demo",
        "id": memberId,
        "last_name": "Smith",
        "profile_pic": "url.png",
        "username": "Demo"
    },
    {
        "email": "lyda@aa.io",
        "first_name": "Lyda",
        "id": "memberId",
        "last_name": "Rodriguez",
        "profile_pic": "url.png",
        "username": "Lyda"
    },
    {
        "email": "bobbie@aa.io",
        "first_name": "Bobbie",
        "id": memberId,
        "last_name": "Koss",
        "profile_pic": "url.png",
        "username": "Bobbie"
    }
]
    ```

### Successful Response: 

*If you ARE NOT the owner of the server. Shows admin, current members of the servers, and their roles.* (a feature to be implemented in the future)
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response body:

    ```json
    {
      "Members": [
        {
          "id": "memberId",
          "firstName": "first name",
          "lastName": "last name",
          "Membership": {
            "role": "owner, member, or pending"
          },
        },
        {
          "id": "userId",
          "firstName": "first name",
          "lastName": "last name",
          "Membership": {
            "role": "owner, member, or pending"
          },
        },
      ]
    }
    ```

### Error response: Couldn't find a server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

## Request a Membership for a Server based on the server's id (a feature to implement in the future)

*Request a new membership for a server specified by id.*

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/servers/:serverId/membership
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "memberId": "memberId",
      "status": "pending"
    }
    ```

* Error response: Couldn't find a Server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Current User already has a pending membership
  for the server
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Membership has already been requested",
      "statusCode": 400
    }
    ```

* Error response: Current User is already an accepted member of the server
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User is already a member of the server",
      "statusCode": 400
    }
    ```

## Change the status of a membership for a server specified by id (feature to be implemented in the future)

*Change the status of a membership for a server specified by id.*

* Require Authentication: true
* Require proper authorization:
  * To change the status from "pending" to "member":
    * Current User must already be the organizer or have a membership to the
      server with the status of "co-host"
  * To change the status from "member" to "co-host":
    * Current User must already be the organizer

### Request
  * Method: PUT
  * URL: /api/servers/:serverId/membership
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "memberId": 2,
      "status": "member"
    }
    ```

### Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "serverId": 1,
      "memberId": 2,
      "status": "member"
    }
    ```

* Error response: If changing the membership status to "pending".
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response body:

    ```json
    {
      "message": "Validations Error",
      "statusCode": 400,
      "errors": {
        "status" : "Cannot change a membership status to pending"
      }
    }
    ```

* Error response: Couldn't find a User with the specified memberId
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "memberId": "User couldn't be found"
      }
    }
    ```

* Error response: Couldn't find a Server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: If membership does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Membership between the user and the server does not exits",
      "statusCode": 404
    }
    ```

## Delete membership to a server specified by id (feature to be implemented in the future)

*Delete a membership to a server specified by id.*

* Require Authentication: true
* Require proper authorization: Current User must be the host of the server, or
  the user whose membership is being deleted
### Request
  * Method: DELETE
  * URL: /api/servers/:serverId/membership
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "memberId": 1
    }
    ```

### Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted membership from server"
    }
    ```

* Error response: Couldn't find a User with the specified memberId
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "memberId": "User couldn't be found"
      }
    }
    ```

* Error response: Couldn't find a Server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Membership does not exist for this User
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Membership does not exist for this User",
      "statusCode": 404
    }
    ```
