# Data Storage

# Optimizing S3
* Optimizing for PUTs
  * Optimizing strong networking with fast speeds (fibre): Make network the bottleneck
  * For weaker networks with inconsistent network performance: prevent large files having to restart their uploads
* To achieve these goals, parallelize the PUTs
  * divide up the files into small parts and then uploads those parts simultaneously 
  * if 1 part fails it can be restarted and fewer large restarts on unreliably network
  * move bottleneck to network itself which can increase the aggregate throughput
  * 25-50MB on high bandwidth and 10MB on less reliable networks (?)
  * Too many file parts = overhead, too few = low resilience

* Use CloudFront
  * Multiple Endpoints globally
  * low latency
  * High transfer speeds available
  * caches objects from S3
  * Two varieties: RTMP, Web Distribution (??)

* Parallelizing GETs
  * Need to use range-based GETs to get multithreaded performance
  * Range HTTP header in a GET request, you can retrieve a specific range of bytes in an object stored in Amazon S3
  * Send multiple GETs at once
  * Compensates for unreliable networks and maximizes network bandwidth

* S3 is lexicographical -- stored in dictionary order
  * Introduce random element into the name so it is spread around the S3 disk infra

## Exam Tips
* Use parallelization for GETs and PUTs
* Data stored in lexicographical order so introduce randomness to maximize performance

# S3 Best Practices
* How to secure S3...
* Versioning 
  * Allows you to protect your files from being accidentally overwritten or deleted
  * No penalty on performance with versioning
  * Every time you upload a new file, new version
  * Easy to retrieve deleted versions
  * Easy to roll back to previous versions
  * Once you turn versioning on, you cannot turn it off, only suspend it (versioning on/off/suspended
  * Further steps to secure...

* Bucket policies to restrict deletes
* Use MFA delete so you need MFA to delete objects permanently or change state of versioning within bucket
* Use another account entirely -- versioning only protects against individual files, not against an entire bucket!
  * Back your bucket up to another account bucket 

# Exam Tips
* Secure S3 with
  * Bucket Policies 
  * MFA Delete
  * Backing your bucket up to another S3 bucket owned by a separate account

# Database Designs
* Recommended white paper -- read it!!  "AWS Storage Options"
  * Note the Anti-Patterns for different technologies

* Multi AZ's vs Read Replicas
  * Multi-AZ for DR only, not for scaling. Uses synchronous syncing
  * Read Replicas are for scaling out, NOT DR. Asynchronous synching
* RDS Use Cases
  * Ideal for existing applications relying on MySQL, Oracle, SQL, PostgreSQL, MariaDB and Aurora
  * Full compatibility so most tools, libraries, etc should work unmodified
  * Optimal for new applications with structure data with sophisticated querying and joining capabilities needed
  * ACID compliance: Atomicity (two or more discrete pieces of info, commit all the pieces or none), Consistency (transaction creates new valid state of data or if any failure, returns data to state before it started), Isolation (transaction in process and not yet committed must remain isolated from any other transaction), Durability (commited data is saved by the system so that if the system fails and restart the data is available in its correct state)

* When NOT to use RDS
  * Index and query-focused data can be better for DynamoDB (you don't need joins and complex transaction)
  * Numerous BLOBs (binary large objects like audio files, videos images) then S3 might be better
  * Automated scalability - RDS has push button scalability to scale UP but dynamodb automatically scales OUT
  * Other database platforms other than those supported (DB2, Informix, Sybase) then maybe use your own managed instance or a database AMI
  * Complete control - app requires OS-level control of db server with 3rd party software perhaps then use self managed EC2 instance

* DynamoDB Use Cases
 * Need to automatically scale your database! (RDS is only push-button with downtime)
  * NoSQL db with load read and write latencies
  * ability to scale storage and throughput up or down as needed without code changes or downtime
  * Common uses: mobile apps, gaming, digital ad serving, live voting, and audience interfaction for live events, sensory network, log ingestion, metadata for S3 objects
  * Highly available, scalable database 

* DynamoDB Anti-Patterns
  * Pre-written application tied to a traditional relational database
  * Joins and/or complex transactions
  * BLOB data (use for the metadata but use S3 for the actual data)
  * Large data with low I/O rate -- use S3 since it is not required to have high I/O in this scenario

## Exam Tips
* Multi-AZ = Synchronous
* Read Replica = Asynchronous
* RDS is optimal for structured data that required sophisisticated querying and joining 
  * ACID
* Don't use RDS for 
  * Index and query focused data (DynamoDB)
  * Numerous BLOBs (S3)
  * Automated scalability (DynamoDB)
  * Other database platforms such as DB2, Informix, Sybase (EC2)
  * Complete Control (EC2)
* Don't use DynamoDB for
  * Prewritten apps tied to traditional apps (RDS)
  * Joins or complex trx (RDS)
  * BLOB data (S3) but use Dynamo for metadata
  * Large data with low I/O rates (S3)