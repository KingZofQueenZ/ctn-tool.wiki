Version 1.0 - 25.01.2018

# API Dokumentation

Description of the API built for the Crossthenature-Tool.

## Table of contents

...

# Group - Users 
## GET /users

Gets all the users which are stored in the database. 
+ Preconditions
```
Is Authenticated: true,
Is Admin: true
```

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