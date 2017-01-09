# RedHat OpenShift Training
* EaSILY TURN SOURCE CODE INTO APPS WITH SOURCE-TO-IMAGE capabilities
* Enterprise version of Kubernetes
* Can run on any Paas: AWS, Google Cloud, Vmware, etc
* Provides "application services" ready to deploy
* .NET Supported...

## Architecture
* Master: 
  * API/Authentication: Manage applications from here, kubernetes controller
  * Datastore: etcd key-value datastore for persistence 
  * Scheduler: 
    * coordinates pod placement on nodes (Scheduler insures that certain state for your application is met: 3 instances for applications running == true). 
    * pod placement determined by policies: which nodes to assign to, do this if disk usage is too high, etc
    * tagging can be done here (set applications to run on specific nodes for geo-distribution, DC distribution, etc)
    * Services allow related pods to connect to each other  (entries in HA Proxy)
  * Management/Replication: 
    * manage Pod lifecycles...if a pod dies it will be restarted on a different system
* Nodes: Pod (one or more containers that containers that share namespaces) -- if two components must run on same system then they must be on the same pod
  * Pod can be attached to shared (persistent) storage for stateful services
* Routing Layer (HA Proxy)
  * external app requests to requests to pods
  * runs on separate infrastructure nodes -- HA Proxy is containerized as well
* Persistent Storage: 
  * ceph, nfs share, etc
* Registry: 
  * All images that have been built on platform (image built merge of source code and base image [?])
* Service Layer: 
  * Physical, Virtual, Private Cloud, Public CLoud
* Management Tools: 'oc'
* Developer Tools: 
  * SCM (git), CI/CD

