# Jenkins on AWS
## Continous Integration
* Find an address bugs faster; improve software; reduce time to validate and release new software updates  
* Cultural Component: developers learn to push code frequently
* Automation Component: Build Service or CI: Automated builds and/or tests are run on the pushed code
* Challenges:
  * Maintaining single source code repository
  * Automating building (and doing it quickly)
  * Automating testing
  * Testing on a clone of production environment
  * Providing visibility of the process to the team
  * Allowing developers to obtain the latest copy easily 

## Continuous Delivery & Deployment
* code changes are automatically built, tested and prepared to production release
* Expands upon CI by deploying all code to a testing env, production env, or both after build stage is completed
* Fully automates release process; no developed approval needed
  * Product gets in front of customers more quickly

## Jenkins
* Available on the AWS Marketplace; widely documented; very well integrated; plugins for many AWS services
* Can be installed as a Server or Build Agent (or by default both on the same host)
* Master handles HTTP requests
* Worker nodes connect to a single master and handle specific build environments as well as offload resources
  * Creates a "build farm"
* Multiple master setup with attached worker nodes can be useful in situations with many teams using varied plugins and configurations. 

## Internals
* HTTP request opens 3 threads; SSH and Java Web Start (JWS) open 2 threads
* Master nodes maintain build logs and settings


## Architecting Jenkins
* All configuration stored in $JENKINS_HOME location; not in a database so this file system has to be synced
  * Elastic File System -- decouple configuration storage from jenkins node (create mount targets in VPC for each AZ where a Jenkins Master could run)
  * CloudBees High Availability Plugin to aid in syncing configurations across Jenkins Masters
* With single master setup, you could use CloudWatch to monitor server status and re-deploy when needed
* Runs on Linux or Windows
* Worker nodes probably need more disk space than master since this is where the build happens
  * When using worker nodes / slave agents be sure to set the "# of executers" on the master to 0
* Benchmark your builds and access so you know which instance size to use
  * Burstable instance could work well with smaller requirements
  * Spot instances can be great for this sort of asynchronous workload (EC2 Fleet Plugin)
* TLS can be enabled at the ELB level (and AWS Certificate Manager to provide a certificate)
* User Authentication via Jenkins user database; AD (ActiveDirectory plugin); AWS Directory Service / OpenLDAP (LDAP plugin)
* Security Groups must allow port 8080 for the management interface and SSH at least to manage the node
  * Worker nodes are connected via SSH (or RMI / JWS / custom script)
* Create AMIs for your worker nodes and your master nodes so you can easily re-deploy

## Containerizing Jenkins
* Containerization allows you to take better advantage of the ECS node resources 
* Use the Jenkins provided docker image for the master; Jenkins CI official image for docker based JNLP worker; OR CloudBees JNLP worker nodes for Java builds
* Persist data using "data volume containers" which are directories on a file system mounted to the same EC2 instance running in another container
* Run as an AWS ECS Service using the docker compose file to describe how the container will run
* Use 'Amazon ECS Plugin' to allow Jenkins Master to allow it to orchestrate starting up and tearing down workers as needed
* General Flow
  * Create a docker image
  * build it with 'docker build'
  * Tag it
  * Push it to the Amazon ECR (EC2 Container Registry) - fully managed docker container registry
  * write a docker compose file to describe service and container runtime resources
  * use compose file to start an ECS service
  * Jenkins master will also need AWS credentials to allow it to run tasks and etc in the ECS cluster
## Backups
* Either take an EBS point-in-time snapshot of your master EBS volume which can be used to launch a new volume
  * OR backup just $JENKINS_HOME to S3 using the S3 Plugin for example

## AWS Plugins
* Amazon EC2
* Amazon ECR
* Amazon SNS
* Amazon ECS
* Amazon S3
* AWS CloudFormation
* AWS CodeDeploy
* AWS CodePipeline
* AWS CodeCommit (Note that the AWS DevOps Blog offers additional insights on how to integrate AWS CodeCommit with Jenkins)
* AWS Device Farm
* AWS Elastic BeanStalk

## Popular Jenkins Plugins
* SSH Slaves - Manage workers through SSH
* JUnit - Graphical representation of your JUnit tests
* Maven Project Plugin - Build Maven projects
* Mailer - Email notifications for builds
* Monitoring - Chart server information (Resource consumption, server activity, etc.) 
* Nested View Plugin - Groups jobs into multiple levels instead of a single big list of tabs
* Build Monitor Plugin - Visual view of your builds status
* Dashboard View - Portal-like view for Jenkins
* Green Balls - Changes Hudson to use green balls instead of blue for successful builds