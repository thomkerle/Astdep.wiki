# Overview
## Infrastructure As Code (IAS)
The starting point is a project where infrastructure is to be deployed on Azure Stack using code. The code is written using HCL (Hashicorp Configuration Language), the language that allows Terraform's runtime environment to deploy code to Azure Stack. Basically, Azure Stack is an on-premise cloud that is managed by the customer on their own. Azure stack infrastructure is therefore not deployed in a Microsoft data center.
## Project oriented design
### Test, Staging and Prod
The code in the repository is designed to be project-oriented. The goal of a project here is to deploy infrastructure for someone on Azure Stack. It is assumed that a test, staging and a productive environment are available for the deployment.
### The respository as an image of projects
The code for two fictitious Azure Stack users is shown in the repository. The users are companies that want to build their IT infrastructure on Azure Stack. The fictional companies are called North and South below. The two related projects, North and South, use the same code but different variables, as Astdep provides.
## The Azure DevOps pipelines
### Why pipelines
The code is to be deployed to the corresponding stack using Azure DevOps (pipelines). Pipelines have advantages and disadvantages for such a deployment. AstDep tries to take full advantage of pipelines.
Deploying an infrastructure does not usually mean creating a single monolithic block of code that creates the IT infrastructure. Rather, a modular structure of "building blocks" can be achieved across several pipelines, which in their entirety make up the infrastructure. In this way, subsystem boundaries can be better mapped.
### What we can do with pipelines
Pipelines are a powerful tool within Azure DevOps. The goal is therefore to provide this instrument with suitable data so that it can be used optimally.
## Variables everywhere
As said, the user of AstDep will almost exclusively define variables and encode almost nothing. The Terraform code in the repository is structured in such a way that it generates code based on the variable definitions (Terraform resource templates) and thus creates the IT infrastructure in a modular manner in cooperation with pipelines.
### What will a variable definition look like?
Variables are written to files with the extension tfvars. For security reasons, only data that cannot be traced back to passwords or other security elements should be added.
So that Terraform can generate code dynamically, only keywords are defined within the files, which Terraform can then evaluate.
The deployment of a project is summarized in several modules (individual files). One module is infrastructure code, which stands for a collection of infrastructure elements within the project. This module is then deployed through a pipeline through Terraform.
```
.. projects
   .. North
      .. Test
         .. user_1
            .. module_1
                  terraform.tfvars
            .. module_2
         .. user_2
      .. Staging
      .. Prod
   .. South
      .. Test
      .. Staging
      .. Prod
```
Azure DevOps pipelines support variables. Based on the variables, the right terraform.tfvars is then fetched within the pipeline for the right module that is to be deployed.

The basic variables to define in the pipeline are:
- project
- environment
- user
- module

The Pipeline template which is added in the repository under `/azuredevops/current/pipelines/basic` must once be imported to Azure DevOps define concrete values for these variables.
### The module file terraform.tfvars
For the sake of simplicity, only one file with variables that define the infrastructure code is defined in each module, namely terraform.tfvars. Only supported keywords can be part of the file, since Terraform needs in a resource template these keywords. The keywords are specific to AstDep and are explained on other Wiki pages. 

```
terraform.tfvars

deployorder = [
   resourcegroups_def,
   virtualnetwork_def,
   subnets_def 
]

resourcegroups_def = [
 {
   name = "myresourcegroup"
   location = "..."
 },
 {
   ...
 }
]

virtualnetwork_def = [
 {
   name = "vnet"
   ..
 }
]
```
The structure is very simple. A `deployorder` list must be defined within the file, which enables Terraform to evaluate which resources are to be generated in which order. There is no point in creating a storage account, for example, if the resource group for it does not yet exist.
The other elements within the file are lists that contain maps as elements. A list is delimited with [] and a map with {}.




