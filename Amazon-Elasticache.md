# Elasticache
* If you want to perform well at scale then a effective caching strategy is perhaps the biggest factor. 
  * Improve latency and throughput for read heavy workloads 
* Can Cache:
  * database queries
  * computationally intensive workloads that manipulate datasets (recommendation engines, high performance compute simulations) where disk-based store would be a significant bottleneck
  * Remote API calls

* Amazon ElastiCache is a web service that makes it easy to deploy, operate and scale an in-memory cache in the cloud, deployed in a few minutes with a few API calls. 
  * Integrates with
    * EC2
    * RDS
    * CloudFormation
    * AWS Elastic Beanstalk
    * AWS OpsWorks

* ElastiCache provides resource provisioning, failure detection and recovery, and sofware patching
  * Detailed monitoring metrics associated with cache nodes (receive alarm if node is overloaded with requests)

* Setup Instructions here: http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/GettingStarted.html

* Can be used with relational databases like MySQL/MSSQL or NoSQL such as DynamoDB or MongoDB or no database at all (like with distributed computing applications). 

## Alternatives to ElastiCache
* there are other layers in AWS where caching could happen

* Amazon CloudFront: CDN, cache web pages, image assets, videos and other static data at the edge. Also can be places in front of dynamic content like web apps. BUT only caches rendered page output. Valuable but doesn't remove the ned for application caching!

* Amazon RDS Read-Replicas: MySQL can have asynchronous read replicas but this only provides duplicated data -- not cached calculations, aggregates or arbitrary custom keys. Also much slower than in-memory caches. More useful for distributing data to remote sites or apps

* On-host cacheing: simplistic approach and a BAD IDEA is to store data on each Amazon EC2 application instance local to the server. No efficient from cache -- applications start with empty cache and hammer data tier. Cache invalidation is a nightmare. Rule out interesting use cases for in-memory caches like sharing data at high speed across a fleet of instances. 

## Memcached vs. Redis
* Memcached: wide adopted in-memory key store, historically the gold standard. ElastiCache is protocol-compliant so popular tools will work seamlessly. Multi-threaded meaning is makes good use of larger EC2 instance sizes with multiple cores. 
  * Due to expendable nature of memcached nodes (no persistence) ElastiCache manages as a pool that can grow and shrink similar to an EC2 Auto Scaling group and includes automatic node replacement and Auto Discovery
  * Choose If:
  * object caching is the primary goal (offload database)
  * as simple a model as possible
  * large cache nodes requiring multithreaded performance utilizing multiple cores
  * scale horizontally
  * automatically increment/decrement counter (both work well)

* Redis: key-value store that supports advanced data structures such as sorted sets, hashes and lists. Disk persistence built-in so data can be long lived. Data replication between nodes allowing Multi-AZ redundancy. 
  * Due to replication and persistence, ElastiCache handles Redis more like a relational database: stateful entities that include failover, similar to how Amazon RDS manages database failover
  * Choose if:
  * Advanced data types such as lists, hashes and sets
  * Sorting and ranking datasets (like with a leaderboard) is helpful
  * Publish and subscribe capabilities are useful
  * persistence is important
  * Multiple AWS Availability Zones with fail-over

## ElastiCache for Memcached
* Typical goal is to offload reads from database or other primary data source.
  * Hot spots of data that are queries frequently but only updated periodically. 
  * Cheaper to add in-memory cache than to scale up to a larger database cluster
  * In-memory cache is easier to scale out
  * Request buffer in the event of a sudden spike in traffic

* Memcached is the best fit for a caching focused solution

## Memcached Architecture
* Put memcached in the same availability zone as your application servers (specify the "Perferred Zone" option during cache cluster creation.
  * Also select "Spread Nodes Across Zones" so the nodes will be spread as evenly as possible among the zones
  * Some requests will go to a different zone and have higher latency but the impact to the failure of a particular AZ will be minimized

![ElastiCache Architecture](https://s3.amazonaws.com/kurt2439publicimages/memcached-architecture.png)

* Works great with DynamoDB (especially popular with mobile and game companies because DynamoDB allows for higher write throughput at lower cost than traditional relation databases) because dynamoDB uses a key-value access pattern similar to ElastiCache which simplifies the programming model.
  * Don't need to use relation SQL for the primary database and then key-value pattern for the cache as is the case with RD Models

## Selecting right cache node size
* Supports many different types of cache nodes but since newest node types support the latest-generation CPUs and networking capabilities M4 or R4 are recommended.
  * M4 has smaller sizes available and R3 provide proportionally more RAM per CPU core, enhanced networking performance and the cheapest price per GB of RAM

* Get a ballbark estimate of cache memory by multiplying the size of items you want to cache by the number of items you want to keep cached at once
  * Rough estimate by serializing your cached items and counting characters (then multiply by 2 since typically 2 bytes per character)
  * Memcached adds approx 50-60 bytes of internal bookkeeping data to each element
  * cache key consumes up to 250 characters (2 bytes each)

* Make your best guess and then adjust after getting some real world data

* Make sure your application is setup for consistent hashing which will enable you to add additional memcached nodes to scale your in-memory layer horizontally. 

## Security Groups and VPC Design
* ElastiCache supports subnet security groups in Amazon VPC and classic EC2 security groups
* Strongly recommended to deploy ElastiCache and your apps in Amazon VPC 
  * Fine-grained access rules and control over private IP addressing
  
* Launch ElastiCache cluster in a private subnet with no public connectivity for best security (neither redis nor memcached has any serious authentication or encryption capabilities)
  * Only allow access from your application tier (port 11211 for memcached; 6379 for redis)
  * Create a private VPC in each AZ needed; create a vpc subnet group; open ports; create elasticache subnet group that contains the VPC private subnet(s) created; launch elasticache cluster into the correct VPC and correct elasticache subnet group
![ElastiCache VPC Design](https://s3.amazonaws.com/kurt2439publicimages/memcached-architecture.png)

![ElastiCache VPC Subnets](https://s3.amazonaws.com/kurt2439publicimages/elasticache-vpc-subnet.png)

# Caching Design Patterns
## How to apply caching
* Is it safe to use a cached value? One piece of data can have different consistency requirements in different contexts (price at checkout vs price on a product page)
* Is caching effective for the data? Some access patterns are not suitable for caching (sweeping through the key space of a large dataset that changes frequently)
* Is the data well structured for caching? Sometimes simply caching a database record can offer significant advantages. Other times data best cached in a format that combines multiple records together. 
  * Due to simplicity of key-value store you might need to cache a data record in multiple different formats so you can access it by different attributes in the record

## Consistent Hashing (Sharding)
* You need a way to efficiently spread your cache keys across your cache nodes
  * Don't use a modulo algorithm to allocate your cache entry to a particular node! When you scale out a very high percentage of your cache will be wiped as it needs to move to a new node!
  * Instead use consistent hashing which pre-allocates integer ranges into partitions of a ring (with each node having ownership of some number of partitions)
  * Requires more math compute compared to modulo but worth it
  * most modern libraries support consistent hashing but it is often not the default!!

## Libraries
* All modern languages have library support for memcached
  * Recommended to use a client with Auto Discovery of new nodes added to cluster
    * This won't matter if a node dies as AWS will replace it with a node of the same DNS name
    * Only matters with scaling but could be important when load increases!

## Common Strategies
