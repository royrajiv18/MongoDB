BASIC CONCEPTS OF MONGODB & DB

- Relational DB stores data in tables with rows and columns, and they use relationships, joins and schemas
- NoSQL DB store data in more flexible structures such as documents(MongoDB), key-value pairs(Redis), graphs(Neo4j) or wide column models(Cassandra)
- MongoDB is a document-oriented NoSQL DB. It stores documents in collections
- MongoDB has flexible schema, not no-schema
- DB - A collection of data stored and managed together
- Schema - A blueprint that defines how data is organized inside a database
- MongoDB stores data in BSON (Binary JSON).
- BSON -it is a binary data format used by MongoDB to store and exchange documents
- Embedding vs Referencing -
   -- Embedding - Store related data inside the same document
   -- Referencing - Store related data in separate collections and connect them using IDs
- Why MongoDB uses this model
  -- flexible schemas
  -- nested data structures
  -- rapid iteration
  -- horizontal scaling
  -- JSON-friendly storage for APIs and web/mobile apps
  --adaptable for structure changes

