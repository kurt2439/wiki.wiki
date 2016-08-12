# S3
Secure, durable, highly-scalable object storage. Easy to use, with simple web interface to store and retrieve any amount of data from anywhere on the web.

* Great for file storage. Flat files. You can upload files  
* Object based storage. Not for OS or DB on (then you need block based storage)  
* Spread across multiple devices and facilities  
* Size can be between 1 byte and 5Tb  
* Unlimited storage (obviosly managed by amazon datacenter technicians)
* Stored within buckets
* Universal namespace for S3 so names must be unique globally

### Exam Tips
* Read after write consistency for PUTs of new objects (immediately available)
* Eventually consistency for overwrite PUTS and Deletes (can take some time to propagate)
* S3 is object based so it consists of key:value, filename:data, then the version ID (for versioning) and metadata (creation date, modification date, etc), sub-resources and ACLs

### Basics
* 99.99% Availability for S3
* 99.99999999999% (11x9's) durability for S3 platform
* Tiered Storage Options
* Lifecycle Management (objects get moved automatically between storage tiers on S3)
* Versioning of files
* Encryption of Data
* Secure data using ACL and Bucket Policies

### Tiers
* S3 - 99.99% avail, 99.99999999999% durable. Stored redundantly across multiple devices in multiple facilities and is designed to sustain the loss of 2 facilities concurrently
* S3 - IA (Infrequently Accessed) data that is accessed less frequently but rapid access when needed. lower fee but charged a retrieval fee
* Reduced Redundancy Storage (RRS) - 99.99% durability, 99.99% availability. Data that can be regenerated or you can afford to lose. Still rare to lose files
* Glacier - very cheap but only for archival. 3-5 hours to restore object from glacier. for as little as 1 cent per gigabyte per month. infrequently access. **Charged for**: storage (more you use, the cheaper), requests, data transfer pricing.

### Buckets
* Items opened are not public by default
* Items in a bucket can be in different storage tiers, and encrypted or not by modifying details of an uploaded file object.
* Versioning once enabled cannot be disabled on that bucket. If you delete an item, you can go to "Show" Versions and then delete the "delete marker" for that file (the latest update). 
* Integrates with Lifecycle Rules
* Versioning does **actually store multiple files** (no de-duplication), so it can cost a lot to have each version of that file saved if they are large or you have many versions. Each file has its own Version ID.
* Cross Region Replication requires a second bucket with versioning enabled on both buckets. When you create this you will have to Add an IAM Role to connect the two buckets, but you can just view the role provided and click apply. Note that only future uploads to the bucket will be replicated!
* MFA Delete capability so if you want to delete you have to use two factor authentication to do that.

### Lifecycle Management
* To move to Infrequent Access you must wait at least 30 days and the file MUST be at least 128Kb
* When archiving to Glacier further you need to wait an additional 30 days (60 days)
* However if you do NOT use Infrequent Access at all, you can ship off to glacier after 1 day (Strange).
* Remember Glacier retrieval time is 3-5 hours while S3 IA or Regular is milliseconds
* Enabling Versioning on the bucket enables more options for Lifecycle Management, such as how to handle current version and older versions (you can expire a current version, and then permanently delete from the older versions section)

## CloudFront
* This is a CDN
* Edge Location : location where content will be cached. Separate from Regions and Availability Zones
* Origin : origin of files that the CDN will distribute. Can be an S3 bucket, EC2 instance, elastic load balancer, or Route53. But usually S3 bucket or EC2 Instance.
* Distribution: Name given to CDN which consists of collection of Edge Locations
* Web Distributions - Typically used for websites
* RTMP Distribution - Used for media streaming -- mostly adobe flash files
* Can be used to deliver your entire website including dynamic, static, streaming and interactive content using global networking of edge location. Requests are automatically routed to nearest edge location so best possible performance. Optimized to work with other AWS like S3, EC2, Elastic Load Balancing and Route 53. Also works with non-AWS origin server.
* Edge Location are not just READ only, you can write to them too. Will be replicated back up to origin. Objects cached for the life of the TTL
* You can clear cached objects manually but you will be charged!
* You can have multiple origins within the same distribution!
* You can restrict access to your distribution using signed URLs or signed cookies
* Can also secure content with Web Application Firewall
* If you use a custom alternate domain name and SSL then you must upload your own SSL certain
* When viewing your distribution you can restrict content based on geographic location. Whitelist or Blacklist particular countries. Also Invalidations where you can clear cached objects manually (cost!).

### Bucket Security
* By default all buckets are private
* Bucket Access Controls with Bucket Policies (bucket wide), Access Control Lists (for individual files)
* Can be configured to create access logs which log all requests made to the S3 bucket.
* Types of Encryption: 
 * In Transit (to and from bucket) 
  * secured with SSL/TLS
 * Data At Rest
  * Server Side Encryption: 
   * S3 Managed Keys - SSE-S3 (AES256): Each individual object has it's own key (seriously??)
   * AWS Key Management Service SSE-KMS (Managed keys): Separate permissions for use of envelope key (which protects your encryption key), also allows audit trail of when your key was used and by whom
   * Customer Provided Keys - SSE-C : Customer manages keys themselves  and amazon manages encryption when you write to disk or decryption on read.
  * Client Side Encryption: You encrypt it and upload to S3

### Storage Gateway
Service connects an on-premise software appliance with cloud based storage so provide seamless and secure integration between on-premise IT environment and AWS storage infrastructure. Securely store data to the AWS cloud for scalable and cost effective storage.  
* A Virtual Appliance you setup that replicates your information to AWS S3 or potentially Glacier
* Three different types of options
* Gateway Stored Volumes: Keep entire dataset on-site. Backups this data up asynchronously to S3. Inexpensive and Off-site backups. Recovery locally or to EC2
* Gateway Cached Volumes: Only most frequently access data stored locally. Entire data set is stored in S3. Perhaps use to offset buying a massive SAN array for your office/data center. Without internet connectivity you lose access to all your data, however.
* Gateway Virtual Tape Library can have limitless collection of virtual tapes. Each virtual tape backed by S3 or Glacier. Exposes an industry standard iSCSI interface which provides your backup application with on-line access to the virtual tapes. Supported by NetBackup, Backup Exec, Veeam, etc.

### Import Export Service
* Import Export Disk: Acceslerates moving large amounts of data into and out of the AWS cloud using portable devices for export. Transferred directly off your device using Amazon high speed internal network. Amazon sends the disks back to you. **Import to EBS, S3, Glacier. Export from S3.**
* Import Export Snowball: Petabyte scale disk transfers that uses secure appliances to transfer large amounts of data. Tamper resistant enclosure, 256 bit encryption, Trusted Platform Module designed to ensure security and fill chain of custody of your data. Erased after the data transferred off it. **Import to S3, Export to S3**

### S3 Transfer Acceleration
Utilizes CloudFront Edge Networking to accelerate uploads to S3. Use distinct URL to the edge location.