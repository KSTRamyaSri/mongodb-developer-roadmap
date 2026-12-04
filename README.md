# MongoDB Developer Roadmap

A structured roadmap for learning MongoDB from fundamentals to advanced database development and MongoDB certification preparation.

---

## 01. MongoDB Fundamentals

- [ ] [What is MongoDB?](01-fundamentals/what-is-mongodb.md)
- [ ] [What is NoSQL?](01-fundamentals/what-is-nosql.md)
- [ ] [SQL vs NoSQL](01-fundamentals/sql-vs-nosql.md)
- [ ] [MongoDB use cases](01-fundamentals/mongodb-use-cases.md)
- [ ] [MongoDB architecture](01-fundamentals/mongodb-architecture.md)
- [ ] [Documents](01-fundamentals/documents.md)
- [ ] [Collections](01-fundamentals/collections.md)
- [ ] [Databases](01-fundamentals/databases.md)
- [ ] [BSON](01-fundamentals/bson.md)
- [ ] [JSON vs BSON](01-fundamentals/json-vs-bson.md)
- [ ] [ObjectId](01-fundamentals/objectid.md)
- [ ] [MongoDB Atlas](01-fundamentals/mongodb-atlas.md)
- [ ] [MongoDB Compass](01-fundamentals/mongodb-compass.md)
- [ ] [MongoDB Shell (`mongosh`)](01-fundamentals/mongodb-shell.md)

---

## 02. MongoDB Setup & Tools

- [ ] Install MongoDB
- [ ] MongoDB Community Edition
- [ ] MongoDB Atlas account
- [ ] Create Atlas cluster
- [ ] Connect to Atlas
- [ ] MongoDB Compass
- [ ] MongoDB Shell
- [ ] Connection strings
- [ ] Database users
- [ ] IP access configuration
- [ ] Basic MongoDB commands

---

## 03. Databases & Collections

- [ ] Create database
- [ ] Switch database
- [ ] Create collection
- [ ] Drop collection
- [ ] Drop database
- [ ] List databases
- [ ] List collections
- [ ] Collection options
- [ ] Capped collections

---

## 04. CRUD Operations

### Create

- [ ] `insertOne()`
- [ ] `insertMany()`
- [ ] Insert documents
- [ ] ObjectId

### Read

- [ ] `find()`
- [ ] `findOne()`
- [ ] Query documents
- [ ] Projection
- [ ] Sorting
- [ ] Limiting results
- [ ] Skipping results
- [ ] Count documents

### Update

- [ ] `updateOne()`
- [ ] `updateMany()`
- [ ] `replaceOne()`
- [ ] `$set`
- [ ] `$unset`
- [ ] `$inc`
- [ ] `$mul`
- [ ] `$rename`
- [ ] `$min`
- [ ] `$max`
- [ ] Upsert

### Delete

- [ ] `deleteOne()`
- [ ] `deleteMany()`

---

## 05. MongoDB Query Operators

### Comparison Operators

- [ ] `$eq`
- [ ] `$ne`
- [ ] `$gt`
- [ ] `$gte`
- [ ] `$lt`
- [ ] `$lte`
- [ ] `$in`
- [ ] `$nin`

### Logical Operators

- [ ] `$and`
- [ ] `$or`
- [ ] `$not`
- [ ] `$nor`

### Element Operators

- [ ] `$exists`
- [ ] `$type`

### Array Operators

- [ ] `$all`
- [ ] `$elemMatch`
- [ ] `$size`

### Evaluation Operators

- [ ] `$regex`
- [ ] `$expr`
- [ ] `$text`

---

## 06. Arrays & Embedded Documents

- [ ] Arrays
- [ ] Query arrays
- [ ] Update arrays
- [ ] Embedded documents
- [ ] Nested documents
- [ ] Query nested fields
- [ ] Dot notation
- [ ] `$push`
- [ ] `$pop`
- [ ] `$pull`
- [ ] `$addToSet`
- [ ] `$each`
- [ ] `$slice`

---

## 07. MongoDB Data Modeling

- [ ] What is data modeling?
- [ ] Schema design
- [ ] Flexible schema
- [ ] Embedding
- [ ] Referencing
- [ ] Embedding vs referencing
- [ ] One-to-one relationships
- [ ] One-to-many relationships
- [ ] Many-to-many relationships
- [ ] Normalization
- [ ] Denormalization
- [ ] Access patterns
- [ ] Schema validation

---

## 08. Indexes

- [ ] What is an index?
- [ ] Why indexes are important
- [ ] Single-field indexes
- [ ] Compound indexes
- [ ] Multikey indexes
- [ ] Unique indexes
- [ ] Text indexes
- [ ] Partial indexes
- [ ] Sparse indexes
- [ ] TTL indexes
- [ ] Index creation
- [ ] Index deletion
- [ ] Index selection
- [ ] Index performance

---

## 09. Query Performance

- [ ] `explain()`
- [ ] Query planner
- [ ] COLLSCAN
- [ ] IXSCAN
- [ ] Covered queries
- [ ] Index usage
- [ ] Query optimization
- [ ] Slow queries
- [ ] Performance analysis
- [ ] Index optimization

---

## 10. Aggregation Framework

- [ ] What is aggregation?
- [ ] Aggregation pipeline
- [ ] `$match`
- [ ] `$project`
- [ ] `$group`
- [ ] `$sort`
- [ ] `$limit`
- [ ] `$skip`
- [ ] `$count`
- [ ] `$unwind`
- [ ] `$lookup`
- [ ] `$set`
- [ ] `$unset`
- [ ] `$replaceWith`
- [ ] `$facet`
- [ ] `$bucket`
- [ ] `$merge`
- [ ] `$out`

### Aggregation Practice

- [ ] Group data
- [ ] Calculate totals
- [ ] Calculate averages
- [ ] Find maximum/minimum
- [ ] Filter aggregated data
- [ ] Join collections
- [ ] Analyze nested arrays
- [ ] Build analytics pipelines

---

## 11. Transactions

- [ ] Atomic operations
- [ ] Transactions
- [ ] Sessions
- [ ] Single-document atomicity
- [ ] Multi-document transactions
- [ ] Commit transaction
- [ ] Abort transaction
- [ ] Transaction errors
- [ ] Read concern
- [ ] Write concern

---

## 12. MongoDB Security

- [ ] Authentication
- [ ] Authorization
- [ ] Users
- [ ] Roles
- [ ] Built-in roles
- [ ] Custom roles
- [ ] Role-based access control
- [ ] Connection security
- [ ] TLS/SSL
- [ ] Encryption
- [ ] Security best practices

---

## 13. MongoDB Architecture

- [ ] MongoDB deployment types
- [ ] Standalone deployment
- [ ] Replica sets
- [ ] Primary
- [ ] Secondary
- [ ] Replication
- [ ] Elections
- [ ] Failover
- [ ] Read preference
- [ ] Write concern
- [ ] High availability

---

## 14. Sharding

- [ ] What is sharding?
- [ ] Horizontal scaling
- [ ] Sharded clusters
- [ ] Shards
- [ ] Config servers
- [ ] `mongos`
- [ ] Shard keys
- [ ] Choosing shard keys
- [ ] Chunk distribution
- [ ] Balancing
- [ ] Scaling MongoDB

---

## 15. MongoDB Atlas

- [ ] Create Atlas account
- [ ] Create cluster
- [ ] Database users
- [ ] Network access
- [ ] Connection strings
- [ ] Atlas monitoring
- [ ] Atlas Search
- [ ] Atlas backups
- [ ] Cluster configuration
- [ ] Scaling
- [ ] Security settings

---

## 16. Backup & Recovery

- [ ] Backup concepts
- [ ] Restore concepts
- [ ] Atlas backups
- [ ] Export data
- [ ] Import data
- [ ] `mongodump`
- [ ] `mongorestore`
- [ ] Backup strategies
- [ ] Disaster recovery

---

## 17. MongoDB Tools

- [ ] `mongosh`
- [ ] MongoDB Compass
- [ ] MongoDB Atlas
- [ ] `mongodump`
- [ ] `mongorestore`
- [ ] `mongoexport`
- [ ] `mongoimport`
- [ ] MongoDB database tools

---

## 18. Advanced MongoDB

- [ ] Change Streams
- [ ] Time Series Collections
- [ ] GridFS
- [ ] Capped Collections
- [ ] Schema Validation
- [ ] Views
- [ ] Transactions
- [ ] Advanced aggregation
- [ ] Advanced indexing
- [ ] Performance tuning

---

# MongoDB Certification Preparation

## 19. Certification Topics

- [ ] MongoDB fundamentals
- [ ] BSON
- [ ] CRUD
- [ ] Query operators
- [ ] Arrays
- [ ] Embedded documents
- [ ] Data modeling
- [ ] Indexes
- [ ] Aggregation
- [ ] Transactions
- [ ] Security
- [ ] Replication
- [ ] Sharding
- [ ] MongoDB Atlas
- [ ] Performance
- [ ] Backup & recovery

---

## 20. Certification Practice

- [ ] Topic-wise questions
- [ ] MongoDB query practice
- [ ] CRUD exercises
- [ ] Aggregation exercises
- [ ] Data modeling exercises
- [ ] Indexing exercises
- [ ] Scenario-based questions
- [ ] Practice tests
- [ ] Mock exams
- [ ] Final revision

---

# Projects

## Beginner

- [ ] Student Database
- [ ] Employee Database
- [ ] Library Database
- [ ] Contact Management Database

## Intermediate

- [ ] E-commerce Database
- [ ] Blogging Database
- [ ] Expense Tracker Database
- [ ] Student Attendance Database

## Advanced

- [ ] Analytics Database
- [ ] Social Media Database
- [ ] Inventory Management Database
- [ ] Job Portal Database

---

# Final MongoDB Project

Build a complete database system containing:

- [ ] Well-designed collections
- [ ] CRUD operations
- [ ] Embedded documents
- [ ] References
- [ ] Indexes
- [ ] Aggregation pipelines
- [ ] Transactions
- [ ] Authentication
- [ ] Authorization
- [ ] Performance optimization
- [ ] MongoDB Atlas deployment
- [ ] Backup strategy
- [ ] Documentation

---

# Learning Progress

| Section | Status |
|---|---|
| Fundamentals | ⬜ |
| Setup & Tools | ⬜ |
| CRUD | ⬜ |
| Query Operators | ⬜ |
| Arrays & Documents | ⬜ |
| Data Modeling | ⬜ |
| Indexes | ⬜ |
| Query Performance | ⬜ |
| Aggregation | ⬜ |
| Transactions | ⬜ |
| Security | ⬜ |
| Replication | ⬜ |
| Sharding | ⬜ |
| MongoDB Atlas | ⬜ |
| Advanced MongoDB | ⬜ |
| Certification Preparation | ⬜ |
| Certification | ⬜ |

# Goal

By completing this roadmap, I should be able to:

- [ ] Design MongoDB databases
- [ ] Write efficient MongoDB queries
- [ ] Perform CRUD operations
- [ ] Design schemas based on access patterns
- [ ] Create and optimize indexes
- [ ] Build aggregation pipelines
- [ ] Understand transactions
- [ ] Understand replication and sharding
- [ ] Secure MongoDB deployments
- [ ] Work confidently with MongoDB Atlas
- [ ] Analyze query performance
- [ ] Prepare for MongoDB certification
- [ ] Build production-ready MongoDB databases
