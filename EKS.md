## Amazon EKS Overview

![image](https://user-images.githubusercontent.com/35992840/217238878-e12daf37-9489-4087-97f0-4de1fa6ce294.png)


* Amazon EKS = **Amazon Elastic Kubernetes Service**
* It is a way to launch managed Kubernetes clusters on AWS
* **Kubernetes** is an open-source system for automatic deployment, scaling and  management of containerized (usually Docker) application
* It’s an alternative to ECS, similar goal but different API
* EKS supports EC2 if you want to deploy worker nodes or Fargate to deploy  serverless containers
** Use case: if your company is already using Kubernetes on-premises or in  another cloud, and wants to migrate to AWS using Kubernetes**
* Kubernetes is cloud-agnostic (can be used in any cloud – Azure, GCP…)
* For multiple regions, deploy one EKS cluster per region
* Collect logs and metrics using CloudWatch Container Insights

## Amazon EKS – Node Types

**Managed Node Groups**
* Creates and manages Nodes (EC2 instances) for you
* Nodes are part of an ASG managed by EKS
* Supports On-Demand or Spot Instances

**Self-Managed Nodes**
* Nodes created by you and registered to the EKS cluster and managed by an ASG
* You can use prebuilt AMI - Amazon EKS Optimized AMI
* Supports On-Demand or Spot Instances

**AWS Fargate**
* No maintenance required; no nodes managed

## Amazon EKS – Data Volumes

* Need to specify StorageClass manifest on your EKS cluster
* Leverages a Container Storage Interface (CSI) compliant driver

## AWS App Runner

![image](https://user-images.githubusercontent.com/35992840/217240201-0e28483c-d599-4fe8-b3f2-048727ad1030.png)

* Fully managed service that makes it easy to deploy web  applications and APIs at scale
* No infrastructure experience required
* Start with your source code or container image
* Automatically builds and deploy the web app
* Automatic scaling, highly available, load balancer, encryption
* VPC access support
* Connect to database, cache, and message queue services

**Use cases: web apps, APIs, microservices, rapid production  deployments**






