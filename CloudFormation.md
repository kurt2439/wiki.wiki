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

