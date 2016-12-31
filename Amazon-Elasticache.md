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