# RedHat OpenShift Training
* Easily turn source code into container images with 'source-to-image' capabilities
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

## Networking
* SDN enables network spanning
  * "real network" where machines (on premise, AWS, etc)
  * "VxLAN Overlay" network enabled by OpenvSwitch enables communication between nodes
* SkyDNS to resolve internal application resources: <service>.<project>.svc.cluster.local
* Getting traffic into the container
  * OpenShift Router (HA Proxy in a container) built in to platform. F5 BIG IP has some integration but not necessarily recommended at the moment due to complexity
* VNID plugin: Virtual Network ID, like a VLAN
  * Pods from different projects cant talk to pods from other projects in "multi-tenant" profile
  * Standard is "subnet" profile which puts everything in the same VNID 0 (VLAN 0)
  * Separate projects can talk to each other via default namespace or a merged namespace (scenario usage?)

## Monitoring
* cAdvisor is the metric collector per container (collectd-like)
* Heapster does metric aggregation (reimann-like)
* Hawkular takes data from Heapster and stores in Cassandra (influxdb-like)
* ELK stack using fluentd to collect logs/data
  * User and Ops ELK stacks for different split of data
* "Scanning Containers" provided by partners which will look for outdated and vulnerable software
* "CloudForms" is the dashboard view of metrics over OpenShift infrastructure

## Development Cycle
* Developers commit code to git, this triggers new container builds, triggers webhook to tell developers they need to approve next step in build process, test deployment done using new container image; tells developers via webhook; approve new test step; new build into production; different deploy scenarios execute
* blog.openshift.com things to look into
  * pipelines with jenkins blog post
  * cloudbees jenkins enterprise devops

* CLI provides more features than the console
  * advanced application management
  * inclusion in automated provisioning scripts
```
oc login <uri>
oc get all # all resources in a project
oc get bc # just get the buildconfigs for the project
oc status
oc describe svc/mysql # use this to describe any resource
oc describe node <node_name_or_id>
```
  * oc <action> <resource_type> <resource_name_or_id>
```
oc create -f <file> # start a resource
```

* Source Images
  * Number of built in templates for building images that support common programming language requirements
    * PHP (CakePHP), Perl (Dancer), Python (Django), etc
  * Uses Source to Image (S2I) to support this template creation for different programming language code

* Applications
  * Each project can have different apps, manage them separately 
  * use 'oc new-app'
  * Will try to create a buildconfig if you already have a docker file (but only works with simple files), or it will attempt to build the image based on application source image

# Application Development
* Port forwarding to get direct access to a port in a pod
```
oc port-forward -p pod_name-p <appName> localPort:8787
```

* OpenShift Logs on Master and Nodes
  * Debug level available in /etc/sysconfig
  * Logs/Services different on master and node. Master in HA mode will have additional services
```
journalctl -f -u atomic-openshift-node
```
  * Logging from specific pods from stdout && stderr
```
oc get pods
oc logs -f <pod_id>

oc get builds
oc logs -f <build>
```

# Continuous Integration 
* CI Features
  * Verifies build integrity: check if source code can be pulled; build process including compiling packaging and configuring software
  * Validate test results: run tests created by developers in prod like env; verify source code not broken as side effect from commit
  * Check integration among multiple systems: uses integration tests to validate systems integration used by software
  * Identifies problems: alert affected teams to fix problems

# Ops
* Containers are launched with a random uid. When attempting to import docker files that reference root, this won't work

# OpenShift Administration
* Make changes to environment configs via ansible 
  * Basic cluster definitions in /etc type yaml configs; much else about cluster state in etcd shared db across nodes
* Resource Pruning allows you to remove old artifacts from clogging up your disk space
  * Prune failed builds, old images, etc
  * Uses 'oadm prune'

# Security
* Auth layer: udentifies user associated with requests to OSE API
  * Uses info to determine whether allowed to process request
* API Auth with Oath token via header
* Authorization: rules (verbs like 'create' 'set' 'get') are grouped into roles, where user and groups are bound with the rules. 
  * User logs in -> bindings find applicable roles -> roles define applicable rules
* view the cluster policies 'oc describe clusterPolicy' 
* view cluster policy bindings: 'oc describe clusterPolicyBindings'
* Local policies are mapped to a specific project. They can reference cluster roles 
* Rule chain
  * cluster roles checked
  * local roles checked
  * deny by default

* Security Context Contraints
  * authorization policies define what a user can do, SCC's control what pods can do:
    * what pod can perform
    * what pod can access
  * Allow admins to control
    * running privileges containers
    * capabilities container can request to be added
    * use of host directories as volumes
    * selinux contexts
    * container UIDs
  * 'privileged' SCC: allows privileged pods; lets host directories be mounted as volumes, lets pod run as any user; lets pod run with an MCS label
  * 'restricted' SCC: preallocated MCS label; pod to run as user in preallocated range of UIDs; no host directories can be mounted as volumes, pods cannot be run as privileged
  * Cluster admins, nodes, build controller have access to use privileged SCC; others only restricted