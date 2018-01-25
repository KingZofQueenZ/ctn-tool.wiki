Version 1.0 - 25.01.2018

# API Dokumentation

Description of the API built for the Crossthenature-Tool.

## Table of contents

...

# Group - Users 
## POST /users

Posts a new User to the Database.

+ Request (application/json)
```
{
    "firstname": "Hans",
    "lastname": "Muster",
    "phone": "01233344",
    "email": "hans.muster@outlook.com",
    "password": "1234"
}
```
+ Response 200 (plain/text)
```
User created successfully
```
+ Error 500

## POST /users/authenticate

Authenticates a user and returns a valid token

+ Request (application/json)
```
{
    "email": "hans.muster@outlook.com",
    "password": "1234"
}
```
+ Response 200 (application/json)
```
{
    "_id": "5a699bb366c857413c2ba211",
    "email": "lauch.lauch@outlook.com",
    "firstName": "Lauch",
    "lastName": "Lauch",
    "token": "eyJhbGciOiJIUzI1[...]T51A3TxpK6oArQc3NnBOI"
}
```
+ Error 500
+ Error 404 User not found, email
+ Error 401 User authentication failed, email

## PUT /users/{user-id}

Updates a User with {user-id} in the Database.

+ Preconditions
```
Is Authenticated: true,
Is Admin: true OR Is User with {user-id}: true
```
+ Request (application/json)
```
{
    "_id": "5a697e8d3bd0091db802a302", //required
    "firstname": "Hans", //optional
    "lastname": "Muster", //optional
    "phone": "01233344", //optional
    "email": "hans.muster@outlook.com", //optional
    "password": "1234" //optional
}
```
+ Response 200 (plain/text)
```
User updated successfully
```
+ Error 500
+ Error 404 User not found, _id


## GET /users

Gets all the users which are stored in the database. 
+ Preconditions
```
Is Authenticated: true,
Is Admin: true
```
+ Response 200 (application/json)
```
[
    {
        "_id": "5a697e8d3bd0091db802a302",
        "firstname": "Test1",
        "lastname": "Test1",
        "phone": "01233344",
        "email": "test.test@outlook.com",
        "admin": true
    },
    {
        "_id": "5a6980063bd0091db802a303",
        "firstname": "Hans",
        "lastname": "Muster",
        "phone": "01233344",
        "email": "hans.muster@outlook.com",
        "admin": false
    }
]
```
+ Error 500

## GET /users/{user-id}

Gets the users with {user-id} from the database. 
+ Preconditions
```
Is Authenticated: true,
Is Admin: true OR Is User with {user-id}: true
```
+ Response 200 (application/json)
```
    {
        "firstname": "Test1",
        "lastname": "Test1",
        "phone": "01233344",
        "email": "test.test@outlook.com",
        "admin": false
    }
```
+ Error 500
+ Error 404 User not found, _id

## DELETE /users/{user-id}

Gets the users with {user-id} from the database. 
+ Preconditions
```
Is Authenticated: true,
Is Admin: true
```
+ Response 200  (plain/text)
```
User deleted successfully
```
+ Error 500
+ Error 404 User not found, _id
