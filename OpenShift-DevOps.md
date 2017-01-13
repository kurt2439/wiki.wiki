# OpenShift DevOps
* Resources
  * S2I Community Examples: https://github.com/openshift-s2i/

# Running a OpenShift Test Cluster (Ephemeral Storage Only)
```
oc cluster up
```
  * Login as admin
```
oc login -u system:admin
```
  * Get all resources in your environment, including their current and last status
```
oc get all
```
  * Create a New Application using built in Source-to-Image images. 
    * This tries to auto-detect the runtime language in the SOURCE_FILE_LOCATION (probably a GIT repository) and use the correct S2I image to deploy the source code into the right runtime environment.
```
oc new-app <SOURCE_FILE_LOCATION>
````
  * Create a new application based on a template
```
oc new-app --template=cakephp-mysql-example -p 'SOME_VAR=some_value'
```
  * By viewing the different resource definitions in this template you can see how your new-app will be deployed based on the template (in the below example we specify the namespace that the template resides in)
```
oc edit templates cakephp-mysql-example -n openshift
```
  * Once an application is deployed into your project there are a number of commands you can use to view the status of your resources
    * To get an overview of your build status [add verbosity]
```
oc status [-v]
```
    * To see the status of all the resources that have been deployed or are being deployed
```
oc get all
```
    * Or to see just particular resources:
```
oc get pods
```
    * If you need more detailed information about the current status of a resource you can use describe
```
oc describe pods <pod name from above>
```
  * Jenkins Build Pipelines can be created using the Jenkins Pipeline Plugin for OpenShift. When you spin up the jenkins-ephemeral template included with OpenShift then it includes a clear example
```
oc new-app jenkins-ephemeral
```
  * You can go beyond this by defining a pipeline file and then defining a CI/CD pipeline of (perhaps first running unit tests in your build, verifying unit tests,) building a new image based on source code, verifying the build, tagging the build in your test environment, deploying the new build image, then perhaps integrating with your test suite, before tagging the image in pre-prod, and moving on. 