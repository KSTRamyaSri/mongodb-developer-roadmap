# Databases

A database is a container for collections in a MongoDB deployment. A deployment can host multiple databases, and each database can contain multiple collections.

In `mongosh`, select a database with:

```javascript
use learning
```

The database is created on the server when data is first written to it. To see databases that contain data and for which the current user has access, run:

```javascript
show dbs
```
