# DynamoDB
* Advantages
  * Low latency: single digit ms response for read/write
  * Horizontal scaling via partitions (which must be modeled to ~evenly distribute data)
  * Schema-less data model for unstructured data
  * Strong or eventual consistency available
* Bad Use Cases!:
  * Storing BLOBs (small max size for item)
  * OLAP loads (require joins)
  * ad-hoc queries (no DML to support this easily)
* Items created, updated and deleted through DynamoDB API. No concept of a standard DML like with SQL
* Provisioned IO applied to the data read/writes. 1K = 1 write IO; 4K = 1 read IO
  * You can modify the provisioned IO up or down for a table but if you go over it you will get Throttling Exceptions
## Data Architecture
* Tables consist of "items" (analogous to rows) but no "concept" of columns. Items identified by a primary key and key-value attributes. 
  * Each "item" expressed as a tuple containing an arbitrary number of elements (key-value) with a max size of 400K
* Primary key is made up of a hash-key and optionally a range key. Together they make up a composite primary key
  * The secondary range key may be needed where an item unique lookup cannot be done on just the hash-key
* Ideal hash keys contains large number of distinct values, evenly distributed across the "items"
  * Prevents hot spots in the partitions where too many primary keys are stored and too much I/O 
  * User_ID probably makes a good hash-key (in theory, not in reality since you would never lookup a user by "user id" but by e-mail address more likely) but 'status_code' probably does not. Anything that is not a very unique value will make a poor hash-key
* Local and secondary indexes are supported since you don't always want to do a lookup on hash-key and range-key
  * Local secondary index means that another attribute is used as the range key along with the hash-key
    * Reads on LSI can be eventually consistent or strongly consistent
  * Global Secondary index can use any attribute for the hash or range key
    * They also require that any attributes to return in the query be projected into the index. Hash-key and Range-Key are automatically promoted in a GSI but other attributes you must promote yourself.
  * Reads on GSI are always eventually consistent
* The number of local and global secondary indexes is limited per table so it's important to understand application query needs. Remember, data is de-normalized in NoSQL so you can create another table organized in the manner you need to query the data. 
