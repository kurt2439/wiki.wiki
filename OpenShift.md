# RedHat OpenShift Training
* EaSILY TURN SOURCE CODE INTO APPS WITH SOURCE-TO-IMAGE capabilities
* Enterprise version of Kubernetes
* Can run on any Paas: AWS, Google Cloud, Vmware, etc
* Provides "application services" ready to deploy
* .NET Supported...

## Architecture
* Master: API/Auth, Datastore, Scheduler, Management/Replication  
* Nodes: Pod (one or more containers that containers that share namespaces)
* Routing Layer (HA Proxy)
* Persistent Storage: ceph, nfs share, etc
* Registry: All images that have been built on platform (image built merge of source code and base image [?])
* Service Layer: Physical, Virtual, Private Cloud, Public CLoud
* Management Tools: 'oc'
* Developer Tools: SCM (git), CI/CD