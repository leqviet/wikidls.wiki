# Summary
* ETCD
* Kube Api Server
* Kube Controller Manager
* Kube Proxy
* POD

## Logging Monitoring
1. Monitor Cluster Components
2. Application Logs

## Application Lifecycle Management (what is the different of recreate vs rolloutUpdate)
1. Rolling Updates and Rollbacks in Developments
2. Configure Applications
3. Scale Applications
4. Self-Healing Application

kubectl rollout status development/myapp-deployment
kubectl rollout history development/myapp-deploy
kubectl rollout undo deployment/myapp-deployment

kubectl get replicasets 
Replica Set
Rollback 

Summarize Commands
Create ==> kubectl create -f deployment-definition.yml
Get    ==> kubectk get deployments
Update ==> kubectl apply -f deployment-definition.yml
kubectl set image deployment/myapp-deployment nginx=nginx:1.9.1
Status ==> kubectl rollout status deployment/myapp-deployment
Rollback ==> kubectl rollout history deployment/myapp-deplopment
kubectl rollout undo deployment/myapp-deplopment

**Using the command to change the image of deployment**
kubectl set image deploy {nameofdeployment} {nameofcontainer}={newimage}

If you want to modify the deployment file
kubectl edit deploy {deployment-name}
-------------------------------------------------------
Kube Controller Manager - kubectl get pod -n kube-system
- Node Controller 
- Replica set controller

Kube Scheduler --> identify the best node of the pod
1 Filter nodes
2 Rank nodes
You should read Resource Requirement and Limits
Taints and Tolerations
Node Selectors/Affinity
Labels & Selectores
Resource Limits 
Manual Scheduling
Daemon Sets
Mutiple Schedulers
Scheduler Events
Configure Kubernetes Scheduler

Kube Proxy (Pod Network) - Run on each pod of kubernetes cluster, it job to look a new services and every time a new service created, it created rules to forward traffic to services
How to Install and deploy kube proxy

POD
How to deploy POD