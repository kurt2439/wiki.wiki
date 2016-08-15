# Elastic Compute Cloud
Virtual machines in AWS. Resizable compute capacity in the cloud. Reduces time requires to obtain and boot new server instances to minutes allowing you to quickly scale up and down as computing requirements change.

### Pricing Models
**On Demand:** Fixed rate by the hour with no commitment.   
**Reserved:** Reserve an instance for 1 or 3 year term and you get capacity reservation for your host. Big discount over hourly charge.
* Might keep your steady state servers ( 2 web servers ) reserved and increase with on demand during times of high load
**Spot:** Set a bid price on what you will pay by the hour. When bid price is matched, instance is spun up but if spot price is passed then your server will be shut down immediately. 
* Done by large hadoop or grid computing to do long computations when prices meet their needs 

When to use On Demand:
* Users want low cost and flexibility of AC2 without up front payment or long-term payment
* Applications with short term, spiky or unpredictable workloads that cannot be interrupted
* Applications being developed for first time on AWS

When to use Reserved:
* Steady state or predictable usage
* Applications required reserved capacity
* Users able to make upfront payments to reduce total computing costs even further

When to use Spot: 
* Applications with flexible start and end times
* Only feasible at very low compute prices
* Urgent computing needs for large amounts of additional capacity (can be cheaper than on demand)

Spot Versus Reserved: Use reserved if you need the server to stay online no matter what, use Spot for most cheap option.

If Spot terminated by Amazon then you don't pay partial hour. If you terminate it then you DO pay partial hour.

# Instance Types
D - Density  
I - IOPS  
R - RAM  
T - cheap general purpose (think T2 micro)  
M - main choice for general purpose apps  
C - computer  
G - graphics  

# EBS
Create storage volumes attached to EC2. Disk in the cloud (so can only be attached to one EC2 instance). Create file system, run database, use them anyway you would a block device. Placed in specific availability zones and automatically replicated. 

Types:
* General Purpose SSD (GP2)
  * 99.999% availability
  * Ratio of 3 IOPS per GB with up to 10,000 IOPS and ability to burst to 3000 IPS for short periods for volumes under 1Gib. So 10GB EC2 gives you 30 IOPS
* Provisioned IOPS SSD (IO1)
  *I/O intensive applications such as large relational or NoSQL databases. Use if you need more than 10,000 IOPS
* Magnetic (Standard)
  * Lowest cost per gigabyte. infrequently accessed data and applications where lowest storage cost is important. File servers probably. 

Setting up a EC2 Instance:
* Turn on Terminate Prevention so you cannot terminate an instance without shutting this option off manually.
* Delete on Termination tells AWS to delete the instance if terminated
* You can only assign a IAM role at EC2 initialization! Can change specific role document that you have assigned
* Root device volume not encrypted by default. Must be done by third party tool (linux encryption or something)
* Adding additional disks DOES allow you to encrypt
* Tag the instance for billing help
* Configuring Security Groups is like virtual firewall. Add rules you need.
* Create new keys if you need to. Set the private key to 600. Connect as ec2-user@IP. sudo su (no passwd needed)
* If you try to delete the instance it will delete your root EBS volume by default. 

## Security Groups
* Outbound allow all by default
* Inbound deny all by default
* Stateful so don't need to open outbound port specifically if you turn off outbound traffic for an incoming port that is allowed.
* Changes take effect immediately.
* Any number of EC2 instances behind security group.

## Volumes vs Snapshots
* Volumes exist on EBS: Virtual Hard Disk
* Snapshots exist on S3
 * Snapshots are point in time copies of Volumes. They are incremental so only blocks that have changed since your last snapshot are moved to S3. Initial snapshots take some time to create. 
* Snapshots of encrypted volumes are encrypted automatically
* You can restore a volume from a snapshot and you can deploy to a different EBS type. 
* You can share snapshots but only if un-encrypted. Between other AWS accounts or public for world.

* Snapshots on root devices **require that you stop the instance before taking the snapshot**! Or Amazon will do it anyways!

* This applies to RAID devices of course. You must stop I/O to device to get an application consistent snapshot.

## AMI - Amazon Machine Image
Provides info required to launch a virtual server in the cloud. Specify which AMI to use when launching an instance. 
* Template of the root volume for the instance ( OS, Apps, etc)
* Launch permissions that control which AWS accounts can use the AMI to launch instances.
* Block device mapping that specifies the volumes to attach to the instance when it is launched.

Stored in S3 like a snapshot. They are regional but you can copy the AMI to other Regions.

Create a snapshot of a root device. Then in snapshots, select the snapshot and choose Create Image. 

Under AMIs -> Select AMI and Choose Image Properties to set permissions on AMI. 

## AMI Types
* EBS vs Instance store
* EBS is durable, Instance store is ephemeral 
* You can only attach additional Instance store volumes at instance creation.
* EBS Volumes Root device is initialized from Amazon EBS snapshot
* Instance Store Volumes root device is created from a template in Amazon S3 (so sometimes slower).
* Instance Store instanced cannot be stopped. If the underlying host fails, you lose your data. But you can reboot!!
* With EBS volumes you can tell AWS to keep the root volume if you terminate your instance. 

## Elastic Load Balancing
* Define Health Check to determine if load balanced instance is in service or out of service
* Healthy Threshold - how many times it must pass consecutively to be brought back online
* Unhealthy threshold - how many times it must fail to be taken out
* Never given static IP address. Always uses their own DNS name.

## Cloud Watch
* Default monitoring is at 5 minute frequency. Detailed monitoring monitors every 1 minute but incurs extra cost
* Create a CloudWatch Dashboard in order to add new graphs. 
* Memory is not available as a widget!

* CloudWatch Events can trigger other services to perform some action based on other events

* CloudWatch Logs send logs from application logs or system logs in an instance to CloudWatch. Aggregate, monitor and store. 

* CloudWatch Alarms
 * Setup metrics to monitor for then alert with notifications AND/OR take an action
 * If an instance has had low CPU utilization for one day, terminate it. 

## AWS CLI
* Use `aws` on the command line (amazon AMI instances have by default)
* You will have to create a user and use their credentials (secret key and ID) if you did not provision a IAM Role for the EC2 device to have access to the specific service. You would have also needed to give that specific user the correct IAM Role for the specific service access level. 
  * These credentials can be entered on the command line with `aws configure` and are stored in `~/.aws/credentials`
* Better way is to use IAM Roles for the EC2 Instance! But you MUST DO THIS AT INSTANCE CREATION.
* It is more secure because you just have to kill the instance if it is compromised, don't have to reset all the access key and secret access key credentials.
* Roles are Universal! You can use them in ANY Region. 

## Bootstrap Scripts
Use BASH to script your startup stuff!

Use the Advanced section when you launch a new instance.

    #!/bin/bash
    yum update -y
    yum install httpd -y
    aws s3 cp s3://chasecomputerswebsitebucket/index.html /var/www/html/
    service httpd start
    chkconfig httpd on

Remember to select an IAM Role with the correct permissions if you want to access another amazon service like S3!

## Instance Metadata
Things like public IP, hostname, etc are stored within the metadata of the instance.

    curl http://169.254.169.254/latest/meta-data/
    curl http://169.254.169.254/latest/meta-data/public-ipv4

You could for example take this information and write it to an S3 bucket and then have a lambda action triggered by the presence of that new file which updates Route53 or something. 

## Launch Configurations and Auto Scaling Groups
You must create a launch configuration first! Basically a configuration file to create a new AMI, use bootstrap scripts, etc.

When creating the auto scaling group, make sure to add multiple availability zones so that it will spread the instances evenly throughout them, otherwise you are not getting the redundancy you probably want. 

Make sure to add the name of the Elastic Load Balancer you want to add the hosts to!

The hosts can be publicly accessible or not!

Enable Receive Traffic from Elastic Load Balancer and choose type Elastic Load Balancer (not sure what the EC2 load balancer type is)

You can also create alarms which tell the group when to scale up or down, as well as send notifications to an e-mail group when certain events happen. 

## Auto Scaling Group

If more than the minimum number of instances are online, it will create new ones!

When deleted, they will delete the associated isntanced!

## EC2 Placement Groups
Logical grouping of instances within single availability zones. Allows applications to participate in a low-latency, 10Gbps network. Recommended for applications that benefit from low network latency, high network throughput, or both

Primarily for **very lower network latency, high network throughput**. Cassandra, grid computing usage applications?

* Cannot span multiple availability zones. 
* Name for placement group must be unique with your AWS account
* Only certain instances can be launched in a placement group (Compute Optimized, GPU, Memory Optimized, Storage Optimized)
* AWS recommended homogenous instanced within placement groups
* You can't merge placement groups
* You can't move existing instance into a placement group. You could create AMI and then launch that AMI into a placement group.

## Elastic File System - EFS
File storage for EC2 instances. Easy to use and provides simple interface that allows you to create and configure file systems quickly and easily. Storage is elastic, growing and shrinking automatically as you add and remove files.

* Allows you to mount EFS to two instances at the same time
* Support NFSv4 protocol
* Only pay for used storage (no pre-provisioning)
* Can scale up to Petabytes
* Supports thousands of concurrent NFS connections
* Data stored across multiple Availability Zones within a region
* Durability currently not specified? 
* Block based storage
* Read and Write consistency

Make sure instances you want to use EFS are in the same Security Group (can be in multiple security groups) as the EFS Volume.

Click on the EFS Volume and Click on "Mount Instructions". The Amazon AMI has all the NFS packages installed so you just need the mount command. 

Use as a central repository to serve your code. 

## Lambda
Compute service that runs your code in response to events. Manages underlying compute resources for you.

Automatically run code in response to modification of objects in S3 buckets, messages arriving in Kinesis streams or table updates in DynamoDB, AWS API call logs created by AWS CloudTrail, and other custom events. 

Runs on highly availably infrastructure and performs all administration of resources including server and OS maintenance, capacity provisioning and scaling, code and security patch deployment, code monitoring and logging.

* New abstraction layer above all levels of infrastructure
* Supports Javasscript
* 99.99% availability for service and functions it operates
* First 1 million requests are free, $0.20 per 1 million requests after that. Also billed on duration rounded up to nearly 100 ms. Depend on amount of memory allocated to function. Charged $0.00001667 for every GB-second used.