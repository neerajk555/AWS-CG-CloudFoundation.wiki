### CI CD Fundamentals 

We would like our code “in a repository” and have it deployed onto AWS
* Automatically
* The right way
* Making sure it’s tested before being deployed
* With possibility to go into different stages (dev, test, staging, prod)
* With manual approval where needed

* AWS CodeCommit – storing our code
* AWS CodePipeline – automating our pipeline from code to Elastic Beanstalk
* AWS CodeBuild – building and testing our code
* AWS CodeDeploy – deploying the code to EC2 instances

### Continuous Integration (CI)

![image](https://user-images.githubusercontent.com/35992840/218468464-fd130d31-a4e1-4309-87d7-133334cde9a0.png)

* Developers push the code to a code repository often (e.g., GitHub, CodeCommit, Bitbucket…)
* A testing / build server checks the code as soon as it’s pushed (CodeBuild, Jenkins CI, …)
* The developer gets feedback about the tests and checks that have passed / failed
* Find bugs early, then fix bugs
* Deliver faster as the code is tested
* Deploy often
* Happier developers, as they’re unblocked

### Continuous Delivery (CD)

![image](https://user-images.githubusercontent.com/35992840/218469016-ef5c69a7-6150-4d72-88f4-1567e262a362.png)

![image](https://user-images.githubusercontent.com/35992840/218468939-91857fa6-85ea-4b70-920f-e2c2863bf837.png)

* Ensures that the software can be released reliably whenever needed
* Ensures deployments happen often and are quick
* Shift away from “one release every 3 months” to ”5 releases a day”
* That usually means automated deployment (e.g., CodeDeploy, Jenkins CD, Spinnaker, …)

### Technology Stack for CICD

![image](https://user-images.githubusercontent.com/35992840/218469381-77c9444a-e37e-4f30-a1a2-d9280efbb1e1.png)

### AWS CodeCommit

* Version control is the ability to understand the various changes that happened to the code over time (and possibly roll back)
* All these are enabled by using a version control system such as Git
* A Git repository can be synchronized on your computer, but it usually is uploaded on a central online repository

Benefits are:
* Collaborate with other developers
* Make sure the code is backed-up somewhere
* Make sure it’s fully viewable and auditable

![image](https://user-images.githubusercontent.com/35992840/218469819-86e3d3c4-63eb-45d9-898a-d10c00f6d3f2.png)

* Git repositories can be expensive
* The industry includes GitHub, GitLab, Bitbucket, …
* And AWS CodeCommit:
```
Private Git repositories
No size limit on repositories (scale seamlessly)
Fully managed, highly available
Code only in AWS Cloud account => increased security and compliance
Security (encrypted, access control, …)
Integrated with Jenkins, AWS CodeBuild, and other CI tools
```

### AWS CodePipeline

* Visual Workflow to orchestrate your CICD
* Source – CodeCommit, ECR, S3, Bitbucket, GitHub
* Build – CodeBuild, Jenkins, CloudBees, TeamCity
* Test – CodeBuild, AWS Device Farm, 3rd party tools, …
* Deploy – CodeDeploy, Elastic Beanstalk, CloudFormation, ECS, S3, …

Consists of stages:
* Each stage can have sequential actions and/or parallel actions
* Example: Build èTest è Deploy è Load Testing è …
* Manual approval can be defined at any stage

![image](https://user-images.githubusercontent.com/35992840/218470820-10fb3c95-dc2f-49c8-b541-21ac3352a798.png)

**CodePipeline – Artifacts**

* Each pipeline stage can create artifacts
* Artifacts stored in an S3 bucket and passed on to the next stage

![image](https://user-images.githubusercontent.com/35992840/218471000-277a1fb9-3d84-4ae9-9d5f-7b79d6a5c11d.png)

### AWS CodeBuild

* A fully managed continuous integration (CI) service
* Continuous scaling (no servers to manage or provision – no build queue)
* Compile source code, run tests, produce software packages, …
* Alternative to other build tools (e.g., Jenkins)
* Charged per minute for compute resources (time it takes to complete the builds)
* Leverages Docker under the hood for reproducible builds
* Use prepackaged Docker images or create your own custom Docker image
Security:
Integration with KMS for encryption of build artifacts
IAM for CodeBuild permissions, and VPC


* Source – CodeCommit, S3, Bitbucket, GitHub
* Build instructions: Code file buildspec.yml or insert manually in Console
* Output logs can be stored in Amazon S3 & CloudWatch Logs
* Use CloudWatch Metrics to monitor build statistics
* Use CloudWatch Events to detect failed builds and trigger notifications
* Use CloudWatch Alarms to notify if you need “thresholds” for failures
* Build Projects can be defined within CodePipeline or CodeBuild


CodeBuild – Supported Environments
• Java
• Ruby
• Python
• Go
• Node.js
• Android
• .NET Core
• PHP
• Docker – extend any environment you like

![image](https://user-images.githubusercontent.com/35992840/218471476-218a142d-37a8-4d48-8646-2b3017dea944.png)

**CodeBuild – buildspec.yml**

buildspec.yml file must be at the root of your code
• env – define environment variables
• variables – plaintext variables
• parameter-store – variables stored in SSM Parameter Store
• secrets-manager – variables stored in AWS Secrets Manager
• phases – specify commands to run:
• install – install dependencies you may need for your build
• pre_build – final commands to execute before build
• Build – actual build commands
• post_build – finishing touches (e.g., zip output)
• artifacts – what to upload to S3 (encrypted with KMS)
• cache – files to cache (usually dependencies) to S3 for
future build speedup 

![image](https://user-images.githubusercontent.com/35992840/218471680-5ca5809c-4760-460d-8cc3-4a5fcff2a58e.png)

**CodeDeploy – Steps To Make it Work**

• Each EC2 instance/on-premises server must be running the CodeDeploy Agent
• The agent is continuously polling AWS CodeDeploy for work to do
• Application + appspec.yml is pulled from GitHub or S3
• EC2 instances will run the deployment instructions in appspec.yml
• CodeDeploy Agent will report of success/failure of the deployment

**CodeDeploy – Primary Components:**

* Application – a unique name functions as a container (revision, deployment configuration, …)
* Compute Platform – EC2/On-Premises, AWS Lambda, or Amazon ECS
* Deployment Configuration – a set of deployment rules for success/failure
* EC2/On-premises – specify the minimum number of healthy instances for the deployment
* AWS Lambda or Amazon ECS – specify how traffic is routed to your updated versions
* Deployment Group - group of tagged EC2 instances (allows to deploy gradually, or dev, test, prod…)
* Deployment Type – method used to deploy the application to a Deployment Group
* In-place Deployment – supports EC2/On-Premises
* Blue/Green Deployment – supports EC2 instances only, AWS Lambda, and Amazon ECS
* IAM Instance Profile – give EC2 instances the permissions to access both S3 / GitHub
* Application Revision – application code + appspec.yml file
* Service Role – an IAM Role for CodeDeploy to perform operations on EC2 instances, ASGs,
* Target Revision – the most recent revision that you want to deploy to a Deployment Group

![image](https://user-images.githubusercontent.com/35992840/218472617-09fa767e-fff2-462e-8bbe-a79496a00e4c.png)

**CodeDeploy – appspec.yml**

• files – how to source and copy from S3 /
GitHub to filesystem
• source
• destination
• hooks – set of instructions to do to deploy the new version (hooks can have timeouts), the order is:
• ApplicationStop
• DownloadBundle
• BeforeInstall
• Install
• AfterInstall
• ApplicationStart
• ValidateService ç important!!

![image](https://user-images.githubusercontent.com/35992840/218472881-70008956-392f-4b8e-9a41-a21ab85e5f68.png)







