# Application Services

## SQS Simple Queuing Service
Web service that gives you access to a message queue that can be used to store messages while waiting for a computer to process them.

Distributed queue system that enables web service applications to quickly and reliably queue messages that one component in the application generates to be consumed by another component temporary repository for messages that are awaiting processing. 

Decouple components of an application so they run independently. Helps if producer is producing work faster than the consumer or if one piece is only intermittently online. 

* Messages can contain up to 256KB of text in any formation. Billed in 64kb chunks
* Ensure delivery of each message at least once and supports multiple reads and writes to each queue
* NOT guaranteed first in, first out (FIFO) order of messages. If required you need sequencing information within the message.
* SQS API is always PULLing from the queue. Notifications never PUSHed
* Visibility Timeout Clock starts after an instance has picked up a message. Must be deleted from the queue during the visibility timeout period or else the message will stay in the queue and another instance can pull the message and try again since it assumes it has not be completed. 12 hours visibility time out by default.
* Can configure auto scaling group to spin up more instances if the queue grows beyond a certain size 
* Application must be designed so that processing a message more than once would not create any issues!
* Pricing: First 1 million SQS requests are free. $0.50 per 1 million SQS requests thereafter. Single request can have from 1 to 10 messages up to a max total payload of 256KB. Each 64KB chunk of payload is billed as 1 request so single API call with a 256KB payload will be billed as four requests. 

## Simple Workflow Service
Makes it easy to coordinate work across distributed application components. Allows you to design applications as a coordination of tasks. Tasks represent invocations of various processing steps in an application which can be performed by executable code, web service calls, human actions, and scripts. 

SQS has retention period of 14 days, SWF can be up to 1 year for a workflow execution. 

* SFW presents a task oriented API, SQS offers a message oriented API
* Ensures a task is assigned only once and is never duplicated
* Keeps track of all the tasks and events in an application

SWF Actors
* Workflow Starters -- app that can initiate a workflow.
* Deciders - Control flow of activity tasks in a workflow execution
* Activity Workers - carry out the tasks

## Simple Notification Service
web service that makes it easy to setup, operate and send notifications from the cloud. highly scalable flexible and cost-effective capability to publish messages from an application and immediately deliver them to subscribers or other applications. 

Push notifications to apple, google, fire os, windows devices. Also SMS text or e-mail, to SQS queue or to any HTTP endpoint. Can trigger Lambda functions which could then manipulate the payload and pass it along or computer resources. 

Group multiple recipients using topics. Topic is an access point for allowing recipients to dynamically subscribe for identical copies of the messages. Messages published are stored redundantly across multiple availability zones. 

* Instantaneous push based delivery (no polling)
* Simple APIs and easy integration into applications
* Flexible message delivery over multiple protocols
* Inexpensive pay as you go
* Point and click interface

SNS vs SQS
* Both Messaging Services in AWS
* SNS = PUSH (out to listeners)
* SQS = PULL (polling)

Pricing: $0.50 per 1 million SNS requests, blah blah

## Elastic Transcoder
Media converter in the cloud. Convert from original format into other formats for smartphones, tablets, pc's etc. Has presets for commonly used formats. Pay based on minutes transcoding and resolution at which you transcode