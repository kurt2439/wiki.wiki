# Amazon Elasticsearh Service (ES)
* With managed ES service, AWS reduces the effort required to setup and configure a search domain by creating and managing a multi-node elasticsearch cluster in an automated fashion, replacing failed nodes as needed.
  * Domain: Searchable interface for Amazon ES
  * Cluster: collection of managed compute nodes needed to power them
* Easily scale your cluster with a single API call
* Choose from different instance types and storage options including SSD-backed EBS volume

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



