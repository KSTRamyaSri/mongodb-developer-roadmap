# ObjectId

`ObjectId` is a BSON type commonly used as the `_id` value for MongoDB documents. When an inserted document has no `_id`, MongoDB drivers typically generate an `ObjectId` automatically.

In `mongosh`:

```javascript
const id = new ObjectId()
db.users.insertOne({ _id: id, name: "Ada" })
db.users.findOne({ _id: id })
```

An `ObjectId` is a unique identifier, not a secret or an authorization mechanism. Applications should not rely on its value to enforce access control.
