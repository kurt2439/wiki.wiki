# DDoS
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