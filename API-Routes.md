# API BACKEND ROUTES:


## USER ROUTES:


### Get the current user
TBD


# LOGIN A USER

* Require Auth:false

### Request:

### Method: POST

### URL: api/login

### Body:

```{ ‘credential’: “fake-User@email.com” , ‘password’: “secret password”}```

### Successful Response:

### Status code:200

### Body:

```{"id": 1,"firstName": "John","lastName": "Smith","email": "john.smith@gmail.com","username": "JohnSmith","token": ""}```

### Error Response:

### Status code: 404

### Body:

```{ ‘Message’: “Invalide credentials”, ‘statusCode’:401}```


# SIGN UP A USER

* Require Auth: false

### Request:

### Method: POST

### URL: api/signup

### Body:

```{ ‘firstname’: “john”, ‘lastname’:”Doe”, ‘email’: “fake-User@email.com”, ‘password’: “secret password” }```

### Error Response:

### Status code: 404

### Body:

```{ ‘Message’: “Email is not valid”, ‘statusCode’:401}```

```{ ‘Message’: “Username is not valid”, ‘statusCode’:401}```

```{ ‘Message’: “First Name is required”, ‘statusCode’:401}```

```{ ‘Message’: “Last Name is required”, ‘statusCode’:401}```

```{ ‘Message’: “Birthdate is required”, ‘statusCode’:401}```

# SERVERS

# GET ALL SERVERS
### this is for our discovery page

* Require Auth: false

### Request:

### Method: GET

### URL: api/servers

### Response Body:

```{servers: [channelServers]}```

### Error Response:

### Status code: 404

### Response Body:

``` {Message: No Servers Found, StatusCode: 404}```

#  GET ALL SERVER BY USER

* Require Auth: true

### Request:

### Method: GET

### URL: api/servers/:userId

### Response Body:

```{servers: [channelServers]}```

### Error Response:

### Status code: 404

### Response Body:

``` {Message: No Servers Found, StatusCode: 404}```

# CREATE A SERVER

* Require Auth: true

### Request:

```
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

```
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

```
{Message: That Server name is already being used, StatusCode: 401}
```
```
{Message: Name is required, StatusCode: 401}
```
```
{Message: Access Forbidden, StatusCode: 403}
```
# UPDATE A SERVER

* Require Auth: true

### Request:

```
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

```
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

```
{Message: That Server name is already being used, StatusCode: 401}
```
```
{Message: Name is required, StatusCode: 401}
```
```
{Message: Server could not be found, StatusCode: 404}
```
```
{Message: Access Forbidden, StatusCode: 403}
```
# DELETE A SERVER

* Require Auth: true

### Request: None

### Method: DELETE

### URL: api/servers/:userId

### Response Body:

```
{Message: Server Successfully Deleted}
```

### Error Response:

### Status code: 404

### Response Body:

```
{Message: Server could not be found, StatusCode: 404}
```
```
{Message: Access Forbidden, StatusCode: 403}
```
# CHANNELS

# GET ALL CHANNELS

* Require Auth: true

### Request: None

### Method: DELETE

### URL: api/servers/:userId

### Response Body:

```
{Message: Server Successfully Deleted}
```

### Error Response:

### Status code: 404

### Response Body:
