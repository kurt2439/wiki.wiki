# Amazon Elasticsearch Service (ES)
* Based on: https://d0.awsstatic.com/whitepapers/whitepaper-use-amazon-elasticsearch-to-log-and-monitor-almost-everything.pdf

![Amazon S3 Flows](https://s3.amazonaws.com/kurt2439publicimages/amazon-es-supported-flows.png)

* With managed ES service, AWS reduces the effort required to setup and configure a search domain by creating and managing a multi-node elasticsearch cluster in an automated fashion, replacing failed nodes as needed.
  * Domain: Searchable interface for Amazon ES
  * Cluster: collection of managed compute nodes needed to power them
* Easily scale your cluster with a single API call
* Choose from different instance types and storage options including SSD-backed EBS volume
* High availability using zone awareness: replicates data between two AZs

* Not a real-time system, though it can produce analytic value in a relatively short period of time given the performance of its indexing engine (default index refresh rate is 1s)
  * Elasticsearch and APM are **complimentary**

* Not the same as Application Performance Monitoring (APM) like Ruxit or New Relic which map layers of an application system and make it easy to drill into a performance problem in the context of a single application (web, app, db tier)

* Use AWS tools, settings and agents to push data into Amazon ES
  * VPC Networking logs (FlowLogs), application and system logs, AWS API Calls (CloudTrail)

* Full-text indexing and simple DSL (domain specific language) via extensible, simple and coherent API instead of traditional relational database models

* Documents supplied in JSON-like format and roughly analogous to row in a database with the following characteristics
  * unique ID
  * collection of fields (similar to a column in a db)
  * organized by type (similar to a table in a db)
* Interact with elasticsearch with a RESTful API and using PUT and GET HTTP commands to add data to the elasticsearch index (a logical collection of documents that can be split into shards)

* Domain consists of: 
  * Engine instances (nodes)
  * indexed data to search
  * snapshots of the domain
  * access policies
  * metadata

* Elasticsearch Service is composed of
  * Amazon ES Domain: managed ES cluster
  * Cluster: one or more nodes; can consist of multiple indices
  * Node: physical/virtual server; stores shards and replicas
  * Index (~database): logical collection of documents; split into shards
  * Shard: runs a lucene search engine; contains subset of documents 
  * Document: has a unique ID; is a collection of fields (~columns); is organized by type (~table)

* Conventional RDS aren't well designed to organize unstructured raw data in the same manner as Elasticsearch. 
  * Data varies from: semi-structured (web logs), to unstructured (application and system logs)
  * Elasticsearch does not require a schema for your data is and often orders of magnitude faster than a RDS when used to organize and search this type of data

* Uses Cases:
  * Consumption of Logs
  * Marketing and clickstream analytics (follow the clickstream created by their order pipeline to understand buyer behavior and make recommendations either before or after the sale)
  * Other searchable data

* Agents:
  * Logstash: transform and enrich data
  * Beats: highly performant forwarder

* Disadvantages v Commercial (Are these still true with Kibana 5.0?)
  * Kibana has no user administration model -- so full access once past a web proxy.
  * Not optimized for server/application UP/DOWN monitoring

## Setup
* See white paper for the related CLI commands, etc...
* Amazon ES runs in a Amazon controlled VPC and not in a VPC you control so you need to secure access to it and the kibana dashboards you will use!
  * Weak Security: 
    * IP address restrictions configured with EC2 Security Groups
    * HTTP basic auth configured through an nginx proxy that sites in front of the Amazon ES endpoint
  * Production Recommended: nginx with TLS to provide user administration and block all other traffic 

## Log Shipping
* It can be simpler to use CloudWatch Logs
  * Consolidate your logs
  * Eliminate logstash cluster
  * Avoid additional monitoring and administration requirements related to log management
* However it won't work if you need the more advanced transformation capabilities that logstash provides and CloudWatch Logs agent does not support

* Without ELK the log flow looks like this
  * ECS Instance with CWL agent -> Amazon CloudWatch Logs -> AWS Lambda -> Amazon ES
  * Lambda runs code to put the log data in the right format and move it into Amazon ES using its API

* CloudWatch Logs required IAM role for EC2 instance so applications running there have necessary permissions to write to the CloudWatchLogs group.
* CloudWatch agent installed via python setup.py script
  * Prompted for location of the application and system logs; datestamp format, and starting point for log upload

* Use EC2 Run command to install CloudWatch Agent across a fleet of EC2 servers or build a boot script to use with auto-scaled instanced

* To connect a CloudWatch stream to Amazon ES, follow instructions at this link: https://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/CWL_ES_Stream.html
  * Several log formatting options you should review during this process
  * Can exclude log info that is not important to you  
  * Prompted to create an AWS lambda execution role since AWS uses Lambda to integrate your CloudWatch log group to Amazon ES

## Connecting all sorts of things to AWS CloudWatch Logs and AWS ES
* **AWS API activity logs** (via AWS CloudTrail): tracks your activity in AWS and provides you with an audit trail for API activity in your AWS account
  * Identity of the API caller
  * Time of the API call
  * Source IP of the API caller
  * Request parameters 
  * response elements returned by the AWS service
* Enable CloudTrail logging in all AWS Regions! 
* Can be sent to S3 or CloudWatch Logs
* If end results is Amazon ES then it's simpler to send to CloudWatch Logs

* **Network activity logs** (VPC Flow logs): capture information about IP traffic going to and from network interfaces in your Amazon VPC
  * Stored as CloudWatch Logs

* **Application logs from AWS Lambda function**: use for code instrumentation, profiling and general troubleshooting
  * Any console output that would be deliver to standard output is deliver as CloudWatch Logs

## Using Lambda to Sends Logs into Amazon ES
* For maximum flexibility you can use AWS lambda to send logs directly to your Elasticsearch domain. T
  * Allows custom logic in your Lambda function code to perform data processing, cleanup and normalization before being sent to Amazon ES
  * Highly flexible BUT requires you to understand AWS Signature Version 4 (http://docs.aws.amazon.com/general/latest/gr/signature-version-4.html)
    * AWS "SigV4 signing" is required to issue any queries or updates against an Elasticsearch cluster. This is the process of adding authentication information to AWS requests
    * Rather than implementing your own code, it is highly recommended to adapt existing SigV4 signing code (check the auto-generated lambda function that you get when you setup CWL->Lambda->AWS ES)
    * Also a blog post here: https://blogs.aws.amazon.com/security/post/Tx3VP208IBVASUQ/How-to-Control-Access-to-Your-Amazon-Elasticsearch-Service-Domain

* This option is so flexible because so many AWS services have integrations with AWS lambda:
  * S3, Kinesis Streams, DynamoDB, SNS, SES, Cognito, CloudFormation, CWL, CLoudWatch Events, Scheduled Events (powered by CloudWatch Events), AWS Config, Echo, API Gateway...and your own application

* Event Source is the entity that publishes events, Lambda function is the custom code that processes that published events.

* Integrated AWS services provide data to your Lambda function code and then your code processes and passed on to Amazon ES cluster. 
  * For Example:
    * Log files stored on S3 sent to Amazon ES via Lambda
    * Kinesis Streams, which scale up to handle very high log data rates without any management effort on your part and with stream durability managed by AWS also, can be forwaded to Amazon ES via Lambda
  * For more info on what data is sent by integrated services see the Lambda docs here: http://docs.aws.amazon.com/lambda/latest/dg/invoking-lambda-function.html

* Use Case:
  * Many AWS powered websites store their web access logs in S3 (CloudFront, ELB, S3 static files)
  * Enable access logs for each of these services used (no extra cost except for S3 storage)
  * Process the logs in S3 via Lambda and send to Amazon ES
  * Analyze with Kibana

## Amazon Kinesis Firehouse for loading data into Amazon ES
* Transform and load your data in Amazon ES by design 
* Requires you to install the Amazon Kinesis agent on the EC2 instances you want to monitor
  * Don't need CloudWatch Logs
* Highly scalable managed service: transmit log data from hundreds or thousands of instances in a very large installation

* Criteria for consideration of Amazon Kinesis Firehouse:
  * Very high-scale log monitoring installation
  * Serverless approach to transforming and loading log data
  * Simultaneously store logs in an S3 bucket for compliance or archival purposes, while continuously transmitting to Amazon ES

* Kinesis Firehouse is directly integrated with Amazon ES
  * Source records published to Firehouse delivery stream
  * Transformed records stored in Elasticsearch cluster
  * Delivery failures stored in S3
  * Transformation failures stored in S3 (optional)
  * Source records stored in S3 (optional; for compliance/archive)

