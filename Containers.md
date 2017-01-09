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
  * highly scalable, high performance container management service that supports Docker containers
  * Best way to run and operate container-enabled applications with more flexibility and scale
  * Designed to allow you to run and manage containers across a number of hosts grouped into clusters
    * Easy to launch containers across multiple hosts; isolate apps and users; scale rapidly
  * Three "unique" capabilities for users wanting to run Docker containers
    * No need to install, operate, and scale your own cluster management infrastructure. API calls to launch and stop container-management infrastructure
    * Designed for use with other AWS services and includes access to many familiar features like ELB, EBS Volumes, EC2 Security Groups, IAM roles
    * Multiple ways to manage container scheduling -- supporting a wide variety of applications
* Architecture of ECS
  * Clusters are made up of containers instances, which are EC2 instances running the ECS container agent
  * ECS Container agent communicates instance and container state information to the cluster manager and dockerd (the Docker daemon)
  * Instances running the ECS container agent automatically register with the default or specified cluster
  * ECS container agent is open source and can be baked into any AMI for use with Amazon ECS
  * Auto Scaling group is automatically associated with the cluster when created in console to make sure the cluster grows in response to the needs of the container workload
  * Task Definitions define the application or service to run by defining the containers and volumes that are deployed to a host
    * Task definitions consist of 
      * one or more container definitions which specify the name and location of Docker images
      * how to allocate resources to each container
      * any links and other placement constraints 
      * volume requirements
  * Running instances of a "task definition" are called "tasks" and are the minimum unit of work in Amazon ECS
  * Tasks run by using a scheduler
    * Includes 2 built-in or write your own or integrate with third-party schedulers 

* Container-Enabled AMIs
  * AMS has a streamlined, purpose-built OS: Amazon ECS-Optimized Amazon Linux AMI
  * Includes:
    * Amazon ECS container agent (inside a docker container)
    * dockerd
    * removed a number of packages not required for containers
  * container-optimized partner AMIs expected soon...if not already

* Cluster Management
  * Extensive API that doesn't require to build and scale your own cluster and container management solutions

* Scheduling
  * Amazon EC2 Container Service is a shared state, optimistic concurrency system which provides flexible scheduling capabilities 
  * ECS Schedulers leverage cluster state information provided by the ECS API to make appropriate placement decisions
  * Two Scheduler options
    * RunTask: randomly distributes tasks across your cluster and tries to minimize the possibility that a single instance will get a disproportionate number of tasks
    * CreateService: for long-running stateless services and ensures that an appropriate number of tasks are constantly running and reschedules tasks when a task fails (underlying container instance fails for some reason). Can also make sure that tasks are registered against one or more load balancers
  * Containers can be mapped to a load balancer using a "service" 
    * service provide ELB integration to distribute incoming traffic across containers and reduce overhead of tracking which instance hosts which container 
    * services optionally provide fault-tolerance by checking status of running tasks, and if they fail, restarting them and re-associating them with their load balancer.
    * services let you deploy updates like changing the number of running tasks, or the task definition version that should be running
  * Amazon ECS allows for integration with both custom schedulers and existing third party schedulers; use relevant API calls like 'List' and 'Describe' actions about cluster state and 'StartTask' to place tasks on appropriate resources

## Containers Repositories
* repository-agnostic...use whatever repo you want...including private Docker repos including Docker Hub Enterprise running in AWS or on-premise
* some repos, like Docker Hub, support integration with Github or Bitbucket for automatic builds of containers when changes are pushed to your codebase

## Logging and Monitoring
* Monitoring EC2 instances using CloudWatch