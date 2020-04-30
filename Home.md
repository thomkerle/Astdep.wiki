# Overview
## Infrastructure As Code (IAS)
The starting point is a project where infrastructure is to be deployed on Azure Stack using code. The code is written using HCL (Hashicorp Configuration Language), the language that allows Terraform's runtime environment to deploy code to Azure Stack. Basically, Azure Stack is an on-premise cloud that is managed by the customer on their own. Azure stack infrastructure is therefore not deployed in a Microsoft data center.
## Project oriented design
### Test, Staging and Prod
The code in the repository is designed to be project-oriented. The goal of a project here is to deploy infrastructure for someone on Azure Stack. It is assumed that a test, staging and a productive environment are available for the deployment.
### The respository as an image of projects
The code for two fictitious Azure Stack users is shown in the repository. The users are companies that want to build their IT infrastructure on Azure Stack. The fictional companies are called North and South below. The two related projects, North and South, use the same code but different variables, as Astdep provides.

## The Variable Repository