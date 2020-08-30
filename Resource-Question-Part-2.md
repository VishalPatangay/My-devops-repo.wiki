# Implement continuous Integration

Project 1: provide incremental builds and third-party SDK components.
Project 2: Automatic build policy.A small team (Team2) members will not have permission to project2. 
Project 3: Project 3 will be integrated with Sonar Qube.
Project 4: will provide support for build pipeline using Docker.
Project 5: will contain a Git repository in Azure Repos and continuous integration trigger.
Project 6: will provide support for build and deployment pipelines, to trigger when only software bugs is 0.
Project 7: Will contain target deployment group named Grup7 that maps to pool 7. Also maintains Desired state configuration.

Technical requirements: 

Implement build agents
Use Azure where possible
Avoid Deprecated technologies.
Implement automation where possible.

Q1: Recommend a procedure to implement a build agent in project 1.
What actions do we need to perform?
1. Sign in to Azure DevOps using an account that is administrator service connection security role.
2. Create a personal access token in Azure devops organization
3. Install and register azure pipelines agent on Azure VM.

Q2: To meet the requirements of project 3 and create it, what do you need to do? 
From Azure DevOps create a service endpoint. The first thing to do is to declare your sonarqube server as a service endpoint in your VSTS/Devops project settings.
https://docs.sonarqube.org/latest/analysis/scan/sonarscanner-for-azure-devops/

Q3: Project 5 will contain a Git repo in Azure reports and Continuous Integration trigger that will initiate build for any change except for the change within /folder1 of the repo.
> YOu need to set a path filter to exclude \folder1.
> Set a branch filter to include(\.)
#Specific branch build
trigger:
 branches:
   include:
    -master
    -releases/*
    exclude:
   -releases/old*
https://docs.microsoft.com/en-au/azure/devops/pipelines/build/triggers?view=azure-devops

Q4: Implement project 4 and configure the project to push docker images to Azure Container registry.
> ans: Add a Docker task to a build pipeline. 
You use Azure container registry tasks to quickly build, push and run docker container image natively within azure. ACR tasks is a suite of features with in azure container registry to help you manage and modify container images across container lifecycle.

https://docs.microsoft.com/en-us/azure/container-registry/container-registry-quickstart-task-cli
Casestudy based are complete.
-----------------------------------------
1. You need to create a release pipeline that will deploy resources by using ARM templates. 
A: There are two different ways to deploy ARM templates to devops services. 
i) Add a single step to your build pipeline that runs powershell script that's included in the azure deployment project(deploy-azureResourceGroup.ps1).
the script copies the artifacts and then deploys the template. 
ii) Add multiple azurre devops services build steps, each performing a task.  

2. You need to ensure that pull requests in a branch meet the following before being merged.
i) **Check-in Policy:** Committed code must compile successfully.
ii) **Build Policy:** Pull requests must have a quality gate status Passed in Sonar Cloud. Which policy type should you configure for each requirement?
Admins of TFS can add checkin policy requirements. By Default the following check-in policy types are available:

https://docs.microsoft.com/en-au/azure/devops/repos/tfvc/add-check-policies?view=azure-devops

3. To Manage Technical debt:
1) Configure pre-deployment approvals
2) Integrate Azure devops and Sonarqube








