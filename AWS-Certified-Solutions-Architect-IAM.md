# IAM
Identity Access Management  
Manage users and their level of access  
Centralized controller of AWS account
Shared access  
Ganular Permissions  
Identity Federation (incl AD, Facebook, Linkedin, etc)  
Multifactor Auth  
Temporary Access for users/devices where necessary  
Setup and manage pass policy  
Integrate with many other AWS services  
Supports PCI/DSS Compliance

Roles are super important in AWS for providing access to different resources.  
Policies are documents that define one or more permissions. Applied to users, groups, and roles.  

*IAM is Universal. NOT Region Specific. Shared throughout the world on all regions.  
*You can customize the AWS sign-in link with a unique alias.  
*Google Authenticator works well for two factor auth for root account  
*Use Access Key ID and Secret Access Key for interacting by command line or SDKs or APIs but not for logging into AWS. You only see these once so download them or else you have to re-create them.  
*By **default users have no permissions**! You have to apply any you want.  
  *Give permissions using policies which are JSON (javascript object notation, key value pair) documents that describe what is allowed.
*Number of steps to complete initially in IAM to be "safe"  
*Roles allows resources to access other resources in AWS without storing passwords and etc. "AmazonS3FullAccess" role.