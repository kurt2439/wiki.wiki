# DDoS
* Based on https://d0.awsstatic.com/whitepapers/Security/DDoS_White_Paper.pdf
* DDos attacks most common at infrastructure layer (3, 4: Network, transport) and application layer (6, 7: Presentation, Application)
* Infrastructure Layer Attacks
  * UDP reflection: spoof the source of a UDP request than sends larger payload to the spoofed destination address.
    * Amplification factor varies on types of protocol used
  * SYN Floods: exhaust system resources by leaving connections in half open state (client never ACKs the SYN/ACK from server)
  * Both UDP reflection and SYN Floods have clear signatures of the attack
  * Need a lot of bandwidth/resources to effectively mitigate
* Application Layer Attacks
  * Target a specific function of application to overload the resources
  * HTTP Floods
    * Send HTTP requests that appear to be from a real user. Some more advanced emulate user activity. Hard to mitigate with rate-limits sometimes, especially when few requests can generate a lot of network traffic
  * Cache-busting attacks
    * Type of HTTP Flood which using query variation to circumvent CDNs and force an origin hit
  * Wordpress XML-RPC Floods AKA Wordpress pingback flood
    * Misuse WP XML-RPC API to cause sites doing pingback of a link to attack the originator of the pingback notification. Should have "Wordpress" in the "User-Agent" header.
  * DNS Query Flood
    * Randomize subdomain in lookups from DNS resolver, 
  * SSL Negotiation Process
    * Encryption is computationally expensive. Send junk data during handshake or complete ssl handshake but continuously request re-negotiation. 

## Mitigation
* AWS is DDoS-resilient by design and supported by systems that automatically detect DDos and filter excess traffic 
  * But you need to architect your application to take advantage of these systems
* AWS Edge Protection:
  * CloudFront with AWS WAF
  * API Gateway
  * Route53
* AWS Region Protection:
  * ELB
  * Auto-Scaling EC2
  * VPC
* Web Application Mitigation
  * Users -> Route53 -> WAF OR API Gateway -> CloudFront -> ELB -> Auto-Scaling EC2
## Infrastructure Layer Defense
* Traditionally over-provision capacity, DDoS mitigation systems, scrubbing traffic
* AWS allows you to scale and absorb larger volumes of traffic with capital intensive investments or complexity

* Instance Size:
  * Scale UP or OUT to absorb more traffic.
  * 10Gbps interfaces and Enhanced Networking: higher I/O and lower CPU utilization to deal with larger packet volume to an individual instance
* Choice of Region:
  * Internet connections and peering relationships that allow optimal latency and throughput
  * DDoS resiliency: Many regions close to large exchanges where international carriers and large peers connect. Helps end users reach your application during heavy heavy volumes of traffic since most attacks are international in origin.
* Load Balancers:
  * Distribute traffic over multiple backend instances
  * Only accepts well formed TCP conns: so protects against SYN Floors and UDP Reflection. ELB scales to absorb these attacks but you are not billed for it
* Edge Locations:
  * Many and diverse edge locations optimize latency and throughput to end users, absorb DDoS, isolate faults while minimizing availability impact.
  * CloudFront and Route53 ensure responses come from closest edge location
  * CloudFront at the Edge:
    * Deliver entire website: static, streaming, dynamic, and interactive content
    * Persistent TCP and variable TTL accelerate delivery of content even if it cannot be cached at the edge location (protect web app even without static content)
    * Only accepts well-formed TCP connections
    * Attacks limited to location close to source
    * Protect an origin on AWS or elsewhere
  * DNS at the Edge:
    * Highly available and scalable
    * Traffic flow, latency based routing, Geo DNS, health checks, monitoring (optimize for latency, health and other considerations)
    * Shuffle sharding: each nameservers in your "Delegation set" mapped to a unique set of edge locations and Internet paths (greater fault tolerance and minimized overlap between customers)
    * Re-usable delegation sets allow you to reuse the same assigned name servers for multiple zones (makes mitigation simpler)
    * Anycast striping: each DNS request served by most optimal location (spread load, reduce DNS latency)
    * Detect anomalies in source and volume of DNS requests
    * prioritize requests from known good requesters. 

## Application Layer Defense
* Detect and Filter malicious web requests
  * Use a WAF to protect against attempts to exploit a vulnerability in an application: SQL injection, CrossSite request forgery
  * Detect and mitigate web layer DDoS attacks with WAF
  * CloudFront automatically close connections from slow-read / slow-writing attacks (slowloris)
  * CloudFront Geo restriction to prevent users from certain locations from accessing app
  * HTTP Floods or Wordpress pingback defense enabled by defining your own web ACLs in WAF
    * Block by source IP (and associated IPs), URI, query string, HTTP method, Headers keys
  * View sample of requests sent to WAF from CloudFront to help analyze rules that might be needed
    * Many requests with random query string: disable query string forwarding in CloudFront (protect against cache-busting attacks)
  * Rate-based blacklisting using a Lambda function
* Scale to Absorb:
  * CloudWatch alarms initiate auto-scaling
  * CloudFront or ELB SSL Handling removes your instances from being attackedd by SSL negotiation attacks

## Attack Surface Reduction
* Limit the opportunities for attacker to access your application.
  * Do not make services not needed available on the internet
  * Drop unused protocols
* Obfuscate Resources
  * Use Network ACLS and Security Groups to allow only access needed (Allow only certain TCP ports to ELB, and allow only ELB to access EC2 instances via Security Groups)
    * Security Groups deny everything by default unless you allow access (operational at the instance level)
    * Network ACLs provide allow and deny rules to limit access by CIDR, protocols, or destination ports (operational at the VPC level)
  * Protect your Origin
    * Use Lambda function to update Security Group to allow traffic only from CloudFront (ensure CloudFront and WAF cannot be bypassed)
    * Edge-to-Origin request headers allow you to add or override the value of existing request headers from CloudFront
    * X-Shared-Secret header to validate requests made to app where from CloudFront (http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/forward-custom-headers.html)
  * Protect API Endpoints
    * Use Amazon API Gateway, a fully managed gateway service, so you don't have to expose public facing APIs to to DDoS attacks
    * Integrated with CloudFront so you get all the CloudFront protections for free
    * Protect backend with burst-rate limits for each method in your REST-API

## Operation Best Practices
* Visibility: increase this by monitoring key metrics with CloudWatch, collect and monitor log files, set alarms, automatically react to changes in AWS environment. 
  * HTTP Floods may increase EC2 Cpu and network utlization metrics, as well as other metrics you can monitor relating to queue length and failures rates on the ELB or CloudFront (then scale out/up or block malicious traffic in WAF)
  * FLowLogs can help you monitor for network anomalies and DDoS attack vectors (then block in Network ACL)
* Support: have a plan in place to help you deal with DDoS events. Amazon has support plans that can help...
  