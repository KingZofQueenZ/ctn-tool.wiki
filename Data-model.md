# Data model
## Version 1 - 12.01.2018 - Timothy
## Users
```
{
   _id : ObjectId("534009e4d852427820000002"),
   firstname : "Hans",
   name : "Muster",
   phone : "0791234455",
   mail : "hans.muster@muster.com"
}
```
Evt. Passwort (Hash & Salt) falls eigene Implementation

## Events
```
{
   _id : ObjectId("534009e4d852427820000002"),
   name : "WOD 08.12.2017/18:30",
   description : "Wir trainieren alles!",
   max_participants : 10,
   date : new Date("2016-05-18T16:00:00Z"),
   sign_in : new Date("2016-05-18T15:55:00Z"),
   sign_out : new Date("2016-05-18T14:00:00Z"),
   participant_ids : [
      "534009e4d852427820000002",
      "534009e4d852427820000003"
   ],
   probetrainings: [
       {
          firstname: "Hans",
          name: "Muster",
          phone : "0791234567",
       }
    ]
}
```

## News
```
{
   _id : ObjectId("534009e4d852427820000002"),
   title : "WOD 08.12.2017/18:30",
   content : "Wir trainieren alles!",
   date : new Date("2016-05-18T16:00:00Z"),
}
```

## Test data 
```
db.users.insertMany([
{
  firstname: 'Max',
  lastname: 'Muster',
  phone: '0842221122',
  mail: 'max@muster.ch'
},
{
  firstname: 'Tim',
  lastname: 'Muster',
  phone: '8281122',
  mail: 'tim@muster.ch'
},
{
  firstname: 'Andreas',
  lastname: 'Muster',
  phone: '452322432',
  mail: 'andreas@muster.ch'
}
])

```