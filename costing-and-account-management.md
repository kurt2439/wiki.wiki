# Costing and Account Management

# Cross Account Access - Roles and Access
* Allow someone in another AWS account to have access to resources in your own
* Why?
  * Acquisition 
  * Multiple Accounts for Security purposes
  * Multiple Accounts for Billing purposes
  * Managed Service Provider access
* How to setup - Some blogs available on this (Cross Account Management)
  * If custom policy is needed (such as read and write access to a custom S3 bucket) create this policy first
  * Create role with cross account access
  * Apply the policy to that role and note the ARN (amazon resource number)
  * Grant access to the role (Role for cross account access asks you to allow permissions to a specific account)
  * Attach the policies desired to the role

# Consolidated Billing
* Paying account is linked to other accounts (test/dev, production, back office for example)
  * Gets 1 monthly bill for all the different services
  * Completely independent and cannot access resources of the other accounts
  * All linked accounts completely independent of each others
  * Limit of 20 linked account for consolidated billing (soft limit, still accurate?)
* Advantages
  * 1 bill per AWS account
  * Track charges and allocate costs
  * Volume pricing discount across all accounts combined (S3 for example goes from .03 per GB to .0275 per GB (on each GB over 5TB...) (tiered pricing)
  * Can share EC2 instance reservation between accounts (if one account isn't using all its reserved instances than other accounts on demand instances can benefit from the savings of unused reserved instanced)
* Billing alerts are available
* CloudTrail 
  * Per AWS account is enabled per region
  * Consolidate logs using S3 bucket:
    * Turn on CloudTrail in paying account
    * Create a bucket policy that allows cross account access
    * Turn on CloudTrail in the other accounts and use the bucket in the paying account (going directly again best practice from CloudGuru above...)
* Best Practices
  * Multi factor auth
  * Strong and complex root password
  * Only use for payment, not resource deployment

## Exam Tips
* Volume discounts on all your accounts
* Unused reserved instanced for EC2 applied across the group
* CloudTrail is always on a per account and per region basis but can be aggregated into a single bucket in the paying account

# Tagging and Resource Groups
* What are tags?
  * Key-Value pairs attached to AWS resources
  * Metadata
  * Can be inherited (from autoscaling, cloud formation, elastic beanstalk)
* What are resource groups?
  * Group resources according to assigned tags
  * Contain metadata like: region, name, health checks
  * Specific info
    * EC2: public and private IP 
    * ELB: Port configurations
    * RDS: Database engine
* "Create a resource group" in the console view to build a group based on tags (required), regions, or resource types
* Use "Tag Editor" to find resources that aren't tagged or edit tags of specific resources or groups of them

# Pricing Models for EC2 and RDS
* EC2: 
  *On Demand (pay by the hour)
  *Reserved (discount on hourly charge but 1-3 year commitment)
  *Spot (only activate when your bid price is met)
  *Dedicated (hardware dedicated to single customer, physically isolated from non-dedicated and other AWS accounts)

## Best use cases for different instance types
* On Demand: 
  * Applications with short term, spiky or unpredictable workloads that cannot be interrupted
* Reserved:
  * Applications with steady state or predictable usage that require reserved capacity
* Spit:
  * Applications that have flexible start and end times that are only feasible at very low compute prices. 

## Reserved Instance Details
* All up front: Largest discount (up to 75%)
* Partial up front: medium discount
* Nothing upfront: least discount (still cheaper than on demand)
* Contract length of 1 or 3 years

* You can modify reserved instances (RI's)
  * Switch AZs (or buy a regional benefit reserved instance)
  * Change the instance type within the same instance name
  * Need to submit a modification request which is processed providing the footprint remains the same (calculated on normalization factors)
    * Normalization Factors:
    * micro: .5, small: 1, medium: 2, large: 4, etc
    * 2 large instances: 2x4=8
    * So can be converted to 4 medium instance
    * Better to purchase large instance and have excess footprint capacity and then have the ability to break it down into more small instances later. 
    * Remember MUST be in the same family r2,g2, whatever (unless you pick a convertible reserved option)
    * If you have 10 RI's in 1 availability zone and want to split into 2 AZ's then you will end up with 2 RI's after. And you can't re-combine these later! 
    * Availability zone and network platform modifications supported for all product platform types
    * Instance type modifications only supported for linux
* Purchasing RI's
  * If you have 4 on demand and decide to purchase 2 RI's then it will be applied to 2 of your 4 On demand instances
    * MUST be the same instance family type, instance size, and availability zone (NOT region level unless you pick regional benefit reserved)

* RDS Reserved Instances (RI's)
  * Associated with: 
    * DB Engine
    * DB Instance Class 
    * Deployment Type
    * License Model
    * Region (NOT AZ)
  * If you change any of these characteristics before the RI term is up then it will revert to a On Demand instance until you re-align the characteristics or create a new RDS that matches. 
  * Applies to Multi-AZ's as well as read replicas
  * Read replicas require the DB instance class and region to be the same!
  * Remember this applies to region but not specific availability zone

## Exam Tips
* Largest discount on up front payments
* Contract length always 1 to 3 years (longer the more you save)
* Reserved instances for EC2 can be modified if same family and normailization factors are equal and not RHEL or Suse.
  * Better to purchase instance with more capacity than you need.
* Can switch EC2 RI's between AZ's but not between regions
* You can sell RC2 RI's on a market for AWS

* RDS can be reserved
  * Move between AZ but not regions
  * Reserved read replicas must be in the same region 

* Understand diff use cases of reserved, on demand, and spot instances
* Asking about most commercially feasible way of designing solution or asking for high availability with low RTO/RPO?

# EC2 Instance Types
* Know different families of EC2 instances are and their anticipated use cases
  * T2 (low cost general purpose) t2.micro to t2.large
  * M3/4 (general purpose application server) m3.mdium to m3.2xlarge; m4.large to m4.10xlarge
  * C3/4 (compute for cpu intensive apps, dbs) c4.large to c4.8xlarge
  * R3 (ram, memory intensive apps, dbs) r3.large to r4.8xlarge
  * G2 (graphics, video encoding, machine learning, 3d app streaming) g2.2xlarge to g2.8xlarge
  * I2 (IOPS high speed storage, noSQL, data warehousing) i2.xlarge to i2.8xlarge
  * D2 (dense storage, file servers, data warehousing, hadoop) d2.xlarge to d2.8xlarge