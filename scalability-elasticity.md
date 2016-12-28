# Scalability and Elasticity

# CloudFront
* Read the FAQ!!!
* Can be used to delivery entire website including dynamic, static, streaming and interactive content using a global network of edge locations. 
* Requests automatically routed to nearest edge location so content delivered with best performance
* CloudFront optimized to work with other AWS services (origins) like S3, EC2, ELB, Route53

* Distribution Types
  * Web distributions
  * RTMP distributions (rtmp protocol)

* Geo Restriction
  * Let's you choose the countries in which you want to restrict access to your content
  * Whitelists or Blacklists particular countries
  * Can be done either using the API or the console
  * Viewer from blacklisted countries will see a HTTP403 error
  * Can create custom error pages

* Support for GET, HEAD, POST, PUT, PATCH, DELETE, OPTIONS
* Does NOT cache response for POST, PUT, DELETE, PATCH -- proxied back to origin 
  * But it still enabled connection to the Edge location...just not cached

* SSL - HTTP or HTTPS
  * Use default CloudFront URL or your own custom URL with your own SSL certificate
* Dedicated IP Customer SSL: allocated dedicated IP addresses to serve your SSL content at each CloudFront edge location. VERY expensive but will support older browsers ($600 per certificate per month?)
* SNI (Server Name Indication) Customer SSL relies on the SNI extension of TLS which allows multiple domains to serve SSL traffic over the same IP address by including the hostname viewers are trying to connect to. Older browsers don't support it. 

* CNAME Support
  * Can have 10 cname aliases to each distribution
  * Also supports wildcard cname

* Invalidation Requests
  * Multiple options for removing a file from the edge locations.
  * Simply delete the file from origin and when the object reaches the expiration period defined in the object HTTP header it will be removed
  * In the event more immediate removal is needed you can use the invalidation API to remove the object from all Amazon CloudFront edge locations

* Zone Apex Support : naked domain name
  * Can map apex to the CloudFront distribution
  * Route53 will response to each request for an alias record with the right IP address(es) for your CloudFront distribution. Route53 doesn't charge for queries to Alias records that are mapped to a CloudFront distribution

* Dynamic Content Support
  * Supports content that is personalized or customized using HTTP cookies. 
  * Specify whether CloudFront should forward some or all of your cookies to custom origin server. 
    * CloudFront then considers the forwarded cookie values when identifying a unique object in its cache
  * End users get both the benefit of content that is personalized for them with a cookie and the performance benefits of CloudFront.
    * Can also log the cookie values in CloudFront access logs

## Exam Tips
* 2 distro types: web and rtmp
* Geo restriction to white list or black list a country
* SSL with CloudFront using default URL or your own custom URL. If custom you can use dedicated IP custom SSL or SNI custom SSL
* SUpports GET HEAD POST PUT PATCH DELETE OPTIONS
* Does not cache responses to POST PUT DELETE PATCH, requests proxied always to origin server
* CNAMEs supported
* Objects can be removed from cache using invalidation API (charged for this but immediate)
* Zone APEX records support in CloudFront with Route53 by using Alias
* Dynamic content definitely supported and you can use HTTP cookies

# ElasticCache
* Memcached v Redis engines
* Simple: memcached, Complex: Redis
* memcached scales horizontally (is redis cluster supported now? check?)
* Multi-threaded support in memcached only (has this changed?)
* Redis handles advanced data types, ranking and sorting of data sets, publisher and subscriber capabilities, persistence, multi-az, backup and restore!

## Exam Tips
  * Use memcached for 
  * simplest model possible
  * Scale out according to demand
  * Shard data across multiple nodes
  * Use multiple cores
  * Cache objects such as a database?????

* Use redis
  * complex datatypes like strings, hashes, lists and sets
  * sort or rank in-memory data-sets
  * persistence of your key store
  * replicate your data from the primary to one or more read replicas for availability
  * automatic failover 
  * publish and subscribe - client being informed of events on the servers
  * backup and restore possibilties

# Kinesis
* Kinesis streams enable you to build custom apps that process or analyze streaming data for specialized needs
  *  Continuously add various types of data such as clickstreams, applications logs, and social media to a kinesis stream from hundreds of thousands of sources
  * Data available for your kinesis apps to read and process from the stream within seconds 
  * data only persists for 24 hours (can be up'ed to 7 days)

* Producers dump data into stream shards by:
  * Amazon Kinesis Streams API: PutRecord (single data record), PutRecords (multiple data records)
  * Amazon Kinesis Producer Library (KPL): Available on github. customers do not need to develop same logic every time they create an app for data ingestion
  * Amazon Kinesis Agent: Prebuilt java application you can install on your linux devices

* Shard: unit of measurement of data when referring to kinesis
  * 1 shard provides a capacity of 1MB/s data input and 2MB/s data output
  * 1 shard can support up to 1000 PUT/s
  * Specify number of shards when you create a stream
  * Dynamically add/remove shards from stream as data throughput changes via 'resharding'

* Partition Key
  * Many different shards -- group data by shard using a partition key. Partition key tells you which shard the data belongs to.
  * Partition key specified by application putting data into a stream

* Sequence Number
  * Each data record has a unique sequence number -- unique key
  * Sequence number is assigned by Streams after you write to the stream with client.putRecords or client.putRecord
  * You can't use sequence numbers to logically separate data in terms of which shard they come from (only using partition keys). 

* BLOBs
  * data your producer adds to the stream. Maximum size is 1MB

## Exam Tips
* Scenarios where you are streaming large amounts of data that needs to be processed quickly
* Data producers / shards / records (sequence number, partition key, data blob) / data consumers (kinesis streams applications -- ec2 instance querying the stream and running some analysis/intelligence and then storing somewhere persistent)
* Data stored for 24 hours by default, can be increased to 7 days
* use S3, Redshift etc to store processed data for longer term

# SNS Mobile Push
* Subset of Simple Notification Services
* Publisher -> SNS Topic -> Subscribers (SQS, HTTPS, Email, SMS, Apps)

* You can send push notifications to your customer applications on both mobile and desktop applications!
* Supports ADM (Amazon Device Messaging), Apple Push Notification Service (APNS) for iOS and OSX, Baidu Cloud Push (Baidu), Google Cloud Messaging for Android (GCM), Microsoft Push Notification Service for Windows Phone (MPNS), Windows Push Notification Services (WPN)

* Setup
  * Request creds from mobile platforms
  * Request token from mobile platforms
  * create platform application object
  * create platform endpoint object
  * publish message to mobile endpoint