# Blue/Green Deployment
* Blue Green Deployments mean shifting traffic between 2 separate (but exactly the same) environments containing different versions of your app code running at the same time. Blue is the currently running, Green is the new code
  * Allows easier rollbacks since you can always go back to the old "stable" Blue environment (no need to re-deploy old code)
  * No downtime since they servers don't need to be updated with the new code
  * Completely separate and parallel environment that minimizes risk of testing code in new production environment
  * More easily done in cloud environment since traditionally you re-provision over the same resources instead of spinning up a whole new environment
  * Harder to debug issues since in a roll-back you have removed all running instances of the new code
  * Easier to do small release batches to test with real user data: canary testing.  This limits "blast radius" and impact of new code releases that don't go as planned. Limits risk
  * Fits well into CI/CD and limits complexity of worrying about state of current environment. 
  * Not tied to the same resources. Next deployment can more accurately reflect application needs.
  * Can scale up green slowly, and scale blue back slowly as green become proven production environment.

* Define application boundary so you understand where things have changed and what needs to be deployed to make those changes live
  * Some old monolithic apps will have many interlinked components and require much more testing
  * newer containerized/microservices will have more smaller application boundaries and be much more loosely coupled with other applications and with more well defined interfaces

## AWS Tools and Services to help automate your deployments
* Route 53: Global DNS with added benefits like routing based on health checks, geography and latency
  * Classic Blue/Green deployment tool be changing DNS records. Also control short TTL
  * Change an alias record and you have the new environment. 
  * Can also use a weighted distribution of traffic to only send a small % to the green environment (this will also enable the green environment to scale up slowly to meet the production demand [both ASG and the ELB itself] and limit your blast radius if issues are encountered) 
  * Due to client dns caching, roll-backs can be slow
* Elastic Load Balancing: Aids in fault-tolerance and healh-checks. Can be linked to Auto Scaling Groups for scaling events
  * You can swap ASG which are attached to the ELB to perform the Blue/Green deploy. Using least outstanding connections the ELB will send new traffic to the new green ASG
  * Once green is scaled up, you can start scaling back Blue by terminating the instances or putting them in standby
  * ELB is already warmed up to production traffic levels in this scenario
  * Not as granular as DNS but the switches are more expedient since you can control where traffic is headed and not wait for dns cache
* Auto-Scaling Groups: create launch configurations which define scaling events up or down and monitor EC2 health. 
  * Can be linked to Elastic Load Balancer and use different versions of a Auto Scaling Group to perform Blue/Green deployment.
  * Termination policies can be set to determine which EC2 instances to remove in a scaling action
  * Can be placed in Stand-by state to enable quick rollback to previous EC2 instances
  * Only one launch configuration can be associated with a ASG so replace the launch configuration with your new environment.
  * Then scale the group up to double its size. All new instances will use the new ASG launch configuration
  * Once fully scaled, scaled back to original size. Oldest instances are deleted (or put in standby) first (unless you have an unbalanced AZ)
* Elastic Beanstalk: Supports both ASG and ELB to support Blue/Green Deployment. Can use "Swap Environment URLs" feature to enable blue/green deploy. 
  * New code will perform an in-place update which would cause downtime so instead use new code to create a new copy of environment. Then use "Swap Environment URL" feature.
* OpsWorks: chef configuration manager for application stack management that supports cloning entire stacks for blue/green deployment
  * Clone the stack and then use DNS to switch over to the new stack
  * Have to be sure that if there is a datastore in the stack that you are effectively dealing with all the concerns of keeping data synchronized (try to remove the datastore from the environment boundary if possible) 
  * Don't forget about resource pre-warming that might be necessary (new ELB)
* CloudFormation: Infra as Code that enables advanced automation of blue/green deployments by managing any of the amazon resources described already like Route53, ELB, ASG. 
* CloudWatch: monitoring to help you check app health after or during a deployment

## Schema Changes
* Schema changes present a challenge when doing code updates! If you rollback, the old version of the application needs to be able to still function with the schema changes
  * Make the schema changes before the blue/green deploy if doing additions (must be able to deal with empty values in columns)
  * Make the schema changes after the blue/green deploy if doing deletions (can blue still work at this point??)
* Need strong software lifecycle testing/QA phases to make sure your application can deal with these scenarios.

## When not to use BlueGreen Deployment Technique
* COTS (commercial off the shelf software) has its own update/upgrade process that doesn't play well
* Schema changes too complex to decouple from code changes, or sharing of datastores is not feasible 
* Application needs to be "deployment aware" using flags to enable/disable features to keep environments in sync. Creates too much risk -- the point of Blue / Green Deployment strategy is to have immutable infrastructure and don't make changes to your code once it is running (just re-deploy all together).