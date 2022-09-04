#  Kubernetes on AWS(Amazon EKS)

## Installations
### kubectl
   **_kubectl_** A command line tool for working with Kubernetes clusters.  Installation using package managers:
   * Windows
      > ``` choco install kubernetes-cli ```
   * MacOS
      > ``` brew install kubectl ```

### eksctl

  **eksctl** is a simple command line utility for creating and managing Kubernetes clusters on Amazon EKS. Installation using package managers: 
  * Windows
      > ``` choco install eksctl ```
  * MacOS
      >  ```
      > brew tap weaveworks/tap
      > brew install weaveworks/tap/eksctl
      > ```

## Objects

<div hidden>
```
@startwbs kubernetesObjects
+ Kubernetes Objects 
++ Workloads
+++ Pods 
+++ Controllers 
++ Configurations
++ Connectivity
++ Storage 
@endwbs
```
</div>
![](kubernetesObjects.svg)

## Documentation reference:
### kubectl installation :
   1. Amazon: [Installation](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)
   1. Official: [Installation](https://kubernetes.io/docs/tasks/tools/#kubectl)

### eksctl installation : 
   1. Official : [Installation](https://eksctl.io/introduction/#installation)

## Commands
### eksctl 
#### Creating cluster
* Syntax: 
   > ``` eksctl create  cluster ```

    > ```
    > OPTIONS : 
    >    --name=<RESOURCE_NAME>
    >    --region=<REGION>
    >    --nodegroup-name=<GROUP_NAME>
    >    --node-type=<NODE_TYPE>
    >    --nodes=<NUMBER_OF_NODES>
    >    --min-nodes=<NUMBER_OF_NODES>
    >    --max-nodes=<NUMBER_OF_NODES>
    > FLAGS:   
    >    --managed
    >    --asg-access 
    > ```
 
* Example
   > ```
   > eksctl create cluster --name=kube-demo-cluster --region=us-east-1a --node-group=kube-demo-nodegroup --node-type=t2-medium --nodes=3 --min-node=3 --max-nodes=7 --managed --asg-access
   > ``` 




> Quick Info:
> - Kubernetes managing service on GCP is called GKE ( Google Kubernetes Engine)
> - Kubernetes managing service on AWS is called EKS ( Elastic Kubernetes Service)
> - Kubernetes managing service on Azure is called AKS ( Azure Kubernetes Service)
> - There is no free tier for Kubernetes on AWS and Azure

* Piece of code that need to be added to yml
```
storageClassName: mysql-database-ssd
```

```
apiVersion:storage.k8s.io/v1
kind:StorageClass
metadata:
   name: mysql-database-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
  fsType: ext4 

```