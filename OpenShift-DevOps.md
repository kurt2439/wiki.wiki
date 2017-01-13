# OpenShift DevOps
* S2I Community Examples: https://github.com/openshift-s2i/

# Running a OpenShift Test Cluster (Ephemeral Storage Only)
    oc cluster up
* Login as admin
    
    oc login -u system:admin

## General Administration
* Get all resources in your environment, including their current and last status
    
    oc get all
* Create a New Application using built in Source-to-Image images. 
  * This tries to auto-detect the runtime language in the SOURCE_FILE_LOCATION (probably a GIT repository) and use the correct S2I image to deploy the source code into the right runtime environment.
    oc new-app <SOURCE_FILE_LOCATION>
* Create a new application based on a template
    oc new-app --template=cakephp-mysql-example -p 'SOME_VAR=some_value'
* By viewing the different resource definitions in this template you can see how your new-app will be deployed based on the template (in the below example we specify the namespace that the template resides in)
    oc edit templates cakephp-mysql-example -n openshift
* Once an application is deployed into your project there are a number of commands you can use to view the status of your resources
* To get an overview of your build status [add verbosity]
    oc status [-v]
* To see the status of all the resources that have been deployed or are being deployed
    oc get all
* Or to see just particular resources:
    oc get pods
* If you need more detailed information about the current status of a resource you can use describe
    oc describe pods <pod name from above>

## Jenkins
* Jenkins Build Pipelines can be created using the Jenkins Pipeline Plugin for OpenShift. When you spin up the jenkins-ephemeral template included with OpenShift then it includes a clear example
```
oc new-app jenkins-ephemeral
```
* You can go beyond this by defining a pipeline file and then defining a CI/CD pipeline of (perhaps first running unit tests in your build, verifying unit tests,) building a new image based on source code, verifying the build, tagging the build in your test environment, deploying the new build image, then perhaps integrating with your test suite, before tagging the image in pre-prod, and moving on. 
  * https://<openshift management IP>:8443/console/project/<project name>/browse/pipelines
  * Use this reference to develop your jenkins pipeline file: https://jenkins.io/doc/pipeline/steps/openshift-pipeline/#code-openshifttag-code-tag-openshift-image
  * Jenkins 'node' you choose will specify which node should run particular parts of the build. 'master' should be the default (or maybe you can leave it blank, I'm not sure).
  * Jenkins can be set to trigger your build pipeline via multiple triggers, for example an update to your git repo
* When working with jenkins you will need to enable the serviceaccount that it uses/creates to have necessary privileges in other projects
    oc policy add-role-to-user edit jenkins <project_namespace>
## Automating deploys
* You can create a new application, then export all of the resources to a file (based on its label), clean up the unnecessary parts (containers, status, deploymentconfig?), and then create a new template of your application. See built in template examples to see how to use variables and etc. 
    oc export all -l name=<label>

## Automating Builds 
* You can use S2I based on Docker images to create a build environment for your application, save the artifacts, and then build a runtime image with your artifacts (and none of the build components), to deploy in production 
* https://github.com/openshift/source-to-image
* Have a few requirements in order to function: 
  * 'Dockerfile' which describes the packages to be installed and anything that needs to be done as root (s2i image builder only runs as a random unprivileged user)
  * 's2i/assemble' (with executable bit) which describes how to actually build the application
  * 's2i/run' (with executable bit) which describes what process should be running at the end of the build (this means s2i ignores the 'CMD' lines in the 'Dockerfile' (I think)
* Some other non-required files which you can see in the source-to-image link above can help you save artifacts (save-artifacts file), or print usage information (usage file) 
* You can build the image with docker or use the openshift image builder
  * This will create a buildconfig (i think) but you can further refine that to use different build strategies 
```
oc new-build  
```

## Resources of OpenShift
* buildconfig (bc): Explains how to build your new image, which imagestreams to register the image with
* 

## User Administration
```
oc get rolebindings
```