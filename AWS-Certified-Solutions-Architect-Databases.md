# Databases
RDS - OLTP
* MSSQL, MySQL, PostgresSQL, Oracle, AUrora, MariaDB

RedShift - Data Warehousing: Use for business intelligence. 
* Tools like Cognos, Jaspersoft, SQL Server Reporting Services, Oracle Hyperion, SAP NetWeaver. Used to pull in very large and complex data sets. Usually used by management for performance analysis. 

OLTP vs OLAP
* Online Transaction Processing and Online Analytics Processing various in types of queries run.
 * OLTP: Pull up row of data such as name, data, address, etc for some Order Number
 * OLAP: Need to pull in lots of different records in order to figure out some net profit perhaps

Data Warehousing databases use different type of architecture both from a database perspective and infrastructure layer. Big queries like this can hurt your production database performance so creates a copy of your database or parts of it where it can run queries like these in isolation. 

ElasticCache supports two open source caching engines: Memcached and Redis

Database Migration Services - DMS - Migrate your DB to AWS. AWS handles data type transformation, compression, and parallel transfer while ensuring data changes to the source database that occur during migration process are automatically replicated to the target. 

AWS scheme conversion tool automatically converts the source database scheme and majority of custom code including views, stored procedures, and functions to a format compatible with the target database. 

## RDS
Choose among backing DB options. Create a new Security Group for the RDS instance and select that. 

Edit inbound rules to allow mysql from the source security group where you connecting host is sitting!

After RDS is deployed you will get an endpoint connection string which you can use to connect to the RDS instance.

### Backups
Automated Backups: Allow you to recover to any point in time within particular retention period (1 day - 35 days). Take full daily snapshot and store transaction logs throughout the day.
* Stored in S3
* Get free storage space equal to the size of your DB
* Taken within defined window. Storage I/O may be suspended while data is being backed up, latency may be higher.

Snapshots: These are manually initiated. Stored even after you deleted originally RDS instance, unlike automated backups. 

Whenever you restore either automated backup or snapshots, restored version will always be a new RDS instance with new RDS endpoint.

Encryption for data at rest support for MySQL, ORacle, SQL Server, Postgresql and MariaDB. Done using AWS Key Management Service (KMS). Once encrypted, so is its automated backups, read replicas and snapshots. 
* Encrypting existing DB is not supported. You must created with encryption enabled from the start. 

Restore to Point in Time available from RDS Instance Menu. You specify the exact hours, minutes, seconds to restore to using the replay logs. 

You can copy snapshots to different regions, restore to different instance size classes, migrate to a different database type

## Multi Availability Zone
Uses replication to have read-only copies in different AZ but NOT for performance improvements. If primary fails (or planned db maintenance) then AWS will fail-over to master in another AZ using the same endpoint name. Disaster Recovery only. NOT used for performance benefits. Read Replicas should be used for this.

## Read Replicas
Uses asynchronous replication to create exact copy of database that allows reads. Application in instances can read from different replicas to relieve pressure on read heavy workloads on the database cluster (or the primary 
server). 
* Supports MySQL, PostgresQL, MariaDB (NOT SQL Server or Oracle)

* Read replicas for scaling NOT Disaster Recovery
* Must have automatic backups turned on. Up to 5 read replicas of any databases. You can have read replicas of read replicas (higher latency)
* Each replica has own DNS endpoint.
* Cannot have read replicas that have Multi-az
* Can create red replicas of Multi-AZ source database though
* Can promote a Read Replica to its own database. This breaks the replication.
* Read Replica can be in second region for MySQL or MariaDB (NOT PostgresQL)

## DynamoDB
Fast and flexible NoSQL service for all applications that need consistent single-digit millisecond latency at any scale. Supports both document and key-value data models. Push button scalable!

* Stored on SSD storage
* Spread across 3 geographically distinct data centers (don't say across 3 different availability zones)
* Eventual Consistent Reads (default): Consistency usually reached within 1 second. Best read performance
* Strongly Consistent Reads: returns a result that reflects all write that receive a successful response prior to the read. Can you wait a second or not?

* Pricing based on provisioned throughout capacity
 * Write throughput $0.0065 per hour for every 10 units
 * Read throughput $0.0065 per hour for every 50 units
 * Storage Costs of $0.25 per GB per month
 * Can be expensive for writes but cheap for reads

## Redshift
Fast and powerful and cheap, petabyte scale warehousing service. OLAP Transaction types. 

All about adding up sums of columns, not individual record query. Columnar Data Storage: Organizes data by column with data sequentially stored by column. Column based systems require far fewer I/Os, greatly improving query performance. Advanced Compression allows much higher compression because similar data is stored sequentially on disk. Amazon Redshift automatically samples your data and selects the most appropriate compression scheme. Massively Parallel Processing (MPP) distributes data and query load across al nodes. Makes it easy to add nodes and maintain fast query performance. 

* Single node up to 160GB of data
* Multi-node with leader node (managed client connections and receives queries). Compute nodes behind that (up to 128) that store data and perform queries and computations.
* Prices on computer node hours. Billed for 1 unit per node per hour. Charged for backup and data transfer (within VPC, not outside)
* Encrypted in transit using SSL
* Encrypted at rest using AES-256
* Only available in 1 Availability Zone

## Elasticache
service that makes it easy to deploy operate and scale an in-memory cache in the cloud. improve latency and throughput for ready heavy workloads. Use for I/O heavy or compute heavy queries

memcached: elasticache is protocol compliant so whatever you work with memcached works with elasticache

redis: key value store that supports data structures such as sorted sets and lists. Elasticache supports master / slave replication and Multi-AZ which can be used to achieve Multi-AZ redundancy. 

## Aurora
MySQL compatible RDS engine that combines speed and availability of high-end commercial databases with simplicity and cost effectiveness of open source dbs. Provides up to 5x better performance than MySQL at a price point 1/10 that of commercial databases while delivering similar performance and availability.

* Start with 10Gb db and scales in 10Gb increments up to 64Tb AUTOMATICALLY
* Computer resources can scale up to 32vCPUs and 244Gb of memory. "Push button" but still requires downtime
* Maintains 2 copies of DBs in each AZ with minimum of 3 AZ. 6 copies of your data. This is only for DATA not necessarily if you only have 1 Aurora instance and that AZ goes down. 
* Can handle loss of up to 2 copies without affecting database write availability and up to 3 copies without affecting read availability. 
* store is self-healing. data blocks an disks continuously scanned for errors and repaired. 

Two types of replicas
* Aurora Replicas (currently 15) - automatically fails over to replica. Define with different tier level so Amazon knows which replica to fail over to. 
* MySQL Read Replicas (Currently up to 5) - does not automatically fail over to MySQL Read-Replica