# Redshift
* https://d0.awsstatic.com/whitepapers/enterprise-data-warehousing-on-aws.pdf
* Fast, fully managed, petabyte scale datawarehousing solution that makes it simple cost-effective to analyze large volumes of data using existing Business Intelligence tools. 
* Columnar data warehousing engine with Massively Parallel Processing (MPP)

## What is a datawarehouse?
* Central repository of information coming from one or more sources: transactional systems and other relational databases contained structured, semi-structered or unstructured data.
* Data is processed, transformed and ingested at a constant pace
* Users: data scientists, business decision makers, business analysts
* Tools: BI tools, SQL Clients, Spreasheets

## Differences between Datawarehousing DBs vs OLTP (Online Transaction Processing) DBs
* Datawarehouse DB:
  * Batched writes
  * High volumes of reads
  * Generally denormalized data like Star or Snowflake scheme due to data throughput requirements
* OLTP DB:
  * Continuous write
  * High volume of small reads
  * Largely normalized due to high transaction throughput

## Analytics Architecture
* Analytics pipelines must handled large volumes of incoming data from heterogenous sources like databases, applications and devices
* Analytics Pipeline stages:
  * Collect data
  * Store data 
  * Process the data
  * Analyze and visualize the data
* Data Collection: Types of data
  * Transactional logs
    * Stored in RDBMS (complex joins, multi table row trx) or NoSQL (not well structured or schema changes often) 
  * Log data
    * Troubleshoot issues, perform analytics, audits based on log data. Can be stored on S3
  * Streaming data
    * Collect store and process continuously - Amazon Kinesis
  * IoT data
    * Capture device data and get intelligence from it. Work well to combine Lambda, Kinesis, S3, Machine Learning and DynamoDB to create applications without any infrastructure that can gather, process, analyze and act.
* Data Processing: Analyze collected information for intelligence to help you grow your business. Load your raw data into a data warehouse
  * OLAP: Online Analytic Processing (Generally batch based). Decouple this from OLTP and your OLTP workload will not be as affected by data processing
  * OLTP: Online Transaction Processing (generally real-time). Not well suited for batch processing.
* Types of Batch processing:
  * Extract Transform Load (ETL):
    * pull data from multiple sources into data warehouse
    * continously ongoing process with well-defined workflow: extracted, then cleansed/enriched/transformed before being store in datawarehouse
    * Hadoop frameworks like Apache Pig and Apache Hive commonly used to perform transformations on large volumes of data
  * Extract Load Transform (ELT):
    * Do transformation on the datawarehouse db when target system is powerful enough to handle this
    * Redshift is highly efficient in doing transformation so often used in ELT
  * OLAP: Online Analytical Processing
    * Store aggregated historical information in multi-dimensional schemas
    * Widely used in data mining
    * Extract data and spot trends on multiple dimensions 
    * Redshift optimized for fast joins to often used in OLAP systems
* Types of Real-time processing:
  * Amazon Kinesis can capture and store streaming data
    * Can process data sequently and incrementally on a record by record basis or over sliding time windows
    * can use processed data for wide variety of analytics like correlations, aggregations, filtering and sampling
    * Info derived from real-time processing gives companies visibility into many aspects of their business and customer activity like service usage, server activity, website clicks, geolocation of devices/people/physical goods and can respond to emerging situations
    * Requires highly concurrent and scaling processing layer
      * Lambda can process data directly from kinesis streams or IoT data
      * Amazon Kinesis Client Library (KCL) gives more flexibility than Lambda in batching incoming data for further processing. Also can do extensive customizations and transformations in processing logic
      * Kinesis Firehouse is easiest way to load data directly into AWS Redshift from streaming data. Define batching rules with Firehouse and let it run. Use existing BI tools to gain near real-time insight
* Analyze and Visualize data
  * SQL Workbench with ANSI SQL on Redshift
  * 3rd Party BI Tools on Redshift
  * Amazon Quicksite: Create visualizations, perform adhoc analysis, quickly get business insights from data. Integrated with Redshift
  * With S3 popular to use Apache Spark notebooks on ElasticMapReduce to analyze and visualize: run SQL or execute custom code in Python or Scala
  * Apache Zeppelin is an open source BI solution you can run on EMR to visualize data in S3 using spark SQL. Also works on Redshift.
* Review:
  * Collection: S3, Kinesis, DynamoDB, RDS (Aurora?)
  * Event Processing: Lambda, KCL apps, Kinesis Firehouse, 
  * Data Processing: EMR, Amazon Machine Learning
  * Analysis: Redshift, Quicksite

## Data Storage in DB Engines
* Row oriented databases: MSSQL, MySQL, Oracle, PostgresQL
  * Better suited for OLTP than OLAP
  * Every query has to read through all of the columns for all of the rows in the block that satisfies that query predicate, including columns you didn't choose. Significant performance bottleneck in Datawarehouse where your tables have more columns but queries only use a few
  * Number of techniques used to make these perform better with analytics: building materialized views, creating pre-aggregated rollup tables, building indexes on all possible predicate combinations, implementing data partitioning to levarage partition pruning by query optimizer, performing index based joins
  * Limited by resources on single machines. "Data marts" (segmenting certain data into different silos) helps by using functional sharding
* Column Orientied Databases: Redshift, Vertica, Teradata Aster, Druid
  * Each column into its own set of physical blocks: 
    * more I/O efficient for read only queries since only have to read columns in query from disk/memory
    * also high compression since each column data is the same and less I/O since that results in more data per block
  * Better choice for Datawarehousing
* Massively Parallel Processing architecture: redshift, druid, teradata aster, vertica, GreenPlum
  * Improve performance just by adding nodes
  * Also supported by frameworks like Hadoop and Spark

## Redshift Deep Dive!
* Columnar MPP based on ANSI SQL: popular choice for datawarehouses and data marts
* Automatically provision, configure, monitor, secure, backup in minutes for petabyte scale data warehouse
* Performance!
  * columnar storage, data compression, zone maps to reduce amount of I/O needed to perform queries
  * interleaves sorting enabled fast performance without overhead of maintaining indexes or projections
  * MPP to take advantage of all resources by parallelizing and distributing sql queries
  * underlying hardware built for high performance with local attached storage for maximizing throughput between CPU and drives and 10Gb network mesh between cluster nodes
  * Dense Compute (DC) or Dense Storage (DS) options available
  * Continous Deployment of software updates by Amazon
* Durability and Availability!
  * Redshift automatically detects and replaces any failed node in your data warehouse cluster. Replacement node available immediately and loads most frequently accessed data first so you can resume querying ASAP.
    * Uses data from another node (data mirroring in background)
    * Cluster in read-only mode until a replacement node is provisioned and added to the cluster (typically takes minutes)
  * Only one AZ but you can create a mirror and self manage replication and failover
  * Can keep copies of backups in multiple Regions
* Scalability and Elasticity!
  * Single node with 160GB to many nodes with a petabyte or more of compressed data
  * re-scaling cluster puts old one in read-only mode, node cluster spun up and data copied. You can keep querying the old and you only pay for the active cluster. Queries automatically redirected to new cluster and old one removed when it's ready. 
* Interfaces!
  * JDBC/ODBC drivers
  * validated integrations with BI and ETL vendors with load and unload executing in parallel to and from multiple resources like S3, EMR, DynamoDB
* Security
  * HTTPS available
  * Can be run in a VPC for network security
  * Data can only be accessed from a leader node
  * CloudTrail to monitor access
  * each block encrypted with hardware accelerated AES-256 during write to disk -- low level encryption so even intermediate query results are encrypted
  * Since data is also encrypted at rest and backups leave the data as is, backups are encrypted.
  * Keys managed by Redshift unless you choose to use a HSM or manage them yourself with AWS KMS (key management service)
* Cost
  * based on size and number of nodes in the cluster
  * free backup to s3 up to the total storage provisioned in your cluster. if you terminate or do more, you have to pay for it
  * no data transfer fee between S3 and and Redshift

## Ideal Usage Patterns
* Enterprise BI and reporting
* Analyze global sales for multiple products
* store historical stock trade data 
* analyze ad impressions and clicks
* aggregate gaming data
* analyze social trends
* measure clinical quality, operation efficiency, and financial performance in health care

## Anti Patterns!
* small datasets: parallel processing shows big gains at no less than 100GB or you might want to use Amazon RDS
* OLTP: Redshift is an analytic not a transactional database. Choose RDS or NoSQL instead
* Unstructured Data: Must work with default schema. Perform ETL on EMR and to prepare data for Redshift. You can use JSON key:value pairs and use native JSON functions in your queries
* BLOB data: best kept in S3 and keep reference in Redshift

## Popular Workflow
* Get data from different sources in S3
* Use EMR to transform and cleanse data. EMR has built in S3 integration with parallel threads to and from S3
* Use spot instances during the night to get new data into the system (if no one needs to use the data then). You can start bidding low then increase during the night if you aren't completing your job. If you hit a certain point, pay the on demand instance price
* Each source might have different transformation model: use separate EMR cluster for each transformation
* transformation jobs load clean, ready data back into S3
* Redshift loads data from s3 with parallel threads
* Readshift loads, sorts, distributes, and compresses the data into its table so queries can be done efficiently
* Visualize with Quicksite or another visualization platform