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

