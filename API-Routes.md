# API BACKEND ROUTES:


## USER ROUTES:


### Get the current user
TBD


# LOGIN A USER

* Require Auth:false

### Request:

### Method: POST

### URL: /login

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

### URL: /signup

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