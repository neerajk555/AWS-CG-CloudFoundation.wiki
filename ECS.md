## Docker Containers Management on AWS 

**Amazon Elastic Container Service (Amazon ECS) Amazon’s own container platform** 

![image](https://user-images.githubusercontent.com/35992840/217232190-dbe5c9fa-b344-4c0b-88c1-7a8889e6fd89.png)  



**Amazon Elastic Kubernetes Service (Amazon EKS)**  
_Amazon’s managed Kubernetes (open source)_

![image](https://user-images.githubusercontent.com/35992840/217232292-b42a5a90-e772-4b81-b50d-6ec95b90c6d8.png)

**AWS Fargate**
_Amazon’s own Serverless container platform -  Works with ECS and with EKS_

![image](https://user-images.githubusercontent.com/35992840/217233463-5f724d75-f696-433f-9468-82db793feb40.png)


## Amazon ECS - EC2 Launch Type

![image](https://user-images.githubusercontent.com/35992840/217234118-3acdd33d-eafd-4a66-aaca-79ec1773ecc3.png)

* ECS = Elastic Container Service
* Launch Docker containers on AWS =  Launch ECS Tasks on ECS Clusters
* EC2 Launch Type: you must provision  & maintain the infrastructure (the EC2  instances)
* Each EC2 Instance must run the ECS  Agent to register in the ECS Cluster
* AWS takes care of starting / stopping  containers

## Amazon ECS – Fargate Launch Type

![image](https://user-images.githubusercontent.com/35992840/217234677-3b4f01b6-9d5f-4588-b5c8-46c14e3f462d.png)

* Launch Docker containers on AWS
* You do not provision the infrastructure  (no EC2 instances to manage)
* It’s all Serverless!
* You just create task definitions
* AWS just runs ECS Tasks for you based  on the CPU / RAM you need
* To scale, just increase the number of  tasks. Simple - no more EC2 instances

## Amazon ECS – IAM Roles for ECS

![image](https://user-images.githubusercontent.com/35992840/217235333-d1260f89-c363-42a4-862e-c1180e6df655.png)


**EC2 Instance Profile (EC2 Launch Type only):**
* Used by the ECS agent
* Makes API calls to ECS service
* Send container logs to CloudWatch Logs
* Pull Docker image from ECR
* Reference sensitive data in Secrets Manager or  SSM Parameter Store

**ECS Task Role:**
* Allows each task to have a specific role
* Use different roles for the different ECS Services  you run
* Task Role is defined in the task definition

## Amazon ECS – Load Balancer Integrations

![image](https://user-images.githubusercontent.com/35992840/217235777-72e815b0-f3ca-4ebe-9a30-9b5582d75f26.png)

* Application Load Balancer supported  and works for most use cases
* Network Load Balancer recommended  only for high throughput / high  performance use cases, or to pair it with  AWS Private Link
* Elastic Load Balancer supported but not  recommended (no advanced features –  no Fargate)

## Amazon ECS – Data Volumes (EFS)

![image](https://user-images.githubusercontent.com/35992840/217236672-a037178c-a638-4274-b1c6-47dc3fb2a591.png)

* Mount EFS file systems onto ECS tasks
* Works for both EC2 and Fargate launch types
* Tasks running in any AZ will share the same data  in the EFS file system
* Fargate + EFS = Serverless

**Use cases: persistent multi-AZ shared storage for  your containers**

* Note: Amazon S3 cannot be mounted as a file system

















