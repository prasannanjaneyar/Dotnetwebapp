Issues I face while creating the dotnetwebapp.
ImagePullBackOff - Missed to give the permission ACR to AKS to pull the images.

using this command we can grant the permission:
az aks update -n dotnetapp-aks -g dotnetapp-rg --attach-acr dotnetappacr

then delete the pod and run the pipeline its work.

=======================================
Error message:
# WARNING: Merged "dotnetapp-aks" as current context in /home/vsts/.kube/config
# deployment.apps/dotnet-webapp unchanged
# service/dotnet-webapp-svc unchanged
# Waiting for external IP...
# error: timed out waiting for the condition on deployments/dotnet-webapp
# [error]Script failed with exit code: 1
# /usr/bin/az account clear.
Troubleshooting steps:
Check the pod and svc is creatied or not in aks using below commands:

kubectl get pods -l app=dotnet-webapp -o wide - it will give you the pod status , in my case the pod ogt failed with imagepullbackoff 
<!-- PS C:\Github\automation\Usecase Scenario\DotNetWebApp\DotNetWebApp> kubectl get pods -l app=dotnet-webapp -o wide
NAME                             READY   STATUS             RESTARTS   AGE   IP             NODE                              NOMINATED NODE   READINESS GATES
dotnet-webapp-76fb84f7fd-qz748   0/1     ImagePullBackOff   0          18m   10.244.0.240   aks-default-16122188-vmss000000   <none>           <none> -->

kubectl describe deployment dotnet-webapp - the deployment completed successfully.

kubectl get svc dotnet-webapp-svc -o wide - the service connection with loadbalancer is successfull.
<!-- PS C:\Github\automation\Usecase Scenario\DotNetWebApp\DotNetWebApp> kubectl get svc dotnet-webapp-svc -o wide
NAME                TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)        AGE   SELECTOR -->
kubectl describe svc dotnet-webapp-svc

<<PS C:\Github\automation\Usecase Scenario\DotNetWebApp\DotNetWebApp> kubectl describe svc dotnet-webapp-svc
Name:                     dotnet-webapp-svc
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=dotnet-webapp
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.0.148.219
IPs:                      10.0.148.219
LoadBalancer Ingress:     98.64.167.34 (VIP)
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30799/TCP
Endpoints:
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:
  Type    Reason                Age   From                Message
  ----    ------                ----  ----                -------
  Normal  EnsuringLoadBalancer  18m   service-controller  Ensuring load balancer
  Normal  EnsuredLoadBalancer   18m   service-controller  Ensured load balancer
PS C:\Github\automation\Usecase Scenario\DotNetWebApp\DotNetWebApp> kubectl get pods
NAME                             READY   STATUS             RESTARTS   AGE
dotnet-webapp-76fb84f7fd-qz748   0/1     ImagePullBackOff   0          19m
PS C:\Github\automation\Usecase Scenario\DotNetWebApp\DotNetWebApp> kubectl get svc
NAME                TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)        AGE
dotnet-webapp-svc   LoadBalancer   10.0.148.219   98.64.167.34   80:30799/TCP   19m
kubernetes          ClusterIP      10.0.0.1       <none>         443/TCP        90m>
>>
