# Q-Cord
# API BACKEND ROUTES:


## USER ROUTES:


### Get the current user
TBD


# LOG IN A USER

* Require Auth:false

## Request:

  * Method: POST

  * URL: api/login

### Request Body:

``` json
{'credential': 'fake-User@email.com' , 'password': 'secret password'}
```

## Successful Response:

  * Status code: 200

### Response Body:

```json
{"id": 1,"firstName": "John","lastName": "Smith","email": "john.smith@gmail.com","username": "JohnSmith","token": ""}
```

### Error Response:

### Status code: 404

### Body:

```json
{ ‘Message’: “Invalide credentials”, ‘statusCode’:401}
```


# SIGN UP A USER

* Require Auth: false

### Request:

### Method: POST

### URL: api/signup

### Body:

```json
{ ‘firstname’: “john”, ‘lastname’:”Doe”, ‘email’: “fake-User@email.com”, ‘password’: “secret password” }
```

### Error Response:

### Status code: 404

### Body:

```json
{ ‘Message’: “Email is not valid”, ‘statusCode’:401}
```

```json
{ ‘Message’: “Username is not valid”, ‘statusCode’:401}
```

```json
{ ‘Message’: “First Name is required”, ‘statusCode’:401}
```

```json
{ ‘Message’: “Last Name is required”, ‘statusCode’:401}
```

```json
{ ‘Message’: “Birthdate is required”, ‘statusCode’:401}
```

# SERVERS

# GET ALL SERVERS
### this is for our discovery page

* Require Auth: false

### Request:

### Method: GET

### URL: api/servers

### Response Body:

```json
{servers: [
Name: Server Name,
previewImage: Image Url,
private: True or False,
is_DM: True or False,
ownerId: ownerId,
numMembers: number of members
]}
```

### Error Response:

### Status code: 404

### Response Body:

``` json
{Message: No Servers Found, StatusCode: 404}
```

#  GET ALL SERVER BY USER

* Require Auth: true

### Request:

### Method: GET

### URL: api/servers/:userId

### Response Body:

```json
{servers: [
Name: Server Name,
previewImage: Image Url,
private: True or False,
is_DM: True or False,
ownerId: ownerId,
numMembers: number of members
]}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: No Servers Found, StatusCode: 404}
```

# CREATE A SERVER

* Require Auth: true

### Request:

```json
{
name: Server Name (Not Null),
PreviewImage: url,
Private: True or False,
is_DM: True or False,
OwnerId: CurrentUserId,
}
```

### Method: POST

### URL: api/servers/:userId

### Response Body:

```json
{
id: serverId,
name: serverName,
previewImage: imageUrl,
private: True or False,
is_DM: True or False,
ownerId: ownerId,
createdAt: DATETIME timestamp,
updatedAt: DATETIME timestamp
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: That Server name is already being used, StatusCode: 401}
```
```json
{Message: Name is required, StatusCode: 401}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
# UPDATE A SERVER

* Require Auth: true

### Request:

```json
{
name: Server Name (Not Null),
PreviewImage: url,
Private: True or False,
is_DM: True or False,
OwnerId: CurrentUserId,
}
```

### Method: PUT

### URL: api/servers/:userId

### Response Body:

```json
{
id: serverId,
name: serverName,
previewImage: imageUrl,
private: True or False,
is_DM: True or False,
ownerId: ownerId,
createdAt: DATETIME timestamp,
updatedAt: DATETIME timestamp
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: That Server name is already being used, StatusCode: 401}
```
```json
{Message: Name is required, StatusCode: 401}
```
```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
# DELETE A SERVER

* Require Auth: true

### Request: None

### Method: DELETE

### URL: api/servers/:userId

### Response Body:

```json
{Message: Server Successfully Deleted}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
# CHANNELS

# GET ALL CHANNELS

* Require Auth: true

### Request: None

### Method: GET

### URL: api/channels/:serverId

### Response Body:
```json
{channels:[
{
id: channelId,
name: channelName,
isVoice: True or False,
description: channel Description,
serverId: serverId
}]
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```

```json
{Message: Channel not found, StatusCode: 404}
```

# GET ONE CHANNEL

* Require Auth: true

### Request: None

### Method: GET

### URL: api/channels/:serverId/:channelId

### Response Body:
```json
{
id: channelId,
name: channelName,
isVoice: True or False,
description: channel Description,
serverId: serverId
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```

```json
{Message: Channel not found, StatusCode: 404}
```

# CREATE A CHANNEL

* Require Auth: true

### Request:

```json
{
name: channel name (not null),
previewImage: url (nullable),
isVoice: True or False,
description: channel description (nullable)
server_id: server Id
}
```

### Method: POST

### URL: api/channels/:serverId/:channelId

### Response Body:
```json
{
id: channelId,
name: channelName,
isVoice: True or False,
description: channel Description,
serverId: serverId,
createdAt: DATETIME stamp,
updatedAt: DATETIME stamp
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
```json
{Message: Name is required, StatusCode: 401}
```

# UPDATE A CHANNEL

* Require Auth: true

### Request:

```json
{
name: channel name (not null),
previewImage: url (nullable),
isVoice: True or False,
description: channel description (nullable)
server_id: server Id
}
```

### Method: PUT

### URL: api/channels/:serverId/:channelId

### Response Body:
```json
{
id: channelId,
name: channelName,
isVoice: True or False,
description: channel Description,
serverId: serverId,
createdAt: DATETIME stamp,
updatedAt: DATETIME stamp
}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
```
{Message: Name is required, StatusCode: 401}
```

# DELETE A CHANNEL

* Require Auth: true

### Request:
None

### Method: DELETE

### URL: api/channels/:serverId/:channelId

### Response Body:
```json
{Message: Channel Successfully Deleted, StatusCode: 302}
```

### Error Response:

### Status code: 404

### Response Body:

```json
{Message: Server could not be found, StatusCode: 404}
```
```json
{Message: Access Forbidden, StatusCode: 403}
```
```json
{Message: Channel could not be found, StatusCode: 404}
```

## MEMBERSHIPS

### Get all Members of a Server specified by its id

Returns the members of a server specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/servers/:serverId/members
  * Body: none

* Successful Response: If you ARE the organizer or a co-host of the server. Shows
  all members and their statuses.
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Members": [
        {
          "id": 2,
          "firstName": "Clark",
          "lastName": "Adams",
          "Membership": {
            "status": "co-host"
          },
        },
        {
          "id": 3,
          "firstName": "John",
          "lastName": "Smith",
          "Membership": {
            "status": "member"
          },
        },
        {
          "id": 4,
          "firstName": "Jane",
          "lastName": "Doe",
          "Membership": {
            "status": "pending"
          },
        },
      ]
    }
    ```

* Successful Response: If you ARE NOT the organizer of the server. Shows only
  members that don't have a status of "pending".
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Members": [
        {
          "id": 2,
          "firstName": "Clark",
          "lastName": "Adams",
          "Membership": {
            "status": "co-host"
          },
        },
        {
          "id": 3,
          "firstName": "John",
          "lastName": "Smith",
          "Membership": {
            "status": "member"
          },
        },
      ]
    }
    ```

* Error response: Couldn't find a server with the specified id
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

### Request a Membership for a Server based on the server's id

Request a new membership for a server specified by id.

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
      "memberId": 2,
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

### Change the status of a membership for a server specified by id

Change the status of a membership for a server specified by id.

* Require Authentication: true
* Require proper authorization:
  * To change the status from "pending" to "member":
    * Current User must already be the organizer or have a membership to the
      server with the status of "co-host"
  * To change the status from "member" to "co-host":
    * Current User must already be the organizer
* Request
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

* Successful Response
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
  * Body:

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

### Delete membership to a server specified by id

Delete a membership to a server specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the host of the server, or
  the user whose membership is being deleted
* Request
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

* Successful Response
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
