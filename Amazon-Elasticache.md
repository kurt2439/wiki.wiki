# Elasticache
* Based on: https://d0.awsstatic.com/whitepapers/performance-at-scale-with-amazon-elasticache.pdf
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
* Lazy caching / lazy population / cache-aside
  * most prevalent form of caching
  * populate the cache only when request by the application
    * Query received; in cache? yes-> return object no-> lookup, populate cache, return object
  * Only contains objects the application actually requests which helps keep cache size manageable. New objects added as needed, least-accessed keys evicted by default
  * while scaling, application automatically adds objects to the new cache nodes when the application first requests them
  * cache expiration easily handled by deleting the cached object. on next request the object will be re-populated
  * widely understood and supported out of the box
* Use Case:
  * lazy caching strategy should be used when your data is ready often but infrequently written (user profile rarely updated but accessed throughout application)

* Write-through cache
  * update cache in real time when the db is updated
  * pro-active to avoid unnecessary cache misses for data you know is going to be accessed (top 100 game leaderboard, top 10 news stories
  * Typically straightforward to update the cache while updating db
* Advantages: 
  * avoids cache misses -- can help application perform better
  * shifts delay to user updating data which is more along user expectations where a series of cache misses can give a random user the impression your app is slow
  * simplifies cache-expiration -- it's always up to date
* DISAdvantages
  * cache can be filled with unnecessary objects not being accessed. Consume extra memory and also evict more useful items from the cache
  * lots of cache churn if certain records are updated repeatedly
  * when cache nodes fail those objects will not be in the cache so need a way to re-populate (lazy population)

* Use case:
  * Combine with lazy caching
    * Lazy caching caches on reads and write-through caches on writes
  * targeted optimization for specific situations

* cache-expiration
  * can get complex quickly...no silver bullet and a whole arm of computer science aimed at this problem
  * Always use a TTL for your cache keys (except those written by write-through caching) 
    * Helps catch bugs where you forget to update or delete a cache key; eventually it will be removed and refreshed
  * For rapidly changing data such as comments, leaderboards, activity streams just set a short TTL of a few seconds instead of using write-through caching or complex expiration logic. 
    * Quick and easy to add a cache key for a query being hammered in production
  * Russian doll caching by creating nested records of collections of cache keys by a topic (users, stories, comments in a news page)
  * WHen in doubt just delete a cache key if you're not sure whether it's affected by a db update or not. your lazy caching will re-populate

* Thundering Herd / Dog piling
  * Many different application processes simultaneously request a cache key, get a cache miss and then each hits the same db query in parallel.
    * Can have massive impact if the query requires ranking a large dataset for example
  * Adding TTLs to your cache keys can exacerbate this problem (lots of users following someone, TTL expires for that users profile and then many duplicate identical queries)
  * Also common when adding a new cache node
  * If you use the same TTL everywhere, many objects might expire at the same time -- introduce some degree of randomness in the TTL length (+/- 2 minutes). Usually only very large sites have to worry about this but good to know about

* Best solution in cases above is to pre-warm the cache
  * Script the same request your application will make -- hitting a set of URLs or whatever
  * cache misses will result in cache keys being populated and the new cache node will fill up
  * run the script when adding new cache nodes but before attaching the node to your application 
  * If you think you will do this often, you can automate by triggering the script to run whenever your app receives a cluster reconfiguration event through Amazon SNS (SImple Notification Service)

* Cache (almost) everything! not just heavily hit queries or expensive calculations. Many parts of the application might benefit from this... 
  * But beware the cases where it is not appropriate...inventory level when purchasing, or price. 

# ElastiCache for Redis
* Redis can unlock more interesting possibilities for our application due to higher-level data structures as as lists, hashes, sets and sorted sets
* Redis composed of clusters and nodes like memcached but some important differences
  * higher-level data structures cannot be horizontally sharded (simple keys and counters can be across multiple redis clusters)! Redis cache clusters are always single node
  * replication supported for redis both for high availability and to separate read workload from write workload
    * ElastiCache for Redis primary node can have one or more replicas (up to 5 but use as few as necessary [populate a few AZs] since this will create a performance hit)
    * primary node is read/write; replica is read-only and asynchronous 
  * Can fail over primary node automatically to a replica in a failure using the Multi-AZ feature
    * Some data-loss is a potential downfall of redis design!
    * Same DNS is maintained as old primary node so no code update needed
  * Persistence supported so backup and recovery is possible but cannot completely guard against data-loss due to asynchronous nature

* Not recommended as a replacement for your only data store -- better fit is DynamoDB or RDS in long-term storage scenarios

* Primary read/write node with a Multi-AZ replica
!(Redis MultiAZ Replica)[https://s3.amazonaws.com/kurt2439publicimages/redis-multiaz.png]

* Distributing Read/Write workload
  * Separate read/write workloads in the app so you can scale your read workload with replicas (two redis connection handles)
  * Only send writes to primary node
  * Can return stale data due to asynchronous replication. Is that Okay?
    * Yes? if only for display purposes
    * Yes? if a cached value
    * No? if a situation where user could have just edited the value
    * No? if used for application logic
    * No? if used as a lock or queue with multiple simultaneous processes accessing
  * If NOT OK then you need to read from the primary node
* Primary write node with read-only replica
!(Redis Write Node with RO Replica)[https://s3.amazonaws.com/kurt2439publicimages/redis-multiaz-read.png]

* Multi-AZ with Auto-Failover
  * Failover can take several minutes depending on how in-sync the replica is
  * Need to detect failure, suspend writes, select a read replicate and promote it to the new primary, update DNS to new IP address
  * Application cannot write during this time! So architect to limit the impact of these types of failover events for greater overall availability

* Most complicated scenario! Shared primary nodes in individual clusters (only possible using simple keys and counters) with write primary sharded node and read-only sharded replica nodes
  * two redis handles: one for sharded primary nodes (writes) and one for sharded replicas (reads)
  * You don't have to separate the read/write workload when sharding like this of course...
!(Redis sharded key-value)[https://s3.amazonaws.com/kurt2439publicimages/redis-advanced-sharded.png]

* Uses Cases:
  * Game Leaderboard: sorted sets guarantee the uniqueness and ordering of elements
  * recommendation engines: calculating recommendations requires very fast access to very large dataset. use counters for likes/dislikes and lists for products that have been liked/disliked by various users. then use "Slope One" or "Jaccardian similarity" to recommend similar items. 
  * chat and messaging: subscribe/publish functionality. doesn't get persisted to disk. 
    *Amazon SNS for a reliable topic-based messaging system
  * Queues: lists can be used for this. very fast and once and only once delivery and guaranteed message ordering. But can cause problems with backup and recovery if you haven't configured persistence correctly
    * Amazon SQS for a managed queue service is recommended!

## Client Libraries
* Unlike memcached, redis clients do not often support Consistent Hashing because the nature of the data structures must reside in a single memory image in order to perform properly!
  * So no horizontal sharding with advanced data structures across multiple nodes
  * "Redis Cluster" released in version 3.0 to deal with this but new and only with certain data types, certain subset of redis functionality and important caveats about data loss. 

# Monitoring
## Cache Efficient
* CloudWatch metrics from ElastiCache
  * Most important CPU usage: node is overtaxed either by too many concurrent requests or by performing dataset operations in the case of Redis
    * Redis is single-threaded so multiple the CPU usage x number of cores (example, a 4 core system with 25% usage means redis is maxing out 1 core completely). Larger instance needed!
  * Evictions: large number of evictions means your cache is running out of space
  * CacheMisses: can be large with lazy population. Large cache miss + large eviction count = cache thrashing due to lack of memory
  * BytesUsedForCacheItems: actual amount of cache memory that memcached/redis is using. Both allocate as much system memory as possible so OS memory metrics don't give you the full story 
  * SwapUsage: should never swap
* In well-tuned scenario cache bytes used will almost equal max memory parameter; cache hits increase faster than misses; low number of evictions
* Strict "Russian Doll Caching" never cause cache items to expire, only memcached/redis eviction so then following cache misses/bytes used

## Hot Spots
* certain keys might be much more popular than others (popular user) and this can create un-even load on your nodes
  * To confirm, send metrics from your app on cache get/puts to look for popular keys -- but only if you have a problem since this will slow down your app
  * If the hot keys are more or less evenly distributed then that's good...
  * In extreme cases 1 key can cause significant load problems so it's good to have good metrics about your cache especially the most popular cache keys
  * Only affects applications at very high scale usually. 

## Memcached memory optimization
* Uses a slab allocator which means it allocates memory in fixed chunks and manages chunks internally
  * Can be more efficiently and predictable in memory access patterns than if it used the system malloc() 
  * But ridgidly allocated once  and cannot be changed later so might run out of memcached chunks and still have plenty of system memory available
  * Be aware of "chunk_size" and "chunk_size_growth_factor"

## Redis memory optimization
* redis has a good write up on this: http://redis.io/topics/memory-optimization

## Redis Backup and Restore
* When redis backup and restore is enabled, elasticache can automatically take snapshots of your redis cluster and save them to amazon S3
  * You must have more memory available than your dataset consumes because redis forks a background process and uses copy-on-write -- fast changing datasets will cause data to be copied and consume additional memory
  * Strongly recommended to enable backups and store for 7 or more days
  * Can use backups to prewarm a new redis node
  * can also migrate to a larger EC2 type by: suspend writes; take snapshot; create new redis cluster with snapshot; point app to new redis cluster
    * You could send your writes an Amazon SQS while doing migration and then pull them into the cluster after

## Auto Discovery in Memcached
* Not necessary as node failure will result in a new node with the same DNS and most client libraries will reconnect but can be useful if you need your application to automatically add/remove nodes
  * Some libraries support this built in
  * Send configuration events to SNS from ElastiCache; subscribe to SNS events in app; respond to SNS event of node add/remove by running Auto Discovery code; reconfigure application list of nodes