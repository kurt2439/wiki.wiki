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
* S3 is object based so it consists of key:value, filename:data
