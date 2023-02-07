## Docker Containers Management on AWS 

![image](https://user-images.githubusercontent.com/35992840/217289980-b6cb0e52-2913-4dd3-97a2-72ec1b884b29.png)


![image](https://user-images.githubusercontent.com/35992840/217289850-1c3267c4-9108-49d1-b0c7-499773aa5e90.png)


![image](https://user-images.githubusercontent.com/35992840/217289703-2b04cf7c-45f5-4abd-9d06-bd4c7aede240.png)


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

## ECS Service Auto Scaling

![image](https://user-images.githubusercontent.com/35992840/217237213-1584a19b-b40d-40ca-bb59-50188e218926.png)

* Automatically increase/decrease the desired number of ECS tasks

* Amazon ECS Auto Scaling uses AWS Application Auto Scaling
* ECS Service Average CPU Utilization
* ECS Service Average Memory Utilization - Scale on RAM
* ALB Request Count Per Target – metric coming from the ALB

* **Target Tracking** – scale based on target value for a specific CloudWatch metric
* **Step Scaling** – scale based on a specified CloudWatch Alarm
* **Scheduled Scaling** – scale based on a specified date/time (predictable changes)

* ECS Service Auto Scaling (task level) ≠ EC2 Auto Scaling (EC2 instance level)
* Fargate Auto Scaling is much easier to setup (because Serverless)

## EC2 Launch Type – Auto Scaling EC2 Instances

* Accommodate ECS Service Scaling by adding underlying EC2 Instances
**Auto Scaling Group Scaling**
* Scale your ASG based on CPU Utilization
* Add EC2 instances over time

**ECS Cluster Capacity Provider**
* Used to automatically provision and scale the infrastructure for your ECS Tasks
* Capacity Provider paired with an Auto Scaling Group
* Add EC2 Instances when you’re missing capacity (CPU, RAM…)

## ECS Scaling – Service CPU Usage Example 

![image](https://user-images.githubusercontent.com/35992840/217238360-e36ce176-77e9-4c57-bf9c-074d7cb85ef4.png)















