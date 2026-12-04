# MongoDB Shell (`mongosh`)

`mongosh` is MongoDB's interactive JavaScript shell. Use it to connect to a deployment, inspect databases and collections, and run database commands.

```javascript
show dbs
use learning
db.createCollection("notes")
db.notes.insertOne({ topic: "MongoDB", understood: true })
db.notes.find()
```

Install `mongosh` using the official MongoDB instructions for your operating system. For remote deployments, connect with a URI and keep credentials out of shell history and shared files.
