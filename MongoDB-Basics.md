To start MongoDB: 

net start MongoDB (server)
C:\Programm Files\MongoDB\Server\3.4\bin\mongo.exe (Client)

## Overview
### Database
Database is a physical container for collections. Each database gets its own set of files on the file system. A single MongoDB server typically has multiple databases.

### Collection
Collection is a group of MongoDB documents. It is the equivalent of an RDBMS table. A collection exists within a single database. Collections do not enforce a schema. Documents within a collection can have different fields. Typically, all documents in a collection are of similar or related purpose.

### Document
A document is a set of key-value pairs. Documents have dynamic schema. Dynamic schema means that documents in the same collection do not need to have the same set of fields or structure, and common fields in a collection's documents may hold different types of data.

## Database
* `use databasename` 	- Create DB
* `show dbs` 		- Show DB list 
* `db.dropDatabase()`- Deletes current DB

## Collections
* `db.createCollection(“name”)`	- Creates collection
* `show collections`	- Show collection list
* `db.collection_name.drop()`	- Removes collection

## Documents
### Insert - [Documentation](https://docs.mongodb.com/manual/tutorial/insert-documents/)
`db.collection_name.insert(document)` - Inserts document to collection

e.g.

```
> db.mycol.insert({    
   _id: ObjectId(7df78ad8902c),
   title: 'MongoDB Overview', 
   description: 'MongoDB is no sql database',
   by: 'tutorials point',
   url: 'http://www.tutorialspoint.com',
   tags: ['mongodb', 'database', 'NoSQL'],
   likes: 100
})
```

It's possible to insert an array of documents
`... insert( [{ ... }, { ... }] )`

### Select - [Documentation](https://docs.mongodb.com/manual/tutorial/query-documents/)
`db.collection_name.find()` - Displays all documents / `.pretty()` formats them / `.findOne()`
`db.collection_name.find({$and: [{key1: value1}, {key2:value2}]}).pretty()`
`db.collection_name.find({$or: [{key1: value1}, {key2:value2}]}).pretty()`

AND and OR Together: 
`db.mycol.find({"likes": {$gt:10}, $or: [{"by": "tutorials point"}, {"title": "MongoDB Overview"}]}).pretty()`

![Not Found](https://i.imgur.com/sF6gSFy.png)

### Update - [Documentation](https://docs.mongodb.com/manual/tutorial/update-documents/)
`db.collection_name.update(CRITERIA, UPDATED_DATA)`- Update document

e.g.

`db.mycol.update({'title':'MongoDB Overview'},{$set:{'title':'New MongoDB Tutorial'}}`

`db.collection_name.save({_id:ObjectId(), NEW_DOC})` 	- Replaces existing document 

### Delete - [Documentation](https://docs.mongodb.com/manual/tutorial/remove-documents/)
`db.collection_name.remove(DELETION_CRITERIA)`

`db.collection_name.remove()` – Removes all documents from collection

## Data Types
* **String** − This is the most commonly used datatype to store the data. String in MongoDB must be UTF-8 valid.
* **Integer** − This type is used to store a numerical value. Integer can be 32 bit or 64 bit depending upon your server.
* **Boolean** − This type is used to store a boolean (true/ false) value.
* **Double** − This type is used to store floating point values.
* **Min/ Max keys** − This type is used to compare a value against the lowest and highest BSON elements.
* **Arrays** − This type is used to store arrays or list or multiple values into one key.
* **Timestamp** − ctimestamp. This can be handy for recording when a document has been modified or added.
* **Object** − This datatype is used for embedded documents.
* **Null** − This type is used to store a Null value.
* **Symbol** − This datatype is used identically to a string; however, it's generally reserved for languages that use a specific symbol type.
* **Date** − This datatype is used to store the current date or time in UNIX time format. You can specify your own date time by creating object of Date and passing day, month, year into it.
* **Object ID** − This datatype is used to store the document’s ID.
* **Binary data** − This datatype is used to store binary data.
* **Code** − This datatype is used to store JavaScript code into the document.
* **Regular expression**− This datatype is used to store regular expression.







