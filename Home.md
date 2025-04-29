# **Common DevOps Stages:**

* Code submission 
* Code review 
* Build
* Unit test
* Container image build 
* Container image push 

# **Common GitOps Stages:**
* Build application and deliver as container image (DevOps)
* Write Kubernetes manifest file that use these image and store in git    
* Apply from Git to pre-release environments
* Use Kubernetes deployment solution like canary and blue/green to move from pre-release to production   

# **Webhooks:**
* A webhooks is common communication method between two APIs
* The purpose is to update one application when part of other application have changed 
* For instance, you can configure webhooks to update your container image after committing changes to your code in git 
* Using webhooks is convenient, but in the fully Kubernetes-Integrated GitOps environment the webhooks tasks are  taken over by the Kubernetes GitOps operator  

# **GitOps operator:**
* Kubernetes has operators that can do what webhooks can be doing in a more efficient way 
* Such as operator can update the Kubernets environment by continuously performing a few steps
> Use` git clone `to get latest version of the configuration 

> use `kubectl apply` to apply changed manifest code to Kubernets cluster 

# **Understanding pipelines:** 
* Instruction on computers are processed in pipeline
 * A pipeline is the set of connected data processing elements 
 * The output one of the element is used as input of next element 
 * Elements of pipeline can be executed in order or in parallel, depending on the underlying architecture
* An instruction pipeline define how CPUs are handling their instruction and move them forward to the next CPU component
* A software pipeline define how the output of one command can be used as input of the next command
* A CI/CD pipeline moves the software build process through its different process 

# **CI/CD Pipelines**
* In Devops, CI/CD is organized in pipeline 
* The pipeline automates all steps in CI/CD according to the need of a specific environment 
* In DevOps CI/CD, at end of the pipeline, update software is provided 
* In Kubernets environment, the update software is delivered using image
* To make it easy to identify new version, image tags should always be used

# **Common DevOps CI/CD stages:**

In DevOps CI/CD, different stages are commonly used 
* Pipeline trigger: the pipeline is triggered automatically when new code is committed. Webhooks are commonly used.
* Code Checkout: where the code is fetched from the source repository 
* Code compile: Create a running application 
* Run unit tests : Verifies the client parts work as expected
* Code packaging : Build the container image
* Automated testing : Ensures the application work as expected
* Delivery : Produce artifacts that are ready to be deployed in production
* Deployment: Result in running, update application without having in human intervention.

# **GitOps pipelines:**
* DevOps pipelines can also be used for GitOps
* A main addition to GitOps pipeline is working of the GitOps operator 
* In kubernets-intregrated GitOps, the GitOps operator is a Kubernetes resource that that polls the Git repository for changes, and automatically applies updates of changes have been detected 
**Implementing GitOps CLI : **
* Common phase in GitOps CI include 
 * Build (May occur in DevOps pipeline)
 * Test May occur in DevOps pipeline)
 * Update application container image (May occur in Devops pipeline)
 * Clone git configuration repository 
 * Change Kubernetes manifest file 
 * Commit changed manifest file back to the git container 
**Implementing GitOps CD **
* The mission of GitOps CD is to apply changed manifest to the Kubernetes infrastructure
* To do so, a GitOps operator may be used to discover changes and apply changed manifests to the Kubernetes cluster
* Alternative, generic CI/CD pipeline utilities may be use to discover changes manifest to the kubernets cluster  

**DevOps & GitOps overlap:**
* The goal is DevOps is deliver software 
* The gol is GitOps is to deliver running applications
* These could be organized in one single pipeline 
* It's more common to organized the DevOps procedure separately in its on pipeline
Code-Commit -----> Code checkout -------> Package ----------> Container Image
--------------------------------------------------           -----------------
                          DevOps CI                                 CD
Clone-git-repo -----> Change Kubernetes manifest ---------> Commit changes -------->GitOps operators (K8S) 
---------------------------------------------------------------------------       ------------------------
                                   GitOps CI                                       GitOps CD


 


 


