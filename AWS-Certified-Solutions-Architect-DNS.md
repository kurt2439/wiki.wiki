# Route53
Alias records are a new Amazon creation, most like a CNAME, that allows naked domain names to also be "aliased", i.e., chasecomputers.net

Elastic Load Balancers do not have a pre-defined IPv4 address, you have to resolve them using a DNS name -- this is why Amazon created the Alias Record essentially -- to cover the case where you use an ELB for your root domain. 

Usually you want to choose an Alias record over a CNAME since they are free and allow you to map naked domain name to an Elastic Load Balancer.

## Routing Policies
Simple: Most commonly used when you have a single resource that performs a given function for your domain. No intelligence built into the response at all

Weighted: Split your traffic based on different weights assigned. 90% to us-east-1, 10% to use-west-1. Or different ELB in the same region maybe. Rolling out new version of website and only want to send some users to the new website?

Latency: Route based on lowest network latency based on end user. Fastest response time. Create a latency resource record set for the EC2 or ELB resource in each region that hosts your website. Route53 receives a query and select the latency resource record set for the region with lowest latency and replies with that record. 

Failover: Create an active/passive setup. Primary in US-West1, secondary DR site in US-East1. Route53 will monitor health of primary site using health check. If an outage in one Region, it will failover to second Region. 

Geolocation: Choose traffic based on geographic location of users (originating request location). Send traffic from Europe to be routed to EC2 cluster with european specific application settings.

