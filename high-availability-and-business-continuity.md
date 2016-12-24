# Backup and Restore Strategies on AWS (Based on their whitepaper)
* RTO vs RPO
* OPEX Cost Model (pay as you use) rather than heavy investment up front
* Automate disaster recovery deployment

## Services to support DR
* Regions
* Storage
  * S3 (11 9's durability and cross regions replication)
  * Glacier
  * EBS
  * Direct Connect
  * AWS Storage Gateway services
* Computer
  * EC2 Import Connector - virtual appliance which allows you to import virtual machine images from exitisting environment
* Networking
  * Route53
  * ELB
  * VPC
  * Direct Connect
* Databases
  * RDS
  * DynamoDB
  * RedShift
* Orchestration
  * Cloud Formation
  * OpsWorks
  * ElasticBeanstalk

## DR Scenarios
* Backup and Restore -> Pilot Light -> Warm Standby -> Multi Site
  * Cheapest -> Most expensive
  * Longest RTO/RPO -> Shortest RTO/RPO

## Backup and Restore Scenario
* S3 is ideal since it is durable and highly available over network.
  * Glacier for data that doesn't need to be as available
* Can also use AWS Import/Export to move large data sets

* Key steps
  * Select appropriate tool or method for backing up data into AWS
  * Ensure the correct data retention policy
  * Ensure security measures in place including encryption and access policies
    * Storage Gateway by default over HTTPS and HTTPS endpoints

## Pilot Light Scenario
* minimal version of environment is always running in cloud -- just core elements then scale up in recovery
* Database servers in place? Active Directory in place?
* AMIs ready to be started up when needed
* Networking
  * Use pre-allocated IP addresses or pre-allocated elastic networking interfaces (for apps with special licensing requirements requiring correct MACT Addresses)
  * ELB to distribute traffic to new AWS environment

* Key Steps
  * Setup EC2 isntances to replicate or mirror data
  * Ensure you have all supporting custom software packages available in AWS
  * Create and maintain AMIs of key servers where fast recovery is required
  * Regularly run these servers, test them and apply software updates and config changes
 
* Keys steps for recovery

## Warm Standby 
* Scaled down version of fully functional environment is always running in the cloud. 
  * builds on pilot light by extending elements and prepartion. Lower RTO because some services always running
  * run on mimimum sized fleet while still being fully functionaly. Scale horizontally when needed
  * use for testing, QA, internal use?

* Key steps for setup
  * Similar to pilot light...

* Key steps for recovery
  * Horizontal and vertical scaling
  * Change DNS or route 53 automated health checks
  * Auto scaling?
  * Add resilience or scale up RDS?

## Multisite Scenario
* Active-active configuration
  * route traffic to both sites symmetrically or asymmetrically 
  * some application logic to detect failure of DB services and switch over to working site?

* Keys Setup Steps
  * Setup AWS to duplicate current prod environment
  * DNS weighting or similar traffic routing to distribute incoming rqs to both sites
  * Configure automated failover to re-route traffic away from affected site

* Key Steps for 
  * Change DNS weighting to send all rqs to AWS
  * application logic to detect failed DB
  * auto scale to make sure site can handle additional load

# Exam Tips
* Given different RTOs and RPS and asked which AWS services should be chosen. All may be correct some more than others
* Know key Backup and DR technologies
  * S3: highly durable storage for mission critical and primary data storage. Redundantly store on multiple devices across multiple facilities within a region. 11x9 durability
  * Glacier: 3 hour or longer archived object retrieval system
    * VTL can take over 24 hours
  * EBS provides point in time snapshots of data volumes (but not schedulable in console; can be scripted!)
  * DynamoDB offers cross region replication
  * RDS allows snapshotting data from one region to another. Can have read replica running in another region
  * Redshift allows you to snapshot your data warehouse to be durably stored in SQ within same region or copied to another region. 

# Disaster Recovery and Businesses Continuity for Databases
* Current Solutions from providers
  * MS SQL: Always ON availability groups, SQL Mirroring
  * MySQL: Asynchronous replication
  * Oracle: Oracle Data Guard, Oracle RAC
* RDS Multi-AZ Failover
  * This is NOT a scaling solution!! Read replicas are used to scale
  * Automatic failover in case of
    * Loss of avail in primary AZ
    * Loss of connectivity to primary DB
    * Storage or host failure to primary DB
    * Software patching
    * Rebooting of primary DB
  * MySQL Oracle and Postgres use synchronous *physical* replication to keep data on standby up to date with the primary
  * SQL Server uses synchronous logical replication (in the application) using SQL Server-native mirroring
  * Multi-AZ ALWAYS uses synchronous replication.
    * Committing to database commits to primary and secondary  
    * Asynchronous is used for read replicas@ 
  * Backup and restores in multi-az is always done on the secondary to avoid I/O hit
  * You can *force* a failover from on AZ to another by rebooting your instance via the AWS console or an API call
## Read replicas
* Use built in replicate functionality (asynchronous) to elastically scale beyond the capacity constraints of a single db instance or read-heavy database workloads.
* Read only...
* Easily created with a few clicks in console or using API
* Always uses applications built in replication engine
* Uses:
  * Scaling beyond single db instance for read-heavy workloads
  * Serve read traffic while source db instance is unavailable
  * Run businesses reporting query against a read replica
* Supported on
  * Mysql 5.6: can use MyISAM and Innodb but only InnoDB supported by AWS
  * Postgres 9.3.5 and newer

* Creating read-replica
  * AWS will take snapshot of your database
    * If Multi-AZ not enabled then can take I/O hit of up to a minute 
    * If Multi-AZ IS enabled then the snapshot happens on the secondary and no I/O hit
  * Connect using new end point DNS address
  * Can be promoted to its own stand-alone database! 
    * Will break the replication link between primary and secondary however

## Exam Tips
  * Up to 5 read replicas for MySQL and Postgres
  * RDS gives ability to snapshot data from one region to another
  * Can have MySQL read replicas in different regions for Mysql, postgres, mariadb
  * Asynchronous for read replicas, synchronous for multi-az!
  * Can be built off multi-az databases
    * read replicas themselves cannot be multi-az
  * Can have read-replicas of read-replicas with mysql but increases latency
  * DB snapshots and automated backups CANNOT be taken of read replicas
  * Redshift snapshots of data warehouse can be copied to another reason from S3 snapshots
  * DynamoDB can be setup with cross region replication
 * If application does not require transaction support, ACID compliance (atomicity, consistency, isolation, durability), joins or SQL then consider using dynamodb instead of RDS!!

# Storage Gateways
* How to do data backup?
  * backup to S3 directly using API calls
  * backup to storage gateway which securely replicates to S3
* Gateway Cached Volumes
  * Store primary data in S3 and retain frequently accessed data locally. 
    * Cost savings on primary storage
    * Minimize need to scale on premise storage
    * Retain low latency to frequently accessed files
  * Up to 32TB per volume, and 32 volumes (1PB of data storage)
* Gateway Stored Volumes
  * Low latency access to entire dataset
  * Asynchronously backs up point in time snapshot to S3
  * Up to 16TB per volume, and 32 volumes (512TB of data)
* Gateway Virtual Tape Libraries
  * Limitless collection of virtual tapes
  * Each tape backed by S3 OR a Virtual Tape Shelf (VTS) backed by Glacier (big difference in retrieval time: S3 immediately, VTS up to 24 hours)
  * S3 VTL 1,500 virtual tapes (150TB) (then archive off to glacier)
  * Glacier VTS unlimited tapes

## General Features of Storage Gateway
* Can be deployed on premise or as an EC2 instance
* Can schedule snapshots
* Can be used with Direct Connect
* Can implement bandwidth throttling
* On premise runs on ESXi or Hyper-V
  * 4-8 vCPUS
  * 7.5 GB RAM
  * 75GB install
* Storage Requirements
  * Gateway cached needs storage for local cache and an upload buffer
  * Gateway stored volumes you need your entire dataset and an upload buffer
  * Gateway VTL you need local cache plus upload buffer
* Networking Requirements
  * Port 443 outgoing
  * 3260 iscsi target port
  * DNS port 53
* Encryption
  * Uses TLS/SSL
* Volumes
  * point in time incremental snapshots stored in S3 as EBS snapshot
  * can be scheduled for manually initiated
  * Can create new gateway stored volumes from a snapshot in recovery scenario
  * Use snapshot as starting point for new EBS volume and attach to EC2 instance
  * Gateway Cached snapshots can be used to preserve versions of your data, allowing you to revert to previous version of rollout a new gateway cached volume from a point in time snapshot
  * Virtual Tape Library Tape access is immediate, getting a tape from Virtual Tape Shelf can take up to 24 hours
* VTL Supports most common backup programs

## Exam Tips
* Know the three types and their use cases
* Access to VTL is instanteous but VTS can take up to 24 hours to get to VTL
* All data encrypted in transit with TLS and can be encrypted at rest with AES-256
* Gateway stored volumes are stored as EBS snapshots in S3
* Snapshots can be scheduled
* Bandwidth can be throttled
* Each storage gateway must be at each site if using multiple locations (offices)

# AWS Import/Export
* Being phased out in favor of snowball
* Accelerates moving large amounts of data into and out of cloud using portable devices using AWS high-speed internal network.
  * Often faster than Internet transfers and more cost effective than upgrading your internet connection
* Can be used for:
  * Import to S3
  * Import to EBS
  * Import to Glacier
  * Export ONLY from S3 (must be moved to S3 first and then export)
    * Export from a S3 bucket where versioning is enabled, but only the most recent versions will be exported.
* Encryption
  * highly recommend you encrypt your data to them but not required
  * AWS defaults to encrypt export data using TrueCrypt
  * AWS will wipe your disk but will not restore it (they will only send it back to you)

# Automated Backups
* Services that have automated backups:
  * RDS
  * Elasticache (Redis only)
  * Redshift
* Services without:
  * ECS (must be done with custom scripts)
* RDS
  * MySQL requires InnoDB.
  * Performance hit if Multi-AZ is NOT enabled
  * If you deleted an instance all automated backups are deleted but NOT manual ones!
  * All stored on S3
  * During restore you can change the engine type (SQL Standard to SQL Enterprise for example) provided you have enough storage
* Elasticache
  * Available only for redis cache cluster only (NOT memcached)
  * Entire cluster is snapshotted
  * Snapshot degrades performance (so schedule accordingly)
  * Stored on S3
* Redshift
  * Enabled automatically for data warehouse cluster with 1-day retention period
  * Only backs up data that has changed so most snapshots only use up a small amount of available backup storage
   * Backed up to S3
* EC2 
  * No automated backups; use CLI or python or something
  * Degrade performance
  * Stored in S3
  * Incremental changes since last snapshot. Only charged for incremental storage. Each snapshot still contains the base snapshot data.
 

# To Research
* File Gateway Option? http://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html