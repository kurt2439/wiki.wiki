## Virtual Private Cloud - VPC
Virtual data center in the cloud.

logically isolated section of AWS Cloud where you can launch AWS resources in network where you define. You have complete control over environment including ip address range, subnets and route tables and gateways. 

Hardware VPN between AWS and data center.

* Launch instances in subnet of your choice
* Assign custom IP address ranges in each subnet
* Configure route tables between subnets
* Internet gateways and attach them to subnet or not
* Better security controller over AWS resources
* Instance security groups
* Subnet network access control list

Default VPC is user friendly with immediate deploy capability. All subnets in default VPC have an internet gateway attached. Each EC2 instance has both a public and private IP address.

VPC Peering: connect VPCs to each other via direct network route using private IP addresses. Instances behave as if on the same private network. Can peer with other AWS accounts as well as VPC in the same account. Peering always done in a star configuration: 1 central VPC that peers with 4 others. No transitive peering so connected VPCs can only talk to the central VPC, not to other connected VPCs to the central one. You would need another direct VPC. 

## Building Custom VPC
Tenancy defined whether you want to use shared hardware or dedicated (more expensive and overrides later choices to use shared hardware).
* Automatically creates a route table
* Subnets always mapped to only 1 availability zone (cannot be stretched). Security Groups can be though!
* Make a new Internet Gateway and map it to your VPC
* Can only have 1 internet gateway per VPC
* Create a new route table for your new internet gateway
* Add a route with destination 0.0.0.0/0 and target your internet gateway to allow for internet accessibility 
* Associate any subnet you want to have internet accessibility to your route table. Put publicly accessible hosts in this subnet or private in non-associated subnets. 

## Network Address Translation 
* Create new Security Group
* Allows type HTTP and HTTPS with source 10.0.2.0/24. This will allow our NAT instance to communicate with our private subnet instances.
* Create new EC2 instance. Choose Community AMIs and type in "nat". When choosing isntance size, be aware the limitations on network throughput for the instance type. Place in the public subnet (always need public IP or elastic IP / elastic load balancer as well, not just be in the public subnet). Put in the Security Group above so it can communicate with private subnet.
* Go to NAT Instance and select and go to Actions -> Networking -> **Disable Source/Destination Check** so it can forward traffic for IPs that are not its own!
* Add another router to default route table created with VPC with target being the NAT VM and destination being 0.0.0.0/0

## Network Access Control List
Sits between VPC and route tables to further define network access. Each subnet must be related to an ACL. Encompass all Security Groups under the subnets associated. Rules numbers are evaluated with lowest rule number first. Amazon suggests incrementing each rule by 100 so you can insert rules between them. 

* New ACL have DENY ALL for inbound and outbound.
* But default ACL supplied with new VPC are ALLOW ALL
* Each subnet is mapped to ONE Network ACL. But each Network ACL can have multiple subnets mapped to it.
