# Amazon Elasticsearh Service (ES)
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