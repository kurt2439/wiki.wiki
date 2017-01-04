# Elastic Map Reduce Best Practices
* Based on https://d0.awsstatic.com/whitepapers/aws-amazon-emr-best-practices.pdf
* Fully managed hosted Hadoop framework on top of EC2. 

## Intro / Overview
* Big data is about collecting, storing, processing and visualizing massive amounts of data so companies can distill knowledge from it, derive valuable business insights from that knowledge, and make better business decisions -- all as quickly as possible
* Hadoop expands horizontally to accommodate growing data volumes
* Hadoop can process structured as well as unstructured data

* Amazon Elastic MapReduce simplifies running Hadoop and related big data applications on AWS
  * Removes cost and complexity of managing the Hadoop installation
  * Spin up performance optimized hadoop cluster in the AWS cloud on the latest high performance computer hardware and network without capital investment
  * Expand and shrink a running cluster on demand 
  * MapReduce architecture distributes the computational work across a cluster of virtual servers running in the AWS cloud

## Moving Data to AWS
* Optimize in all scenarios!
  * Upload data into AWS in parallel from multiple clients each using multithreading to provide concurrent uploads or employing multipart uploads for further parallelization
  * TCP settings such as window scaling and "selective acknowledgement"

* Scenario 1: If you need to move large amounts of data from your current storage HDFS to Amazon S3 OR from S3 to EMR and HDFS:
  * Use S3DistCp -- Amazon's extension of DistCp for S3
  * Add S3DistCp as a step in a job flow you can efficiently copy large amounts of data to another location on AWS where subsequent steps in your EMC clusters can process it
    * from S3 into HDFS / between S3 buckets / from HDFS to S3
  * Copies data using distributed map-reduce jobs: runs mappers to compile a list of giles to copy to the destination; then reducers perform the actual data copy. 
  * Main advantage of S3DistCp is having a reducer run multiple HTTP upload threads to upload the files in parallel
  * Under certain circumstances the S3DistCp can be faster than DistCp
  * If you run this from your own cluster from HDFS to S3 than you need to do some extra steps to get the libraries, etc. 

* Scenario 2: 
  * If your data isn't stored on multiple HDFS nodes than you can't copy the data simultaneously from multiple nodes but there are several other strategies
  
  * Use Jets3t java library 
    * open source java toolkit for develoeprs to create powerful yet simple applications to interact with amazon s3 or CloudFront. Both APIs and also tools that let you work with S3 or CloudFront without writing java apps
    * 'Synchronize' is a CLI tool for syncing directories on your computer with an S3 bucket. Ideal for backups or synching between computers. Can be configured to open as many upload threads as possible and saturate the connection
  * GNU Parallel CLI utility can help multithread a list of inputs for 's3cmd put' command
  * AWS Import/Export can be used for initial data transfer and bulk data upload to AWS; then incrementally add data using other data collection and aggregation frameworks
  * AWS Direct Connect:
    * Dedicated network connection from your premises to AWS can reduce bandwidth costs (cheaper bandwidth rate than over internet), increase bandwidth throughput (1 or 10Gbps link) and provide more consistent network experience
    * Multiple virtual interfaces using 802.1q VLANs so use the same connection to access public resources and previcate resources while maintaining network segregation. These can be reconfigured at any time to meet your needs. 
      * Bulk transfer OR store data in AWS and process in your DC / vice-versa

* Scenario 3: Moving large amounts of data from Amazon S3 to HDFS
  * Use S3DistCp: Using Amazon EMR, run S3DistCp from the command line to copy to local HDFS
  * DistCp but this is not optimized

## Data Collection
* Common challenge of processing large amount of data in Hadoop is moving data from the origin to the final collection point. 
  * Collecting data in a scalable and reliable manner has an important place in big-data architecture 
  * AWS users can leverage frameworks that have already been written to provide scalable and efficient distributed data collection

* Apache Flume 
  * Distributed, reliable, and available service for efficiently collecting, aggregating and moving large amounts of log data. Simple and flexible architecture based on stream data flows. Robust and fault tolerant with tunable reliability mechanisms and many failover and recovery mechanisms 
  * Agents, Collectors, and a Master. 
    * Agents collect data such as web logs, api logs, syslogs or other periodically published data. Install the Flume Agents on the data source (web server, ad server, other data generating source)
    * Data shipped to the collectors whose responsibility is to store that data in permanent storage like S3 or HDFS
  * Flume has a simple but powerful hierarchical data collection model allowing you to setup more agent nodes to collect data so you need fewer collectors 
  
* Fluentd
  * Similar architecture to Flume or Facebook's Scribe but easier to install and maintain and has better documentation and support than either of them. 
  * Input (logs: HTML, JSON, tailing files, syslog), Buffer (if cannot write to output), Output (persistent storage: S3, SQS, MongoDB, Redis, etc)

## Data Aggregation
* Combine individual records into a large bundle of data
* Benefits:
  * Improve data ingest scalability by reducing the number of times needed to upload data to AWS (upload smaller number of larger files)
  * Reduce the number of files store on Amazon S3 (or HDFS) which inherently helps provide better performance when processing data on Amazon EMR (Hadoop performs better with fewer large files compared to many small files)
  * Provide a better compression ratio. Large files often compress better than many smaller ones
* Flume and Fluentd can aggregate between copying to the final destination (S3 / HDFS)
  * S3DistCp has an aggregation feature if you are using another framework that doesn't support aggregation 

* How Hadoop Processes Data
  * Hadoop splits your data (files) into multiple chunks to be passed to a single map tas. 
    * If using HDFS than that framework already has separated the data files into multiple blocks. 
    * S3 requires using HTTP range requests. Size of requests varies on EMR AMI Used. Latest uses larger chunks. HTTP requests done in parallel
![HDFS Blocks](https://s3.amazonaws.com/kurt2439publicimages/hadoop-hdfs-blocks.png)
![S3 Range Requests](https://s3.amazonaws.com/kurt2439publicimages/hadoop-split-http-req.png)
  * Regardless of which storage type, the impact of the compress algorithm is important. 
    * 1 large GZIP file would be processed by 1 mapper since the file cannot be split
    * plain text or some LZO will allow your file to split into multiple chunks and process the chunks in parallel 
 
* Best Practice: Aggregate Data Size
  * Depends on compression: 
    * Gzip 1-2GB since they cannot be split and only a single mapper is assigned to process your data. This also means a single thread (single mapper) is responsible for fetching data from Amazon S3 which is throughput limited.
    * If data files can be split then 2-4GB is more suitable

* Best Practice: Controller Data Aggregation Size 
  * None of the mentioned log collectors currently support file sized aggregation only time based so creating files of the right size is trial and error to find the right aggregation period 

* Best Practice: Data Compression Algorithms 
  * Compression important for: lower storage costs; lower bandwidth costs; better data processing performance by moving less data around between storage, mappers and reducers; better processing performance by compressing data the Amazon EMR writes to disk (write less frequently)
  * Depends on:
    * How fast you need to compress/decompress files
    * How much data storage space you want to save
    * Whether the data files are so small they don't require splitting or so big that they do
    * When possible choose native compression libraries like GZip which can perform better than the java implementations 
  * Can also compress data in transit between mappers and reducers as well as any memory overflow to disk that happens on the mappers while they are compiling their lists

* Best Practice: Data Partitioning
  * Data partitioning is an essential optimization to your data processing workflow. Without any data partitioning in place your data processing job needs to read or scan all available data sets and apply additional filters in order to skip un-necessary data. Very time consuming and expensive approach for larger data sets. 
  * Data partitioning lets you create unique buckets of data and eliminate the need for a data processing job to read the entire data set
  * Depends on
    * Data type (time series?)
    * Data processing frequency (per hour, per day, etc)
    * Data access and query pattern (query on time VS query on geo location) 
  * Example: Logs that you need to process every hour then you partition on date like '/data/logs/YYYY-MM-DD/logfiles...'

## Processing data with Amazon EMR
* Picking the right instance size
  * Depends whether load is CPU or Memory intensive
    * Memory: m1.xlarge or m2 family have enough memory and CPU power
    * CPU: c1.xlarge, cc1.4xlarge, cc2.4xlarge or cc2.8xlarge have suitable memory and CPU to handle
  * Since Hadoop tries to use memory as much as possible sometimes insufficient memory can create a problem (like when performing a sort or group-by on large amount of data) -- the data spills to disk which is much slower: AVOID this by using an instance with more memory and thus improve performance
  * Amazon EMR allows you to experiment with instance sizes. Just switch between different instance profiles and shutdown and restart the cluster to find a profile that better fits your needs
  * Amazon EMR automatically configures each instance with the appropriate Hadoop specific configuration settings such as: Java Memory (heap ) size per daemon; number of mappers per instance; number of reducers per instance
  
* Pick the right number of instances for your job
  * Depend on the size of your data set and how quickly Hadoop should process your data. 
  * The larger the data set, the more splits Hadoop creates, which can allow Hadoop to run more tasks to process your data
  * An optimal EMR cluster can process all mappers in parallel but this may be limited by price OR necessitated by how quickly you need to process the data. 
  * If you cannot run all mappers for the splits of the dataset then Hadoop puts the extra splits in a queue until more mappers become available 
  * Different instance sizes have different number of mappers they can run in parallel (m1.small runs 2 for example)

* Estimating the Number of Mappers your job requires
  * Number of mappers depends on the number of hadoop splits. If your files are smaller than the HDFS or S3 split size then the number of mappers is equal to the number of files. If your files are bigger than the split size than the number of mappers is the sum of each files / the split size. 
    * Example: Split size of 64MB
    * 100 files of 60MB each = 100 mappers
    * 100 files of 80MB each = 200 mappers
    * 2x60MB, 1x120MB, 2x10MB = 6 mappers
  * You can also run your job on any Amazon EMR cluster and note the number of mappers calculated by Hadoop for the job. Check the JobTracker GUI or the job output. 

## Amazon EMR Cluster Types
* Two types of clusters offered: Transient and Persistent 
* Transient shuts down when the job or the steps (series of jobs) are complete. Persistent stays running

* Use Transient when:
  * Total number of EMR processing hours is less than 24 per day and you benefit by shutting down cluster when not in use
  * You are not using HDFS as primary data storage
  * Your job processing is intensive, iterative data processing
* Models to calculate should include time to setup the EMR cluster, load data from S3 and running the job 
  * Some models using iterative data processing where you process the same data over in HDFS; then you should instead calculate the total time including transferring data from S3 to HDFS

* Use Persistent when:
  * You frequently run processing jobs where it's beneficial to keep the cluster running after the previous job
  * Your processing jobs have input-output dependency on one another. Although it's possible to share data between two independency Amazon EMR clusters, it may be beneficial to store the result of the previous job on HDFS for the next job to process
  * In rare (so says Amazon) cases where it is cheaper to store data in HDFS instead of S3

## Common EMR Architectures
* Architectural Pattern #1: Amazon S3 instead of HDFS
  * Store data in S3 in accordance to data partitioning, data size, and compression best practices
  * EMR nodes pull data from S3 and process it as the data downloads -- EMR does not copy the data to local disk instead the mappers open multithreaded HTTP connections to S3, pull the data and process them in streams
  * Many benefits:
  * S3 is highly durable data storage
  * S3 allows you to encrypt your data at rest
  * Using S3 instead of HDFS limits concerns around los of NameNode (no idea what this means)
  * S3 features like security and lifecycle management
  * S3 scales infinitely -- run as many EMR nodes as necessary to pull data in parallel to EMR nodes. Speeds up data processing without need to scale your HDFS storage. 
  * S3 is cost effective: 100GB is 100GB whereas 100GB in HDFS with a replication factor of 2 is 200GB
  * Can use Transient EMR clusters with S3
  * Additional corruption protection since versioning allows you to combat corruption before data is moved to EMR cluster
  * S3 has lifecycle management and gives you the ability to purge and delete data based on pattern and duration of time the content has been stored on S3
  * Disadvantages too!!!!
    * For iterative data processing jobs where data needs processing multiple times with multiple passes, this is not an effective architecture. Data is pulled from S3 over network multiple times. 

* Architectural Pattern #2: S3 AND HDFS
  * Store data in S3 according to data partitioning, data size and compression best practices
  * Prior to running your data processing job, EMR copies data to HDFS using S3DistCp: this speeds up iterative processing since this avoids the data copy from S3 every time the EMR nodes process the data
  * Same advantages as above
  * You can use Transient EMR clusters even with iterative data in this architecture
  * Disadvantages too!!
    * Copying your data from S3 to HDFS introduces a delay to your data processing workflow -- but with iterative workloads the quicker data processing can compensate for the delay

* Architectural pattern #3: HDFS and S3 as a backup storage
  * Store data directly on HDFS, EMR nodes process the data locally and use S3DistCp to copy the data to S3 periodically 
  * Main benefit is ability to run data processing jobs without first copying the data to the EMR nodes
  * Disadvantages too!!
    * Data durability -- EMR nodes use ephemeral storage so if a node dies the data is gone -- it can be replicated to other nodes but if enough nodes die then you lose the data
    * Amazon recommends periodically backing up selected data partitions (not the entire data set at once to avoid overloading the EMR cluster) to S3 using S3DistCp

* Architectural Pattern #4: Elastic Amazon EMR Cluster (Manual & Dynamic)
  * Start EMR cluster with enough nodes to process your daily flow of data
  * As data grows over time, you monitor the capacity (using CloudWatch) and make sure your cluster keeps up with your needs
  * EMR exposes several CloudWatch metrics
    * Number of mappers running
    * Number of mappers outstanding
    * Number of reducers running
    * Number of reducers outstanding
  * If you notice a large number of outstanding mappers or reducers you may need to increase your EMR cluster nodes either manually or dynamically with API, CLI or via AWS Console. 

* Dynamic/Manual clusters can take advantage of the 3 different EMR node types to scale the resources appropriately:
  * Master node: runs JobTracker and NameNode
  * Core nodes: runs JobTracker and DataNodes
  * Task nodes: run TaskTracker only (no HDFS, only meant for data processing: mappers and reducers)
* Task nodes are most easily added or removed from the cluster to meet demands since they have no local data. 
* To automate a dynamic EMR cluster, CloudWatch metric alarm threshold could trigger a SNS (Simple Notification Service) notification to an HTTP endpoint hosted on an EC2 instance or Elastic Beanstalk. This simple HTTP endpoint (customer developed) would take the HTTP notificatoin from SNS and trigger a node add/remove from EMR using the EMR API

* Advantages here:
  * Control costs by scaling according to requirements
  * Most Hadoop architectures limit you to the resources the Hadoop nodes provide, in Amazon EMR you can control and improve processing time by adding more capacity as required. 

## Optimizing for Cost with EMR and EC2
* EMR clusters are charged by the hour! So if you only use for 5 mins, it costs you 1 hour. No sense in optimizing to save a few minutes processing time in most cases. 
* EMR is a batch processing framework, if you need to reduce your processing time by minutes then you may be better served by frameworks like Twitter's Storm or Apache Spark. 
* Adding more nodes to increase performance is cheaper than spending time optimizing your cluster (According to amazon)

* On-demand instances: pay for compute capacity by the hour with no required minimum commitments
* Reserved Instances (RI): option to make low, one-time payment for each instance you want to reserve and in term receive a significant discount on the hourly usage charge for that instance
* Spot Instances: bid for unused EC2 capacity and bring your computing cost down by paying the EC2 hourly charge at a discount

* Depending on your EMR workload you can optimize costs for EMR by purchasing EC2 Reserved Instances or Spot Instances. On-Demand instances are a good option if you have a transient EMR jobs or if your EMR hourly usage is less than 17% of the time
  * Greater than 17% EMR hourly usage could benefit from Reserved Instances! Significant discount on hourly usage charge for that instance
  * Reserved Instances offered based on EC2 instance utilization: Light, Medium, Heavy. 
    * Light: EMR workload that runs only a couple hours a day or a few days a week
    * Medium: Same RI's that EC2 has offered the last few years (??) -- don't run EMR all the time and want option to shut them down (Transient Clusters)
    * Heavy: Consistent, steady-state EMR workloads

* Cost Optimization and Consideration for Spot instances
  * Be careful with EMR on spot! While possible, and allowing you to save money on regular pricing, it has some caveats to think about
  * If you host your Hadoop Master Node as a Spot Instance and the market price rises, causing the instance to terminate then you will lose your entire cluster. Similiarly if you lose enough core nodes then HDFS will have to spend too much time re-balancing your data or potentially lose some. Task nodes are the best option here since if those instances terminate all that will happen is Hadoop JobTracker will detect a task-processing failure (mapper or reducer tasks) and retry the failed task on a different Amazon EMR node. 
  * You could still try running the entire EMR cluster on spot instances if you use S3 as your storage -- even losing your master or core nodes will allow you to try to re-run your processing job again later. 
  * You can mix and match RI and spot/on-demand instances to the best cost effect
