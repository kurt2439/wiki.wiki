# CloudFormation
* Create a template to describe the AWS resources you want, CloudFormation configures and provisions those resources for you
  * No need for individual creation and dependencies, CloudFormation handles that
  * Create or modify templates to define resources and their properties, which creates a "Stack" where you can manage a collection of resources as one "unit"
  * Use to provision the same resources in different regions
  * track changes to your environment like source revisioned code

## Templates, Stacks, Change Sets
* json or yaml
* describe multiple resources and link them together
* can make use of parameters so you can specify some values at stack creation and not hard-coded into the template (for re-usability) 
* templates are what stacks are backed by. stacks describe all the resources of the template as one unit
* "change sets" can be generated when you update an existing stack so you can see which changes will be carried out according to your new template and plan accordingly. For example, perhaps a change will cause a database instance to be delete and re-added and you need to plan for the loss of data there. 

## CloudFormation Mechanics
* CloudFormation makes API calls based on your template actions using your defined user, so you must have appropriate permissions
* While templates can be stored locally, when you run them from CloudFormation they will be uploaded to S3 automatically and saved in a bucker defined by CloudFormation according to region. If you want to control this yourself, then store the template in S3 and reference that location in the CloudFormation setup 
* If Stack formation fails, CloudFormation rolls back by deleting the resources it created

## Updating Stacks
* Modify your existing template 
* Generate a Change Set by specifying the stack you want to update and pointing it to the new file OR change some parameters in the current Stack
* View and then Execute your Change Set

## Deleting a Stack
* This will remove all resources in a stack 
* If there are lacking permissions on any of the resources then they will remain until you clean them up
* If you want to keep some resources around you can use a deletion policy

## CloudFormation in the Console and IAM Policies
* Additional IAM policies are required in the console for things like creating a S3 bucket and uploading, and getting drop down lists for parameters (like all the Keys in the account, subnets, security groups, etc) 
* Resource level permissions (only to stack resources?) in CloudFormation policies are possible so you could Deny DeleteStack Permissions to a specific stack in a specific region, for example
* You can further apply 'conditions' such as dates when the policies are valid and only against specific template URL
* Don't use named IAM resources in stacks you intend to re-use; since IAM users are global if you remove a user from one stack, it might have unintended consequences on another where that IAM resource is still needed
* When your template is parsed by CloudFormation, any IAM resources that are created must be acknowledged since you could be creating new resources with full permissions. You should review these resources to make sure they are as limited as possible
* Use IAM Role to associate instances with temporary security credentials for your applications, not long term credentials like with IAM users
### STS and IAM roles/users with CloudFormation
* Temporary Access can be granted using Amazon STS (Simple Token Service) to use a federated identity (AD/LDAP) or Single Sign-On to get temporary access to a resource from a IAM role or user
  * Tokens have a limited lifetime they are valid
  * Useful when you want to grand temporary access to someone and don't want to manage their identity with an IAM User
  * In context of CloudFormation, these temporary security token needs to work with whatever service/resource you are trying to manipulate

### CloudFormation with IAM Service Role
* By default, CloudFormation runs with the IAM user that is executing it
  * Can change this using a IAM service role that has more limited or escalated permissions
  * Stacks are bound to a specific IAM service role in this case

## CloudTrail with CloudFormation
* Fully supported for all API, Console, CLI calls in CloudFormation
* Saved to a log file in a bucket in S3 which is by default server side encrypted (SSE) and persists forever
  * Can be managed with S3 lifecycle rules

## Endpoints
* To provide lower latency, regional endpoints for CLI/API commands are supported
* Also supports VPC endpoints which allow you to connect to a service in another VPC without NAT, VPN, Internet or Direct Connect.

# Templating Specifics
* A Stack template file defines the resources that CloudFormation provisions and configures
* A template configuration file specifies template parameter files, a stack policy, or both
  * This makes it easier to specify values for production and test
  * Restrict access to these files if they have sensitive information in them
* 'Resources' declaration: 'AWS::ProductIdentifier::ResourceType'
  * 'Properties' and subproperties attribute help further define a resource where not only default values are enough
  * These properties are often just strings but can be references or map to lists
  * Logical Name given to resource and CloudFormation generates a physical name based on the logical name, stack and a unique ID
  * 'Refs' or references can refer to other resources logical names or other identifiers within the template
  * You can also use literal string names of pre-existing AWS resources. These must already exist or CloudFormation will fail
  * You can also refer to a 'Parameter' like ' AWS::EC2::KeyPair::KeyName' which will allow you to specify in the template which key pair in your account you would like to use (and thus make the template more portable). In the CloudFormation wizard it will present a drop down list 
  * You may need to reference a dynamic attribute of a resource in your template. You can use Fn::GetAtt to get a specific attribute of a resource in that case
    * Fn::GetAtt takes two parameters; the logical name and the attribute to retrieve 
  * Parameters can include a default value. If you don't provide one, it will need to be supplied at runtime
  * You should also include some sort of value verification in your template -- for instance using a regex (AllowedPattern) to define the allowed string, or using a minimum and maximum value for a number value
  * You can keep parameter values from being displayed in the console or logs using the "NoEcho" attribute for hiding sensitive values
  * 'Mappings' allow you to create a "case" function where different inputs can enable a list of different values
    * For instance you can use the "Pseudo Parameter" AWS::Region to reference the region your stack is in and then use that input to refer to a list of AMI options to choose from (using Fn::FindInMap)
    * Fn::Join can help you create complex strings by concatenating lookup values with literal strings
  * 'Outputs' allow you to make attributes generated during stack creation available after the resources are deployed (like perhaps load balancer IP which you might need to set to some DNS name)
    * Here again you can make use of Fn::Join to concatenate attributes and strings
  * There are other optional but potentially important features like deletion policies, DependsOn attribute, and the ability to nest Stacks within Stacks

## Initial Linux Config via CloudFormation
* CloudInit scripts can be used to run some commands to install packages, enable and start services and deploy files via the "AWS::CloudFormation::Init" metadata of the EC2 instance and installation of the bootstrap cloud init scripts in the Properties/UserData of the EC2 Instance
* Resources deployed in this manner are not re-run during a Stack Update. The cfh-hup daemon runs every 15 mins by default. So new application updates done in this manner may not roll out together, or may all happen at the same time and cause downtime
  * In this case, us a rolling update in your auto scaling group

## More about updates
* If you are updating a mutable property in your Stack, then CloudFormation will try to use the Modify or Update API calls. 
 * EBS backed EC2 instances can switch instance sizes by stopping and restarting IF the architecture stays the same since the AMI will not change
  * The instance ID will be preserved but the public IP address will change 
* If an immutable property of a resource is changed, CloudFormation must replace the resource. 
  * So if you change the architecture type of a EC2 instance, it will refer to a different AMI, and this AMI immutable property will mean the instance must be re-launched
  * CloudFormation will spin up the new EC2 instance, point all the resources to it, and then delete the old EC2 (known as UPDATE_CLEANUP) in a single instance scenario
  * Auto Scaling Groups work a bit differently here -- the EC2 instance will only be updated when a new one is launched. Currently running EC2 instances will not be updated, unless you use an UpdatePolicy

## Best Practices / Other Features to be aware of
* Organize your Stacks by lifecycle and ownership. Different teams can make changes to their own areas of expertise without having to make changes to one giant stack
  * Multi-Layer Architecture: Horizontal groups of stacks that depend on services below them
  * Service Oriented Architecture: service with clearly defined purpose and self contained unit of functionality 
* Use Cross Stack References to export shared resources. Don't hard code values or use parameters that need to be filled in
  * Use the Fn::ImportValue function to refer to other stacks resources
* Control access with IAM...Either via IAM users or have the stack run as IAM service role and perhaps grant users access to the stack
* Be sure the resources you are launching with CloudFormation will not go over any of the AWS limits...
* Re-use templates! You can use parameters, mappings and conditions to make them more versatile 
* Use Nested Stacks: stacks that create other stacks by referencing other templates within your template (AWS::CloudFormation::Stack provides this)
  * Create template for load balancer setup, reference that in all your templates. When you update the load balancer template, all other templates will get updates WHEN you do a Stack Update
* Don't embed credentials into your templates. Use input values and the "NoEcho" property
* Use AWS Specific Parameter Types like AWS::EC2::KeyPair::KeyName which will validate your parameter and also provide a drop down list in the console
* Use parameter constraints
* Validate templates using CloudFormation before using them
* Manage resources via CloudFormation Stacks NOT making changes to individual resources
* Create Change Sets before applying changes so you are aware of what will change
* Use Stack Policies on critical resources to control the type of changes allowed
* Enable CloudTrail 
* Use revision control
* Update your AMIs frequently to get latest security updates

## Building a Continuous Delivery process with AWS CodePipline
* Pipelines are split into stages to organize actions
  * Each stage has at least one task
  * Tasks perform some action with your artifacts (input to the pipeline)
  * CodePipeline must complete all actions in a stage before processing the next stage, or processing new artifacts (inputs)
* CodePipeline requires you to keep your source artifacts in a repository like S3, Amazon CodeCommit or Github
  * When your source artifacts are kept in an S3 bucker, they must be zipped together!
  * In S3 you also need to have versioning enabled
* "Source" can/will trigger a re-start of your pipeline when it is updated
* Artifacts can be specified as "output" to stages and given a name so that other stages can refer to them
* Pipelines can also run a IAM service account
* Simple Notification Service (SNS) can be used to send an e-mail or notify a user/process that a manual action needs to be taken in CodePipeline (Approval) before continuing with more steps
* Amazon CodePipeline with CloudFormation requires you to use a 'Deploy' and specify CloudFormation as the provider then specify which action CloudFormation should take and some settings for the action
  * CloudFormation Deploy Actions: Create or replace a change set; Create or update a stack; Delete a stack; Execute a change stack; Replace a failed stack
  * Other properties must also be set for various actions and in various cases. Review the guide on this
* CloudFormation Artifacts
  * CodePipeline performs actions on artifacts
  * CloudFormation can have the following artifacts: Stack template file; template configuration file
  * When using S3 as source, they must be zipped together
  * GitHub and AWS CodeCommit do not require this
* Overriding template parameters
  * You can use dynamic values that are unknown before the start of the Pipeline with available functions
  * Fn::GetArtifactAtt - get attributes from an input artifact like a S3 bucket name
  * Fn::GetParam - get attributes from output from a previous stage in codepipeline. Output can be added to the zip file on s3 and retrieved by later stages 
