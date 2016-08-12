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
