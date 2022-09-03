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


## Documentation reference:
### kubectl installation :
   1. Amazon: [Installation](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)
   1. Official: [Installation](https://kubernetes.io/docs/tasks/tools/#kubectl)

### eksctl installation : 
   1. Official : [Installation](https://eksctl.io/introduction/#installation)


> Quick Info:
> - Kubernetes managing service on GCP is called GKE ( Google Kubernetes Engine)
> - Kubernetes managing service on AWS is called EKS ( Elastic Kubernetes Service)
> - Kubernetes managing service on Azure is called AKS ( Azure Kubernetes Service)
> - There is no free tier for Kubernetes on AWS and Azure
