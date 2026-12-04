# Collections

A collection is a group of MongoDB documents. It is broadly comparable to a table in a relational database, but documents in a collection do not have to share an identical set of fields.

Collections belong to a database. MongoDB can create a collection implicitly when a document is first inserted, or it can be created explicitly:

```javascript
db.createCollection("users")
```

Use collections to group documents that are commonly queried or managed together. Schema validation can be configured when consistent document rules are needed.
