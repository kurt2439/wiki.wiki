# Docker on AWS - Containers in the cloud
* AWS is a natural compliment to Linux containers because of the wise range of scalable infrastructure services upon which containers can be deployed
  * Elastic Beanstalk provides integrated support for Docker containers
  * EC2 Container Service (ECS) designed from the ground up to manage Docker containers at scale
    * Cluster management
    * support for multiple container schedulers
    * Facilitate large-scale deployments of containers across managed clusters of EC2 isntanes

## Intro
* Containers help solve challenge of compatibility restrictions -- applications tied to a predetermined environment
  * Migrations from bare metal to VM, or VM to cloud made easier due to common interface

* Docker has increased interest in Linux Containers
  * open source project that leverages several resource isolation features of the linux kernel to sandbox an application/dependencies/interfaces into an atomic unit called a container
    * runs on any host system with appropriate kernel components
    * multiple containers run on a single host OS without a hypervisor but still being isolated
    * Consistency, Flexibility, Portability
  * facilitates isolation of application by packaging app into a movable image that ensures consistent runtime env
    * dependencies
    * config files
    * interfaces
  * Several usage level features make this possible
    * CLI
    * provision containers declaratively or interactively 
    * repository to host container images

## Benefits
* Speed
  * both in performance characteristics and application lifecycle and deployment benefits
  * performance:   
    * full process isolation using kernel namespaces and cgroups (no virtualization stack or hypervisor needed)
    * processes share kernel of underlying host OS and are unaware of their silo 
  * Application lifecycle:
    * containers can be created very quickly, less than a second, rapid iterations of your application
    * also promotes modularization of apps which reduce shared resources between application components
    * easily move container from developer machine to a test service and link the container at build time to other containers required to run the app stack

* Consistency:
  * ability to relocate entire development environments by moving a container between systems provides predictable results
    * container encapsulates exact versions of necessary libraries and packages minimized bugs due to dependencies 
  * "disposable system" approach where patching is less preferable than building new containers in parallel, testing and then replacing the old containers. 
    * less drift of packages across machines
    * more consistent, predictable, stable (hopefully) applications 

* Density and Resource Efficiency 
  * Increases in efficiency and agility through the ability to abstract applications further from underlying operating systems and hardware
    * single service or application per container
      * easy to upgrade/manage due to limited scope of dependencies shared between applications
  * multiple containers on a single system that can be restricted in terms of CPU and memory use
    * understanding needed resource capacity helps increase efficiency
  * Scheduling allows changing number of containers running per host to achieve optimal utilization 
  * Copy-on-write in Docker uses pointers to share files used between multiple containers and only creates a copy of the file if changed
  * host platform agnostic and resource efficient allow increase in density of applications deployed on both VMs and physical servers

* Flexibility 
  * flexibility based on Docker containers portability, ease of deployment and small size
  * simple method to download and install Docker containers and their subsequent applications "docker pull"
  * standard interface makes containers easy to deploy wherever you like between different version of linux, laptops, clouds...container runs in any supported version of Linux with the Docker stack
  * facilitates "microservice" architecture which allows a service to be moved between hosts, isolated from failure of other adjacent services and protected from errand patches or software upgrades on the host system. 

## Containers in AWS
* Elastic Beanstalk
  * Elastic Beanstalk is a management layer for services like EC2, Relational Database Services, and Elastic Load Balancing
  * Removes the requirement of manually launching the AWS resources required to run your application
    * EB handles the details of capacity provisioning, load balancing, scaling, and application health monitoring
  * You can define and configure resources programmatically using AWS APIs, eb CLI tool, CloudFormation, or AWS Management Console
* Can also handle containerized apps and 'eb' CLI tool can be used
  * specify
    * container images to be deployed
    * CPU and memory
    * port mappings
    * container links
  * Elastic Beanstalk spins up a cluster and places containers across the cluster and sets up health monitors 
  * Works well for simple deployments but not for more granular control of containers or custom application architectures

* EC2 Container Service (ECS)