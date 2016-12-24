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