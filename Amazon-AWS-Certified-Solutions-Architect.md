# AWS 
## Global Infrastrucure 
11 Regions & 30 Availability Zones as of 2015  
5 more regions and 10 more availability zones coming in 2016  
Region (a geographical area) consists of 2 or more availability zones (datacenter)  
Edge Locations are CDN End Points for CloudFront (many more than there are regions)  

### Networking
Virtual Private Cloud - VPC - basically a datacenter within AWS account. Separate and isolated in terms of resources.
Direct Connect - Dark Fiber direct connection to AWS??
Route53 - Amazon DNS Servers (port 53 for DNS)

### Compute
EC2 - Virtualization in the cloud. Virtual machines...
EC2 Container Service - Container management service to run stop and manage docker on EC2
Elastic Beanstalk - Deploy application services and code into correct platform. Java code, etc. 
Lambda - Run code without provisioning or managing servers. Pay for compute time.