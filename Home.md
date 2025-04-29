**Common DevOps Stages:**

* Code submission 
* Code review 
* Build
* Unit test
* Container image build 
* Container image push 

**Common GitOps Stages:**
* Build application and deliver as container image (DevOps)
* Write Kubernetes manifest file that use these image and store in git    
* Apply from Git to pre-release environments
* Use Kubernetes deployment solution like canary and blue/green to move from pre-release to production   

**Webhooks:**
* A webhooks is common communication method between two APIs
* The purpose is to update one application when part of other application have changed 
* For instance, you can configure webhooks to update your container image after committing changes to your code in git 
* Using webhooks is convenient, but in the fully Kubernetes-Integrated GitOps environment the webhooks tasks are  taken over by the Kubernetes GitOps operator  

**GitOps operator:**
* Kubernetes has operators that can do what webhooks can be doing in a more efficient way 
* Such as operator can update the Kubernets environment by continuously performing a few steps
> Use` git clone `to get latest version of the configuration 

> use `kubectl apply` to apply changed manifest code to Kubernets cluster 

**Understanding pipelines:** 
* Instruction on computers are processed in pipeline
 * A pipeline is the set of connected data processing elements 
 * The output one of the element is used as input of next element 
 * Elements of pipeline can be executed in order or in parallel, depending on the underlying architecture
* An instruction pipeline define how CPUs are handling their instruction and move them forward to the next CPU component
* A software pipeline define how the output of one command can be used as input of the next command
* A CI/CD pipeline moves the software build process through its different process 

**CI/CD Pipelines **
* In Devops, CI/CD is organized in pipeline 
* The pipeline automates all steps in CI/CD according to the need of a specific environment 
* In DevOps CI/CD, at end of the pipeline, update software is provided 
* In Kubernets environment, the update software is delivered using image
* To make it easy to identify new version, image tags should always be used

**Common DevOps CI/CD stages: **
In DevOps CI/CD, different stages are commonly used 
* Pipeline trigger: the pipeline is triggered automatically when new code is committed. Webhooks are commonly used.
* Code Checkout: where the code is fetched from the source repository 
* Code compile: Create a running application 
* Run unit tests : Verifies the client parts work as expected
* Code packaging : Build the container image
* Automated testing : Ensures the application work as expected
* Delivery : Produce artifacts that are ready to be deployed in production
  


 


 


