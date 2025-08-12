1. .NET Web API App
Create a folder DotNetWebApp/ and inside run:

bash
Copy
Edit
dotnet new webapi -n DotNetWebApp --no-https
Edit Program.cs to ensure a simple endpoint (default template already has one):

csharp
Copy
Edit
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello from Dockerized .NET on AKS!");

app.Run();
Publish to self-contained inside container later.

2. Dockerfile
Place at DotNetWebApp/Dockerfile:

Dockerfile
Copy
Edit
# Use official .NET SDK to build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# copy csproj and restore
COPY *.csproj ./
RUN dotnet restore

# copy rest and publish
COPY . ./
RUN dotnet publish -c Release -o /app/publish

# Runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:80
EXPOSE 80
ENTRYPOINT ["dotnet", "DotNetWebApp.dll"]
3. Azure CLI Script to Provision ACR and AKS
Save as provision.sh (you can adapt to PowerShell if on Windows):

bash
Copy
Edit
#!/bin/bash

# Variables
RESOURCE_GROUP="demo-rg"
LOCATION="westeurope"
ACR_NAME="demoacr$(date +%s | sha256sum | head -c6)" # globally unique
AKS_NAME="demo-aks"
AKS_NODE_COUNT=1
AKS_NODE_VM_SIZE="Standard_DS2_v2"
K8S_VERSION="1.28.0" # or latest available

# Login assumed already: az login

# Create resource group
az group create -n $RESOURCE_GROUP -l $LOCATION

# Create ACR
az acr create -n $ACR_NAME -g $RESOURCE_GROUP --sku Basic --admin-enabled true

# Get ACR login server
ACR_LOGIN_SERVER=$(az acr show -n $ACR_NAME -g $RESOURCE_GROUP --query loginServer -o tsv)

# Create AKS with system-assigned identity and attach ACR
az aks create \
  -g $RESOURCE_GROUP \
  -n $AKS_NAME \
  --node-count $AKS_NODE_COUNT \
  --enable-managed-identity \
  --attach-acr $ACR_NAME \
  --kubernetes-version $K8S_VERSION \
  --node-vm-size $AKS_NODE_VM_SIZE \
  --location $LOCATION \
  --generate-ssh-keys

# Get credentials for kubectl
az aks get-credentials -g $RESOURCE_GROUP -n $AKS_NAME --overwrite-existing

echo "ACR: $ACR_LOGIN_SERVER"
echo "AKS cluster created and kubeconfig merged."
Make executable: chmod +x provision.sh

4. Kubernetes Manifests
Create k8s/deployment.yaml:

yaml
Copy
Edit
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dotnet-webapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dotnet-webapp
  template:
    metadata:
      labels:
        app: dotnet-webapp
    spec:
      containers:
        - name: dotnet-webapp
          image: <ACR_LOGIN_SERVER>/dotnetwebapp:latest  # replace in pipeline with real login server
          ports:
            - containerPort: 80
          imagePullPolicy: Always
Create k8s/service.yaml:

yaml
Copy
Edit
apiVersion: v1
kind: Service
metadata:
  name: dotnet-webapp-svc
spec:
  type: LoadBalancer
  selector:
    app: dotnet-webapp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
5. Azure DevOps Pipeline (azure-pipelines.yml)
Place at repo root. Assumes you have a service connection to Azure with rights and ACR service connection or use AzureCLI task to login.

yaml
Copy
Edit
trigger:
  branches:
    include:
      - main

variables:
  imageName: dotnetwebapp
  tag: latest  # you can parameterize with $(Build.BuildId)

stages:
  - stage: BuildPushDeploy
    displayName: Build, Push to ACR, Deploy to AKS
    jobs:
      - job: BuildPush
        displayName: Build & Push Docker Image
        pool:
          vmImage: ubuntu-latest
        steps:
          - checkout: self

          - task: AzureCLI@2
            name: ACRLoginAndBuild
            inputs:
              azureSubscription: '<Azure-Service-Connection-Name>'  # ARM connection
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -e
                RESOURCE_GROUP="demo-rg"
                ACR_NAME="<your-acr-name>" # e.g., demoacrabc123
                ACR_LOGIN_SERVER=$(az acr show -n $ACR_NAME -g $RESOURCE_GROUP --query loginServer -o tsv)
                echo "Building image $ACR_LOGIN_SERVER/$(imageName):$(tag)"
                docker build -t $ACR_LOGIN_SERVER/$(imageName):$(tag) DotNetWebApp
                echo "Logging into ACR"
                az acr login -n $ACR_NAME
                docker push $ACR_LOGIN_SERVER/$(imageName):$(tag)
                echo "##vso[task.setvariable variable=ACR_IMAGE]$ACR_LOGIN_SERVER/$(imageName):$(tag)"

      - deployment: DeployToAKS
        displayName: Deploy to AKS
        environment: aks
        dependsOn: BuildPush
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureCLI@2
                  inputs:
                    azureSubscription: '<Azure-Service-Connection-Name>'
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      set -e
                      RESOURCE_GROUP="demo-rg"
                      AKS_NAME="demo-aks"
                      # Get AKS credentials
                      az aks get-credentials -g $RESOURCE_GROUP -n $AKS_NAME --overwrite-existing
                      # Replace placeholder in manifest with real image
                      sed -i "s|<ACR_LOGIN_SERVER>/dotnetwebapp:latest|$(ACR_IMAGE)|g" k8s/deployment.yaml
                      kubectl apply -f k8s/deployment.yaml
                      kubectl apply -f k8s/service.yaml
                      echo "Waiting for LoadBalancer IP..."
                      kubectl wait --for=condition=available deployment/dotnet-webapp --timeout=120s
                      kubectl get svc dotnet-webapp-svc -o wide
Replace <Azure-Service-Connection-Name> and <your-acr-name> appropriately. You can also store ACR name and RG in pipeline variables.

6. Accessing the Application
After deployment:

bash
Copy
Edit
kubectl get service dotnet-webapp-svc
Look for EXTERNAL-IP. Then point your browser to http://<EXTERNAL-IP>/ and you’ll see the “Hello from Dockerized .NET on AKS!” response.

7. Summary Flow
Build .NET Web API and containerize it via Dockerfile.

Push image to Azure Container Registry.

Provision AKS cluster (one node) with access to ACR (via --attach-acr).

Deploy Kubernetes Deployment + LoadBalancer Service using the image.

External traffic hits the LoadBalancer IP.