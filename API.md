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


+ Response 200 (application/json)
```
{
    "_id": "5a697e8d3bd0091db802a302",
    "firstname": "Hans",
    "lastname": "Muster",
    "phone": "01233344",
    "email": "hans.muster@outlook.com",
    "__v": 0
}
```

+ Error 500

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
        "password": "$2a$10$v76tqA8EWQ/apDrfJJRPM.yORlra0skVTLjxM1ohl1OO7eNFwqvXu",
        "__v": 0
    },
    {
        "_id": "5a6980063bd0091db802a303",
        "firstname": "Hans",
        "lastname": "Muster",
        "phone": "01233344",
        "email": "hans.muster@outlook.com",
        "password": "$2a$10$DmOQdHxrzDYXgvJkiwY4/.xlNLykgFEWl64ivDIykXhlOIagiAlkm",
        "__v": 0
    }
]
```