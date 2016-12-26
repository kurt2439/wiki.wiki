# Deployment Management

# CloudFormation
* Don't need to worry about order or provisioning or dependencies with CloudFormation Template
* Supported Services
  * Auto scaling
  * CloudFront
  * CloudTrail
  * CloudWatch
  * DynamoDB
  * EC2
  * ElastiCache
  * Beanstalk
  * Kinesis
  * IAM
  * OpsWork
  * RDS
  * RedShift
  * Route53
  * S3
  * SimpleDB
  * SNS
  * SQS
  * VPC

* CloudFormation Stack v Template
  * Template is the diagram, Stack is the end result of the diagram (what is deployed)
  * Create, Update, Delete stacks using CF templates
  * JSON format

* Elements of a Template
  * file format, version number are mandatory!
  * List of AWS resources and their associated config values are mandatory!
  * Template params (optional)
    * Input values are supplied at stack creation time (limit 60)
    * Ouput values required once a stack has finished building (limit 60)
  * List of data tables (optional)
    * Used to lookup static config values like AMI's, instance sized, etc

* Outputting data:
  * Use Fn:GetAtt to output data

* Can be used to create roles in IAM
* Can grant EC2 instances access to roles
* VPC can be created and customized and everything within VPCs
  * You can specify IP address ranges, individual IP addresses, and pre-existing elastic IPs
* VPC Peering
  * Can create multiple VPCs inside a template
  * Can enable VPC Peering using cloud formation if they are in the same account
* Route53 can create new hosted zones or update existing hosted zones using templates. 
  * Add, change items such as A records, aliases, CNAMEs
* Chef and Puppet Integration
  * Configure down to application layer
  * Bootstrap scripts also available by describing them in your CloudFormation template

* Stack creation errors
  * By default automatic rollback on error feature is enabled. Causes AWS resources that CloudFormation has successfully created to the point where the error occurred to be deleted
  * You are charged for resources that are provisioned even if there is an error
  * CloudFormation itself is free

* Stacks can wait for applications
  * WaitCondition resources acts as a barrier until external source signals to continue

* You can specify deletion policies
  * Snapshot EBS and RDS instances before deletion. 
  * Specify a resource that should be preserved and not deleted (S3 bucket?)

## Exam Tips
* Big topic?
* Good ideas of which services are supported
* Which part of template is mandatory?
* Multiple VPCs in one template
* VPC Peering only if two VPC are in same account
* Chef, Puppet, Bootstrap scripts supported
* Use Fn:GetAtt to output data
* Automatic rollback on error feature is enabled
* You are charged for resources during error
* Stacks can wait for applications to be provisioned using "WaitCondition"
* Route53 completely supported
* IAM role creation and assignment is also supported

# Elastic Beanstalk
* Upload your applications and beanstalk automatically handles the deployment of capacity provisioning, load balancing, auto-scaling, and application health monitoring. 
* CloudFormation supports ElasticBeanstalk but but obviously Beanstalk cannot provision CloudFormation Templates
* Good for developers without experience in using AWS

* Supports:
  * Tomcat for Java
  * Apache for PHP/Python
  * Apache/Nginx for Node.js
  * Passenger for Ruby applications
  * IIS 7.5 for .NET

* What can you control with Beanstalk?
  * CloudWatch monitoring and get notifications on app health and other events
  * Adjust app server settings (JVM settings) and pass environment variables
  * Run other app components such as memory caching service side by side with EC2
  * Access log files without logging in to the application servers

* How to provision with Elastic Beanstalk
  * Upload deployable code (WAR) or push your git repo (only changes between pushes are replicated)
  * AWS Toolkit for Visual Studio and Toolkit for Eclipse allow you to deploy your app to ElasticBeanstalk and manage it without leaving your IDE
  * Designed to support multiple running environments
  * Applications are versioned so you can roll back or launch an older version in separate network if necessary

* How does it work?
  * Application files stored in S3
  * Can set Beanstalk to copy application logs every hour to S3 
  * You can use S3 for application storage by including the AWS SDK as part of your apps deployable code (as part of the WAR file for instance)

* Can ElasticBeanstalk provision RDS instances?
  * Yes, connection string exposed via environment variables
  * Can be fault tolerant within a single region using AZ
    * NOT between regions

* Only supports Amazon Linux AMI and Windows 2012
  
* Security
  * By default, publicly available 
  * Can be restricted at the VPC level and fully supports IAM (Identity Access Management)

# OpsWorks
* Lab -- Stack - Layers - Recipes

## Exam Tips
* ElasticBeanstalk can provision RDS, supports IAM and VPC. Full acccess to the resources under EB. Code stored in S3. Multiple environments are allowed to support version control. You can roll back changes. Only changes from git pushed up. 

* CloudFormation: know the services supported. Remember what is mandatory. Can create multiple VPC inside on template and enable VPC Peering put only within same AWS account. Chef, Puppet, Bootstrap scripts supported. Use Fn:GetAtt to output data. Automatic rollback on error feature is enabled by default. Will charge for resources deployed up to the error point but it will roll back. Stacks can wait for applications to be provisioned using the "WaitCondition". Route53 Completely supported for all functions. IAM role creation and assignment is supported.