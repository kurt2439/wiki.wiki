# Cloud Migrations and Hybrid Solutions

# VMWare
* AWS Management Portal for vCenter enabled you to manage your AWS resources using VMware vCenter
  * Installs as a vcenter plugin within you rexisting vcenter environment
  * Enables you to migrate vmware VMs to amazon EC2 and manage AWS resource from within vcenter
  * Select OS, Region, Environment, Subnet, Instance Type, Private IP (optional), Security Group

* Uses Cases:
  * Migration to EC2
  * Reach new geographies from vcenter
  * Self service AWS portal within vcenter
  * leverage vcenter experience while getting started with AWS

# Migrating Data to Cloud with Storage Gateway
* gateway-cached volume: iscsi based block storage
* gateway-stored volume: isci based block storage
* gateway virtual tape library: iscsi based virtual tape solution

* Snapshots provide a point in time data that has been writen to your AWS storage gateway volumes. 
  * BUT only capture data that has been written to your storage volume which can exclude data that has been buffered by either the client or the OS
  * Best way to guarantee that your OS has flushed data is to shut down the machine, then snapshot, and bring back online. 
  * Go into S3 and turn that snapshot data into an EBS volume and mount to an EC2 instance


