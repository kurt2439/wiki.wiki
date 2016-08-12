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
