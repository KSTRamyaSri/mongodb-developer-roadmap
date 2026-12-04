# MongoDB Architecture

MongoDB stores data in collections of BSON documents. A `mongod` server process manages data and handles database operations. Applications connect through a MongoDB driver; developers can also use `mongosh` for interactive work.

Common deployment shapes include:

- **Standalone:** one MongoDB server, often useful for local development.
- **Replica set:** multiple servers maintain copies of the same data to provide redundancy and automatic failover.
- **Sharded cluster:** data is distributed across multiple shards to support horizontal scaling.

MongoDB Atlas is the managed cloud service for deploying and operating MongoDB clusters.
