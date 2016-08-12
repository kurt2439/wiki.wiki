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

### Storage
S3 - File Storage. Object based storage for flat files. Secure, durable, highly scalable
Cloud Front - Amazon CDN. Integrates with other AWS Services. Lots of Edge locations. 
Glacier - low cost archiving for long term arching and backup
EFS - Elastic File System - File storage for EC2 instances. NAS in the cloud. Centralized file storage. Block level storage.
Snowball - Import / Export service. Send in own hard disks to AWS to load data into platform using their own internal network. Enterprise so Amazon sends you some device which you pay for by the day.
Storage Gateway - Connects on premise software machine (VM) with cloud based storage. Seemless and secure connection from on premise infrastructure to the AWS platform

### Databases
RDS - Relational Database Services - SQL, MySQL, Oracle, Aurora, MariaDB, Postgresql, etc
DynamoDB - NoSQL DB service. 
Elasticache - Cache database services in the cloud. Relieve stress on RDS. Cache frequent queries. 
Redshift - Data warehouse service. Highly performant.
DMS - Database Migration Services - Migrate databases into AWS and convert between Oracle to MySQL, etc.

### Analytics
EMR - Elastic Map Reduce - Way of processing big data
Data Pipeline - Move data from one area or one service to another
Elastic Search - managed service to deploy and operate elastic search in the cloud
Kinesis - Stream data on AWS. 
Machine Learning - Makes it easy for developers to use machine learning. Amazon uses it to suggest products based on purchases you've made.
Quick Sight - Business Intelligence Service. Employees can get visualizations and get analysis from data easily.

### Security and Identity
IAM - Identity Access Management - control users, groups, roles. Password auth policies, 2 factor auth
Directory Service
Inspect - Install agents on EC2 instances and inspect for security vulnerabilities and suggestions on how to increase security 
WAF - Web Application Firewall 
Cloud HSM - Hardware Security module - Secure cloud based infra using HSM devices
KMS - Key Management Service

### Management Tools
Cloud Watch
Cloud Formation - amazing? best things about AWS? Makes manual things much faster and easier?
Cloud Trail - Audit what happens on AWS platform
Opsworks - Configure and manage applications using Chef
Config - fully managed AWS resource inventory, configuration history and change notifications. Config rules can be made to automatically check configuration of AWS rules. "All EBS volumed created are encrypted", etc.
Service Catalog - Manage catalog of IT services approved for use on AWS
Trusted Advisor - Automated service for scanning environment for ways to save money, increase security.

### Application Services
API Gateway - Easy for developers for create publish maintain APIs at scale
AppStream - Stream windows platforms from the cloud. 
CloudSearch - Managed service for simple and cost effective search service for application. Highlighting, auto-complete, geo-spacial search...
Elastic Transcoder - Media transcoding service in the cloud. Scalable, easy to use, cost effective. 
SES - Simple E-Mail Service
SQS - De-couple infrastructure. First service ever launched.
SWF - Simple Workflow Service - Build services that have a workflow. Used by Amazon for their own order fullfillment service.

### Developer Tools
CodeCommit - Code Control service. Git service.
CodeDeploy - Automate code deployment to any instance. EC2 or on-premise servers
CodePipeline - Continuous delivery service for application updates. Builds, tests and depoys code whenever there is an update based on your definitions.

### Mobile Services
Mobile Hub - Build test and modify operation of mobile apps
Cognito - Save mobile data in AWS cloud.
Device Farm - Test your web apps against real smart phones in AWS cloud
Mobile Analytics - Track usage, etc
SNS - Simple Notification Service - Send notifications from the cloud

### Enterprise Applications
WorkSpaces - Virtual Desktop in the Cloud
WorkDocs - Secure Enterprise Storage and Sharing service. Dropbox for Enterprise...
WorkMail - Exchange clone. 

### Internet of Things
Internet of Things 