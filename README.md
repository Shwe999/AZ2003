---
Description: This project is to deploy an ASP.NET Core container to Azure Container Apps and configure continuous integration using pipeline.
Products:
- Azure CLI
- Docker
- Azure DevOps
Language:
- C#
- YAML
---
# Create an ASP.NET Core container app using Azure Container Apps and Azure pipelines
# Overview & Deployed Resources
## Overview
In this project, it creates an ASP.NET Web API app and docker image for .Net Core which is pushed to Azure Container Registry (ACR). 
Azure Container App (ACA) pulls this image from ACR to deploy ASP.NET Core app.
Azure DevOps organization configures a new pipeline with Azure Container Apps Deployment task to build a container image
from ACR to ACA. The pipeline is then run to verify that the deployment is successfully created.

## Resources
### Create a Container Registry
```sh
az acr create --resource-group <rg name> --name <registry name> --sku Premium --admin-enabled true
```

### Create a WebAPI app
```sh
dotnet new webapi --no-https
dotnet build
```

### Create Docker image and push to ACR
```sh
docker build --tag <image>:<image tag> .
docker image push <container registry>/<image>:<image tag>
```

### Create a Container App using an ACR image
```sh
az containerapp env create --name <env name> --resource-group <rg name> --location <location> --internal-only false
az containerapp create --name <app name> --resource-group <rg name> --image <container registry>/<image>:<image tag> --registry-server <svr name> --registry-identity system --ingress external --environment <env name>
```

In this step, manually configure a pipeline in Azure DevOps organization, updating azure-pipelines.yml file with 
docker image and ACA.
```sh
trigger:
  - main
pool:
  name: default
steps:
  - task: AzureContainerApps@1
    inputs:
      azureSubscription: '<Subscription>(<Subscription ID>)'
      imageToDeploy: '<container registry>/<image>:<image tag>' 
      containerAppName: '<app name>' 
      resourceGroup: '<rg name>'
```
Run the pipeline deployment task and check the status of run operation.

`Tags: Container Registry, Container App, Docker, Dockerfile, Docker image, Azure DevOps, Pipelines, Continuous Integration`
