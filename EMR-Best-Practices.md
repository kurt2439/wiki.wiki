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

* How Hadoop Proccesses Data
  * Hadoop splits your data (files) into multiple chunks to be passed to a single map tas. 
    * If using HDFS than that framework already has separated the data files into multiple blocks. 
    * S3 requires using HTTP range requests. Size of requests varies on EMR AMI Used. Latest uses larger chunks. HTTP requests done in parallel
![HDFS Blocks](https://s3.amazonaws.com/kurt2439publicimages/hadoop-hdfs-blocks.png)
![S3 Range Requests](https://s3.amazonaws.com/kurt2439publicimages/hadoop-split-http-req.png)
  * Regardless of which storage type, the impact of the compress algorithm is important. 
    * 1 large GZIP file would be processed by 1 mapper since the file cannot be split
    * plain text or some LZO will allow your file to split into multiple chunks and process the chunks in parallel 
 