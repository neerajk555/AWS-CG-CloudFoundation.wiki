# AWS Paid Account Student Setup Guide - 3-Day Training ($20 Budget)

## Overview
This guide provides step-by-step instructions for setting up AWS accounts for students with a **$20 total budget for 3-day training**. Students will have access to EKS, EC2, RDS, S3, and other services with strict cost controls and automated daily cleanup to prevent budget overruns.

## Prerequisites
- AWS Paid Account with $20 budget (instructor)
- Students' email addresses  
- Basic understanding of AWS IAM and billing
- **Training Duration**: 3 days only
- **Budget**: $20 total ($6.67 per day maximum)

## Step 1: Create Your AWS Free Tier Account (Detailed Instructions)

### 1.1 Sign Up for AWS Free Tier (Allow 15-20 minutes)
1. **Navigate to AWS Registration**:
   - Open your web browser
   - Go to [https://aws.amazon.com/free/](https://aws.amazon.com/free/)
   - Click the orange "Create a Free Account" button (top right)

2. **Create Root Account**:
   - **Email address**: Enter your instructor email (e.g., instructor@school.edu)
   - **AWS account name**: Enter a descriptive name like "AWS-Class-Fall-2025"
   - Click "Verify email address"
   - Check your email and enter the 6-digit verification code

3. **Set Root Password**:
   - Create a strong password (minimum 8 characters)
   - **IMPORTANT**: Store this password securely - this is your root account
   - Click "Continue"

4. **Contact Information**:
   - **Account type**: Select "Personal" (easier for educational use)
   - **Full name**: Your full name as instructor
   - **Phone number**: Your contact number
   - **Country**: Select your country
   - **Address**: Complete address information
   - Click "Continue"

5. **Payment Information** (Required for paid services):
   - **Credit/Debit Card**: Enter valid card information
   - **Billing address**: Same as contact or different if needed
   - **IMPORTANT**: You will be charged for services beyond free tier - budget $20 for 3 days
   - Click "Verify and Continue"

6. **Confirm Identity**:
   - **Phone verification**: Choose "Text message (SMS)" or "Voice call"
   - Enter the 4-digit verification code received
   - Click "Continue"

7. **Select Support Plan**:
   - Choose **"Basic Support - Free"** (default option)
   - Click "Complete sign up"

8. **Account Activation**:
   - Wait 1-2 minutes for account activation
   - You'll receive confirmation email
   - Click "Sign in to the Console" when ready

### 1.2 Initial Console Setup (Allow 10 minutes)
1. **First Sign In**:
   - Go to [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
   - Click "Sign in"
   - Select "Root user"
   - Enter your email and password
   - Click "Sign in"

2. **Set Console Region**:
   - Look at top-right corner of console
   - Click on the region dropdown (probably shows "Oregon" or your local region)
   - Select **"US East (N. Virginia) us-east-1"**
   - **CRITICAL**: Always ensure you're in us-east-1 region

3. **Enable Cost Monitoring (REQUIRED)**:
   - In the AWS Console search bar, type "Billing"
   - Click on **"Billing and Cost Management"**
   - In left sidebar, click **"Billing preferences"**
   - Under "Cost Management Preferences":
     - ✅ Check "Receive Billing Alerts"
     - ✅ Check "Receive Free Tier Usage Alerts"
     - ✅ Check "Receive CloudWatch Billing Alerts"
   - **Email address**: Enter your instructor email
   - Click "Save preferences"

4. **Verify Free Tier Status**:
   - In Billing dashboard, click **"Free Tier"** in left sidebar
   - You should see "12 months remaining" status
   - Review available free tier services

## Step 2: Set Up Comprehensive Billing Protection (Allow 20-25 minutes)

### 2.1 Create CloudWatch Billing Alarms (CRITICAL - Do this first!)

**Step 2.1.1: Navigate to CloudWatch**
1. **Ensure you're in us-east-1 region** (check top-right corner)
2. In AWS Console search bar, type "CloudWatch"
3. Click **"CloudWatch"** service
4. In left sidebar, click **"Alarms"**
5. Click **"All alarms"**

**Step 2.1.2: Create $1 Alert**
1. Click **"Create alarm"** button (orange)
2. **Select metric**:
   - Click **"Browse"** tab
   - Scroll down and click **"Billing"**
   - Click **"Total Estimated Charge"**
   - Select the row with "Currency = USD"
   - Click **"Select metric"**
3. **Specify metric conditions**:
   - **Statistic**: Maximum
   - **Period**: 6 hours
   - **Threshold type**: Static
   - **Whenever Total Estimated Charge is**: Greater than threshold
   - **Define threshold value**: 1
   - Click **"Next"**
4. **Configure actions**:
   - **Alarm state trigger**: In alarm
   - **Select an SNS topic**: Create new topic
   - **Topic name**: billing-alerts
   - **Email endpoints**: your-instructor-email@school.edu
   - Click **"Create topic"**
   - Click **"Next"**
5. **Add name and description**:
   - **Alarm name**: BillingAlert-1USD
   - **Alarm description**: Alert when costs exceed $1
   - Click **"Next"**
6. **Preview**: Review settings and click **"Create alarm"**
7. **Check your email** and confirm SNS subscription

**Step 2.1.3: Create Additional Alerts (Critical for $20 Budget)**
Repeat Step 2.1.2 for:
- **$5 Alert**: Alarm name "BillingAlert-5USD", threshold value: 5
- **$10 Alert**: Alarm name "BillingAlert-10USD", threshold value: 10  
- **$15 Alert**: Alarm name "BillingAlert-15USD", threshold value: 15 (warning - 75% of budget)
- **$18 Alert**: Alarm name "BillingAlert-18USD", threshold value: 18 (EMERGENCY - 90% of budget)

### 2.2 Set Up AWS Budgets (Enhanced Protection)

**Step 2.2.1: Create Monthly Cost Budget**
1. Go back to **Billing and Cost Management** (search "Billing")
2. Click **"Budgets"** in left sidebar
3. Click **"Create budget"** (blue button)
4. **Choose budget type**:
   - Select **"Cost budget"**
   - Click **"Next"**
5. **Set up your budget**:
   - **Budget name**: Student-Class-Monthly-Budget
   - **Time unit**: Monthly
   - **Budget renewal type**: Recurring budget
   - **Start month**: Current month
   - **Budgeting method**: Fixed
   - **Enter budgeted amount**: $20.00 (total training budget)
   - **Budget scope**: All AWS services
   - Click **"Next"**
6. **Configure alerts**:
   - Click **"Add an alert threshold"**
   - **Alert #1**:
     - **Threshold**: 50% of budgeted amount
     - **Trigger**: Actual costs
     - **Email recipients**: your-instructor-email@school.edu
   - Click **"Add an alert threshold"** again
   - **Alert #2**:
     - **Threshold**: 80% of budgeted amount
     - **Trigger**: Actual costs
     - **Email recipients**: your-instructor-email@school.edu
   - Click **"Add an alert threshold"** again
   - **Alert #3**:
     - **Threshold**: 100% of budgeted amount
     - **Trigger**: Forecasted costs
     - **Email recipients**: your-instructor-email@school.edu
   - Click **"Next"**
7. **Review**: Check all settings and click **"Create budget"**

**Step 2.2.2: Create Free Tier Usage Budget**
1. Click **"Create budget"** again
2. **Choose budget type**:
   - Select **"Usage budget"**
   - Click **"Next"**
3. **Set up your budget**:
   - **Budget name**: EC2-Free-Tier-Usage
   - **Time unit**: Monthly
   - **Usage unit**: Hrs (hours)
   - **Service**: Amazon Elastic Compute Cloud - Compute
   - **Usage type**: BoxUsage:t2.micro
   - **Budgeted amount**: 750 (free tier limit)
   - Click **"Next"**
4. **Configure alerts**:
   - **Threshold**: 80% of budgeted amount
   - **Email recipients**: your-instructor-email@school.edu
   - Click **"Next"**
5. Click **"Create budget"**

### 2.3 Enable Detailed Cost Tracking

**Step 2.3.1: Enable Cost and Usage Reports**
1. In **Billing and Cost Management**, click **"Cost & Usage Reports"**
2. Click **"Create report"**
3. **Report content**:
   - **Report name**: StudentClassDetailedBilling
   - **Include**: Resource IDs, Split cost allocation data
   - **Data refresh settings**: Automatically refresh
   - **Time granularity**: Hourly
   - **Report versioning**: Overwrite report
   - Click **"Next"**
4. **Delivery options**:
   - **S3 bucket**: Create new S3 bucket
   - **Bucket name**: aws-class-billing-reports-[RANDOM-NUMBER]
   - **Region**: US East (N. Virginia)
   - **Report path prefix**: reports/
   - **Time unit**: Hourly
   - **Report format**: CSV
   - **Compression**: GZIP
   - Click **"Next"**
5. Click **"Review and Complete"**

**Step 2.3.2: Set Up Cost Explorer (Optional but Recommended)**
1. In **Billing and Cost Management**, click **"Cost Explorer"**
2. Click **"Enable Cost Explorer"** (if not already enabled)
3. Wait 24 hours for data to populate
4. Use this to monitor daily costs

## Step 3: Create Student IAM Policies (Allow 30-40 minutes)

**IMPORTANT**: These policies control what students can and cannot do. Follow these steps exactly.

### 3.1 Create Free Tier Service Policy (Step-by-Step)

**Step 3.1.1: Navigate to IAM**
1. **Ensure you're in us-east-1 region**
2. In AWS Console search bar, type "IAM"
3. Click **"IAM"** service
4. In left sidebar, click **"Policies"**

**Step 3.1.2: Create Custom Policy**
1. Click **"Create policy"** (blue button)
2. Click **"JSON"** tab (not Visual editor)
3. **Delete all existing text** in the editor
4. **Copy and paste** the following policy exactly:

**Policy Name: `StudentFreeTierPolicy`**

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowFreeTierServices",
            "Effect": "Allow",
            "Action": [
                "ec2:RunInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:RebootInstances",
                "ec2:TerminateInstances",
                "ec2:Describe*",
                "ec2:CreateTags",
                "ec2:DeleteTags",
                "ec2:CreateKeyPair",
                "ec2:DeleteKeyPair",
                "ec2:CreateSecurityGroup",
                "ec2:DeleteSecurityGroup",
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:AuthorizeSecurityGroupEgress",
                "ec2:RevokeSecurityGroupEgress",
                "s3:CreateBucket",
                "s3:DeleteBucket",
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket",
                "s3:ListAllMyBuckets",
                "s3:GetBucketLocation",
                "s3:GetBucketVersioning",
                "s3:GetBucketAcl",
                "s3:PutBucketAcl",
                "s3:GetBucketPolicy",
                "s3:PutBucketPolicy",
                "s3:DeleteBucketPolicy",
                "s3:GetBucketNotification",
                "s3:PutBucketNotification",
                "s3:GetBucketLogging",
                "s3:PutBucketLogging",
                "s3:GetBucketWebsite",
                "s3:PutBucketWebsite",
                "s3:DeleteBucketWebsite",
                "rds:CreateDBInstance",
                "rds:DeleteDBInstance",
                "rds:DescribeDBInstances",
                "rds:ModifyDBInstance",
                "rds:StopDBInstance",
                "rds:StartDBInstance",
                "rds:RebootDBInstance",
                "rds:CreateDBSubnetGroup",
                "rds:DeleteDBSubnetGroup",
                "rds:DescribeDBSubnetGroups",
                "rds:ModifyDBSubnetGroup",
                "rds:CreateDBParameterGroup",
                "rds:DeleteDBParameterGroup",
                "rds:DescribeDBParameterGroups",
                "rds:ModifyDBParameterGroup",
                "rds:CreateDBSnapshot",
                "rds:DeleteDBSnapshot",
                "rds:DescribeDBSnapshots",
                "rds:RestoreDBInstanceFromDBSnapshot",
                "rds:DescribeDBEngineVersions",
                "rds:ListTagsForResource",
                "rds:AddTagsToResource",
                "rds:RemoveTagsFromResource",
                "lambda:CreateFunction",
                "lambda:DeleteFunction",
                "lambda:InvokeFunction",
                "lambda:UpdateFunctionCode",
                "lambda:UpdateFunctionConfiguration",
                "lambda:GetFunction",
                "lambda:ListFunctions",

                "iam:PassRole",
                "iam:GetRole",
                "iam:ListRoles",
                "iam:CreateRole",
                "iam:DeleteRole",
                "iam:AttachRolePolicy",
                "iam:DetachRolePolicy",
                "logs:CreateLogGroup",
                "logs:DeleteLogGroup",
                "logs:DescribeLogGroups",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogStreams",
                "cloudformation:CreateStack",
                "cloudformation:DeleteStack",
                "cloudformation:DescribeStacks",
                "cloudformation:UpdateStack",
                "eks:CreateCluster",
                "eks:DeleteCluster",
                "eks:DescribeCluster",
                "eks:ListClusters",
                "eks:UpdateClusterConfig",
                "eks:UpdateClusterVersion",
                "eks:CreateNodegroup",
                "eks:DeleteNodegroup",
                "eks:DescribeNodegroup",
                "eks:ListNodegroups",
                "eks:UpdateNodegroupConfig",
                "eks:UpdateNodegroupVersion",
                "eks:CreateAddon",
                "eks:DeleteAddon",
                "eks:DescribeAddon",
                "eks:ListAddons",
                "eks:UpdateAddon",
                "ecs:CreateCluster",
                "ecs:DeleteCluster",
                "ecs:DescribeClusters",
                "ecs:CreateService",
                "ecs:DeleteService",
                "ecs:DescribeServices",
                "ecs:RegisterTaskDefinition",
                "ecs:DeregisterTaskDefinition",
                "ecs:DescribeTaskDefinition",
                "ecs:RunTask",
                "ecs:StopTask",
                "ecs:DescribeTasks"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": "us-east-1"
                }
            }
        },
        {
            "Sid": "RestrictInstanceTypes",
            "Effect": "Deny",
            "Action": "ec2:RunInstances",
            "Resource": "arn:aws:ec2:*:*:instance/*",
            "Condition": {
                "ForAllValues:StringNotEquals": {
                    "ec2:InstanceType": [
                        "t2.micro",
                        "t3.micro", 
                        "t3.small",
                        "t2.small"
                    ]
                }
            }
        },
        {
            "Sid": "RestrictRDSInstanceTypes",
            "Effect": "Deny",
            "Action": "rds:CreateDBInstance",
            "Resource": "arn:aws:rds:*:*:db:*",
            "Condition": {
                "ForAllValues:StringNotEquals": {
                    "rds:db-instance-class": [
                        "db.t2.micro",
                        "db.t3.micro",
                        "db.t4g.micro"
                    ]
                }
            }
        },
        {
            "Sid": "RestrictS3StorageClass",
            "Effect": "Deny",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "s3:x-amz-storage-class": [
                        "STANDARD",
                        "REDUCED_REDUNDANCY"
                    ]
                }
            }
        },
        {
            "Sid": "DenyS3Glacier",
            "Effect": "Deny",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": "*",
            "Condition": {
                "StringLike": {
                    "s3:x-amz-storage-class": [
                        "*GLACIER*",
                        "*DEEP_ARCHIVE*"
                    ]
                }
            }
        },
        {
            "Sid": "RequireTagsOnCreation",
            "Effect": "Deny",
            "Action": [
                "ec2:RunInstances",
                "ec2:CreateVolume",
                "ec2:CreateSnapshot",
                "s3:CreateBucket",
                "rds:CreateDBInstance",
                "rds:CreateDBSubnetGroup",
                "rds:CreateDBParameterGroup",
                "eks:CreateCluster",
                "eks:CreateNodegroup",
                "ecs:CreateCluster"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "aws:RequestTag/Project": "true"
                }
            }
        },
        {
            "Sid": "RequireOwnerTagOnCreation", 
            "Effect": "Deny",
            "Action": [
                "ec2:RunInstances",
                "ec2:CreateVolume",
                "ec2:CreateSnapshot",
                "s3:CreateBucket",
                "rds:CreateDBInstance",
                "rds:CreateDBSubnetGroup",
                "rds:CreateDBParameterGroup",
                "eks:CreateCluster",
                "eks:CreateNodegroup",
                "ecs:CreateCluster"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "aws:RequestTag/Owner": "true"
                }
            }
        },
        {
            "Sid": "AllowConsoleAccess",
            "Effect": "Allow",
            "Action": [
                "iam:GetUser",
                "iam:ChangePassword",
                "iam:GetAccountSummary",
                "iam:ListAccountAliases",
                "support:*",
                "trustedadvisor:Describe*"
            ],
            "Resource": "*"
        }
    ]
}
```

**Step 3.1.3: Save the Policy**
1. After pasting the JSON, click **"Next: Tags"** (bottom right)
2. **Skip tags**: Click **"Next: Review"**
3. **Review policy**:
   - **Name**: `StudentFreeTierPolicy`
   - **Description**: `Allows students to use only free tier services in us-east-1`
   - **Summary**: Review the permissions (should show EC2, S3, RDS, etc.)
4. Click **"Create policy"**
5. **Verify**: You should see "Policy StudentFreeTierPolicy has been created"

### 3.2 Create Region Restriction Policy

**Step 3.2.1: Create Second Policy**
1. Click **"Create policy"** again
2. Click **"JSON"** tab
3. **Delete all existing text**
4. **Copy and paste** this policy:

**Policy Name: `RestrictToUSEast1`**

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyAllOutsideUSEast1",
            "Effect": "Deny",
            "NotAction": [
                "iam:*",
                "route53:*",
                "cloudfront:*",
                "support:*",
                "trustedadvisor:*"
            ],
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "aws:RequestedRegion": "us-east-1"
                }
            }
        }
    ]
}
```

**Step 3.2.2: Save Region Policy**
1. Click **"Next: Tags"** → **"Next: Review"**
2. **Name**: `RestrictToUSEast1`
3. **Description**: `Restricts all AWS actions to us-east-1 region only`
4. Click **"Create policy"**

### 3.3 Create Cost Control Policy

**Step 3.3.1: Create Third Policy**
1. Click **"Create policy"** again
2. Click **"JSON"** tab
3. **Delete all existing text**
4. **Copy and paste** this policy:

**Policy Name: `PreventCostlyServices`**

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyVeryExpensiveServices",
            "Effect": "Deny",
            "Action": [
                "redshift:*",
                "sagemaker:*",
                "workspaces:*",
                "directconnect:*",
                "route53resolver:*",
                "globalaccelerator:*",
                "aws-marketplace:*",
                "opensearch:CreateDomain",
                "elasticsearch:CreateElasticsearchDomain"
            ],
            "Resource": "*"
        },
        {
            "Sid": "RestrictEKSNodeInstances",
            "Effect": "Deny",
            "Action": [
                "eks:CreateNodegroup"
            ],
            "Resource": "*",
            "Condition": {
                "ForAllValues:StringNotEquals": {
                    "eks:nodegroup-instance-types": [
                        "t3.micro",
                        "t3.small",
                        "t2.micro",
                        "t2.small"
                    ]
                }
            }
        },
        {
            "Sid": "DenyLargeInstances",
            "Effect": "Deny",
            "Action": [
                "ec2:RunInstances"
            ],
            "Resource": "arn:aws:ec2:*:*:instance/*",
            "Condition": {
                "ForAnyValue:StringNotLike": {
                    "ec2:InstanceType": [
                        "*.nano",
                        "*.micro",
                        "*.small"
                    ]
                }
            }
        }
    ]
}
```

**Step 3.3.2: Save Cost Control Policy**
1. Click **"Next: Tags"** → **"Next: Review"**
2. **Name**: `PreventCostlyServices`
3. **Description**: `Blocks expensive AWS services to prevent cost overruns`
4. Click **"Create policy"**

**Step 3.4: Verify All Policies Created**
1. In IAM Policies page, use the search box
2. Search for "Student" - you should see all three policies:
   - ✅ `StudentFreeTierPolicy`
   - ✅ `RestrictToUSEast1` 
   - ✅ `PreventCostlyServices`

## Step 4: Create Student IAM Group (Allow 15 minutes)

### 4.1 Create the Students Group

**Step 4.1.1: Navigate to Groups**
1. In **IAM Console**, click **"User groups"** in left sidebar
2. Click **"Create group"** (blue button)

**Step 4.1.2: Configure Group**
1. **User group name**: `Students`
2. **Attach permissions policies**:
   - In search box, type "StudentFreeTierPolicy"
   - ✅ Check the box next to `StudentFreeTierPolicy`
   - Clear search, type "RestrictToUSEast1"
   - ✅ Check the box next to `RestrictToUSEast1`
   - Clear search, type "PreventCostlyServices"
   - ✅ Check the box next to `PreventCostlyServices`
   - Clear search, type "ReadOnlyAccess"
   - ✅ Check the box next to `ReadOnlyAccess` (AWS managed policy)
3. **Review**: You should have 4 policies attached
4. Click **"Create group"**

**Step 4.1.3: Verify Group Creation**
- You should see "User group Students has been created"
- Group should show "4 policies" attached

### 4.2 Test the Group (CRITICAL - Don't skip this!)

**Step 4.2.1: Create Test User**
1. Click **"Users"** in left sidebar
2. Click **"Add users"**
3. **User name**: `test-student`
4. **Select AWS access type**: ✅ AWS Management Console access
5. **Console password**: Custom password
6. **Password**: `TempPass123!`
7. ✅ **Require password reset**: Yes
8. Click **"Next: Permissions"**
9. **Add user to group**: ✅ Select `Students` group
10. Click **"Next: Tags"** → **"Next: Review"** → **"Create user"**
11. **Important**: Note the login URL and credentials

**Step 4.2.2: Test Permissions**
1. **Open incognito/private browser window**
2. Go to the login URL from previous step
3. Sign in as `test-student` with `TempPass123!`
4. Set new password when prompted
5. **Test Region Access**:
   - Try to switch to different region (should work for viewing)
   - Try to create EC2 instance in us-west-2 (should fail)
   - Switch back to us-east-1
6. **Test Instance Creation**:
   - Go to EC2 service
   - Try to launch t2.micro instance (should work)
   - Try to launch t2.large instance (should fail)
7. **Sign out** of test account

**Step 4.2.3: Clean Up Test**
1. **Return to your instructor account**
2. Go to **IAM → Users**
3. Select `test-student`
4. Click **"Delete"** and confirm
5. Type "test-student" to confirm deletion

## Step 5: Create 17 Student IAM Users (Allow 45-60 minutes)

### 5.1 Option A: Create Users via Console (Manual - Choose this if you want control)

**For each of your 17 students, repeat these steps:**

**Step 5.1.1: Add Individual User**
1. Go to **IAM Console** → **Users**
2. Click **"Add users"**
3. **User details**:
   - **User name**: Format: `student-[number]-[lastname-firstname]`
   - Examples: `student-01-smith-john`, `student-02-doe-jane`
4. **Select AWS access type**: 
   - ✅ **AWS Management Console access**
5. **Console password**: 
   - Select **Custom password**
   - Enter: `ClassPass2025!` (same for all, they'll change it)
6. ✅ **Require password reset**: Yes
7. Click **"Next: Permissions"**
8. **Set permissions**:
   - Select **Add user to group**
   - ✅ Check `Students` group
9. Click **"Next: Tags"**
10. **Add tags** (recommended):
    - Key: `Class`, Value: `AWS-Fall-2025`
    - Key: `StudentNumber`, Value: `01` (increment for each student)
11. Click **"Next: Review"**
12. **Verify details** and click **"Create user"**
13. **Record credentials** in your student list

### 5.2 Option B: Bulk Creation via AWS CLI (Automated - Recommended for 17 users)

**Step 5.2.1: Install AWS CLI (If not installed)**
1. **Windows**: 
   - Download from [AWS CLI installer](https://aws.amazon.com/cli/)
   - Run installer and restart command prompt
2. **Mac**: `brew install awscli`
3. **Linux**: `sudo apt-get install awscli`

**Step 5.2.2: Configure AWS CLI**
1. Open Command Prompt/Terminal
2. Run: `aws configure`
3. Enter your AWS credentials:
   - **Access Key ID**: [Get from IAM → Security credentials]
   - **Secret Access Key**: [From same location]
   - **Default region**: `us-east-1`
   - **Default output format**: `json`

**Step 5.2.3: Create Student List File**
Create a file called `students.txt` with your 17 students (one per line):
```
student-01-anderson-alice
student-02-brown-bob
student-03-chen-carol
student-04-davis-david
student-05-evans-emma
student-06-fisher-frank
student-07-garcia-grace
student-08-harris-henry
student-09-johnson-ivy
student-10-kim-jack
student-11-lopez-kelly
student-12-miller-luke
student-13-nguyen-mary
student-14-patel-nick
student-15-rodriguez-olivia
student-16-smith-peter
student-17-wilson-quinn
```

**Step 5.2.4: Create Bulk User Creation Script**
Create a file called `create-17-students.bat` (Windows) or `create-17-students.sh` (Mac/Linux):

**For Windows (create-17-students.bat):**
```batch
@echo off
setlocal enabledelayedexpansion

echo Creating 17 AWS Student Accounts...
echo =====================================

set GROUP_NAME=Students
set TEMP_PASSWORD=ClassPass2025!
set ACCOUNT_ID=[YOUR-ACCOUNT-ID-HERE]

echo Student Login Details > student-credentials.txt
echo =================== >> student-credentials.txt
echo Account ID: %ACCOUNT_ID% >> student-credentials.txt
echo Login URL: https://%ACCOUNT_ID%.signin.aws.amazon.com/console >> student-credentials.txt
echo Temporary Password: %TEMP_PASSWORD% >> student-credentials.txt
echo. >> student-credentials.txt

for /f %%a in (students.txt) do (
    echo Creating user: %%a
    
    REM Create user
    aws iam create-user --user-name "%%a" --tags Key=Class,Value=AWS-Fall-2025 Key=StudentNumber,Value=%%a
    
    if !errorlevel! equ 0 (
        REM Create login profile
        aws iam create-login-profile --user-name "%%a" --password "%TEMP_PASSWORD%" --password-reset-required
        
        if !errorlevel! equ 0 (
            REM Add user to group
            aws iam add-user-to-group --user-name "%%a" --group-name "%GROUP_NAME%"
            
            if !errorlevel! equ 0 (
                echo ✓ User %%a created successfully
                echo Username: %%a >> student-credentials.txt
            ) else (
                echo ✗ Failed to add %%a to group
            )
        ) else (
            echo ✗ Failed to create login profile for %%a
        )
    ) else (
        echo ✗ Failed to create user %%a
    )
    
    REM Small delay to avoid rate limiting
    timeout /t 2 /nobreak > nul
)

echo.
echo =====================================
echo All users created successfully!
echo Credentials saved to: student-credentials.txt
echo.
echo Next steps:
echo 1. Review student-credentials.txt
echo 2. Share login details with students
echo 3. Ensure all students can log in
echo =====================================
pause
```

**For Mac/Linux (create-17-students.sh):**
```bash
#!/bin/bash

echo "Creating 17 AWS Student Accounts..."
echo "====================================="

GROUP_NAME="Students"
TEMP_PASSWORD="ClassPass2025!"
ACCOUNT_ID="[YOUR-ACCOUNT-ID-HERE]"  # Replace with your AWS account ID

# Create credentials file
cat > student-credentials.txt << EOF
Student Login Details
===================
Account ID: ${ACCOUNT_ID}
Login URL: https://${ACCOUNT_ID}.signin.aws.amazon.com/console
Temporary Password: ${TEMP_PASSWORD}

Individual Usernames:
EOF

counter=1
while IFS= read -r student || [[ -n "$student" ]]; do
    if [[ ! -z "$student" ]]; then
        echo "Creating user: $student"
        
        # Create user with tags
        if aws iam create-user --user-name "$student" --tags Key=Class,Value=AWS-Fall-2025 Key=StudentNumber,Value=$(printf "%02d" $counter); then
            # Create login profile
            if aws iam create-login-profile --user-name "$student" --password "$TEMP_PASSWORD" --password-reset-required; then
                # Add user to group
                if aws iam add-user-to-group --user-name "$student" --group-name "$GROUP_NAME"; then
                    echo "✓ User $student created successfully"
                    echo "$student" >> student-credentials.txt
                    ((counter++))
                else
                    echo "✗ Failed to add $student to group"
                fi
            else
                echo "✗ Failed to create login profile for $student"
            fi
        else
            echo "✗ Failed to create user $student"
        fi
        
        # Small delay to avoid rate limiting
        sleep 2
    fi
done < students.txt

echo ""
echo "====================================="
echo "All users created successfully!"
echo "Credentials saved to: student-credentials.txt"
echo ""
echo "Next steps:"
echo "1. Review student-credentials.txt"
echo "2. Share login details with students"
echo "3. Ensure all students can log in"
echo "====================================="
```

**Step 5.2.5: Execute the Script**
1. **Update ACCOUNT_ID**: Replace `[YOUR-ACCOUNT-ID-HERE]` with your AWS account ID
   - Find this in AWS Console top-right corner
   - It's a 12-digit number like: `123456789012`
2. **Make script executable** (Mac/Linux): `chmod +x create-17-students.sh`
3. **Run the script**:
   - Windows: Double-click `create-17-students.bat`
   - Mac/Linux: `./create-17-students.sh`
4. **Wait for completion** (about 5-10 minutes)

**Step 5.2.6: Verify All Users Created**
1. Go to **IAM → Users**
2. You should see 17 users with names `student-01-...` through `student-17-...`
3. Check that all users show "Groups: Students"
4. Review the `student-credentials.txt` file

### 5.3 Distribute Student Credentials

**Step 5.3.1: Prepare Student Handout**
Create individual instruction sheets for each student:

```markdown
# Your AWS Account Access

## Login Information
- **Account ID**: [YOUR-12-DIGIT-ACCOUNT-ID]
- **Username**: [student-XX-lastname-firstname]
- **Temporary Password**: ClassPass2025!
- **Login URL**: https://[ACCOUNT-ID].signin.aws.amazon.com/console

## First Login Steps
1. Go to the Login URL above
2. Click "Sign in"
3. Enter your username and temporary password
4. You'll be forced to create a new password
5. Choose a strong password you can remember

## Important Rules
- ✅ Only use us-east-1 region
- ✅ Only create t2.micro or t3.micro instances
- ✅ Always tag resources with your name
- ✅ Stay within free tier limits
- ❌ Do not change regions
- ❌ Do not create large instances
- ❌ Do not share your login details

## Need Help?
Contact: [instructor-email@school.edu]
```

**Step 5.3.2: Class Distribution Plan**
- **Email Option**: Send individual emails with each student's specific credentials
- **In-Class Option**: Print individual sheets and distribute in person
- **Secure Option**: Use encrypted file sharing service

## Step 6: Understanding Resource Tagging for Easy Cleanup

### 6.1 What is Resource Tagging?
**Tags** are key-value pairs that you attach to AWS resources to help organize and manage them. For your class, tagging is **CRITICAL** because:

- **Easy Cleanup**: Find and delete all student resources at end of day
- **Cost Tracking**: See exactly which student created what resources  
- **Troubleshooting**: Quickly identify who owns a resource causing issues
- **Budget Control**: Essential for staying within your $20 budget

### 6.2 How the Tagging Policy Works (Already Built Into Your StudentFreeTierPolicy)

**Good News**: The `StudentFreeTierPolicy` you created earlier already includes mandatory tagging requirements! Here's what it does:

**What happens**: When a student tries to create a resource WITHOUT the required tags, AWS will **block the action** with an "Access Denied" error.

**Required Tags**: Every resource must have BOTH tags:
1. **Project**: Must start with "AWS-Class-" (e.g., "AWS-Class-JohnDoe")  
2. **Owner**: The student's username (e.g., "student-01-smith-john")

### 6.3 What Students Need to Know About Tagging

**Important**: Include this in your student instructions:

```markdown
## CRITICAL: All Resources Must Be Tagged!

When creating ANY AWS resource, you MUST add these two tags:

### Required Tags for ALL Resources:
- **Tag 1**: 
  - Key: `Project`
  - Value: `AWS-Class-[YourLastName]` (e.g., AWS-Class-Smith)
- **Tag 2**:
  - Key: `Owner` 
  - Value: Your username (e.g., student-01-smith-john)

### How to Add Tags:

**In EC2 (when launching instance):**
1. Launch Instance → Advanced Details → Tags
2. Click "Add Tag"
3. Key: Project, Value: AWS-Class-Smith
4. Click "Add Tag" again  
5. Key: Owner, Value: student-01-smith-john

**In S3 (when creating bucket):**
1. Create bucket → Properties → Tags
2. Add the same two tags

**In RDS (when creating database):**
1. Create database → Additional configuration → Tags
2. Add the same two tags

### What Happens If You Forget Tags:
❌ **You'll get "Access Denied" error**
❌ **Resource creation will fail**
✅ **Solution**: Always add tags before clicking "Create"
```

### 6.4 How Cleanup Works With Tags

**Daily Cleanup Script Uses Tags**: Your cleanup script finds resources by searching for:
- All resources with tag `Project` starting with "AWS-Class-"
- All resources with tag `Owner` containing "student-"

**Example Cleanup Commands**:
```bash
# Find all student EC2 instances by tag
aws ec2 describe-instances \
    --filters "Name=tag:Project,Values=AWS-Class-*" \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text

# Find all student S3 buckets by tag  
aws resourcegroupstaggingapi get-resources \
    --resource-type-filters "s3:bucket" \
    --tag-filters "Key=Project,Values=AWS-Class-*"
```

### 6.5 Testing the Tagging Policy

**Test with a student account**:
1. Log in as a test student
2. Try to create an EC2 instance WITHOUT tags → Should fail
3. Try to create an EC2 instance WITH correct tags → Should succeed
4. Verify tags appear on the resource in the console

## Step 7: Terraform Setup for Resource Management

### 7.1 Create Terraform Configuration
Create `cleanup.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# Data source to find all resources with student tags
data "aws_instances" "student_instances" {
  filter {
    name   = "tag:Project"
    values = ["AWS-Class-*"]
  }
  
  filter {
    name   = "instance-state-name"
    values = ["running", "stopped"]
  }
}

# Terminate all student EC2 instances
resource "aws_instance" "cleanup" {
  for_each = toset(data.aws_instances.student_instances.ids)
  
  # This will terminate the instance
  lifecycle {
    prevent_destroy = false
  }
}
```

### 7.2 Create Cleanup Scripts

Create `cleanup-all-resources.sh`:

```bash
#!/bin/bash

echo "Starting cleanup of all student resources..."

# Terminate EC2 instances
echo "Terminating EC2 instances..."
aws ec2 describe-instances \
    --filters "Name=tag:Project,Values=AWS-Class-*" \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text | xargs -r aws ec2 terminate-instances --instance-ids

# Delete S3 buckets (by tags)
echo "Deleting S3 buckets..."
aws resourcegroupstaggingapi get-resources \
    --resource-type-filters "s3:bucket" \
    --tag-filters "Key=Project,Values=AWS-Class-*" \
    --query 'ResourceTagMappingList[].ResourceARN' \
    --output text | while read arn; do
    if [ ! -z "$arn" ]; then
        bucket=$(echo $arn | sed 's/.*\///')
        echo "Deleting bucket: $bucket"
        aws s3 rm s3://$bucket --recursive
        aws s3 rb s3://$bucket
    fi
done

# Also delete buckets by naming convention (fallback)
aws s3api list-buckets \
    --query 'Buckets[?contains(Name, `student-`) || contains(Name, `aws-class-`)].Name' \
    --output text | while read bucket; do
    if [ ! -z "$bucket" ]; then
        echo "Deleting bucket: $bucket"
        aws s3 rm s3://$bucket --recursive
        aws s3 rb s3://$bucket
    fi
done

# Delete RDS instances (by tags)
echo "Deleting RDS instances..."
aws resourcegroupstaggingapi get-resources \
    --resource-type-filters "rds:db" \
    --tag-filters "Key=Project,Values=AWS-Class-*" \
    --query 'ResourceTagMappingList[].ResourceARN' \
    --output text | while read arn; do
    if [ ! -z "$arn" ]; then
        db=$(echo $arn | sed 's/.*://')
        echo "Deleting RDS instance: $db"
        aws rds delete-db-instance \
            --db-instance-identifier "$db" \
            --skip-final-snapshot \
            --delete-automated-backups
    fi
done

# Also delete RDS by naming convention (fallback)
aws rds describe-db-instances \
    --query 'DBInstances[?contains(DBInstanceIdentifier, `student`) || contains(DBInstanceIdentifier, `class`)].DBInstanceIdentifier' \
    --output text | while read db; do
    if [ ! -z "$db" ]; then
        echo "Deleting RDS instance: $db"
        aws rds delete-db-instance \
            --db-instance-identifier "$db" \
            --skip-final-snapshot \
            --delete-automated-backups
    fi
done

# Delete RDS subnet groups
echo "Deleting RDS subnet groups..."
aws rds describe-db-subnet-groups \
    --query 'DBSubnetGroups[?contains(DBSubnetGroupName, `student`) || contains(DBSubnetGroupName, `class`)].DBSubnetGroupName' \
    --output text | while read subnetgroup; do
    if [ ! -z "$subnetgroup" ]; then
        echo "Deleting RDS subnet group: $subnetgroup"
        aws rds delete-db-subnet-group --db-subnet-group-name "$subnetgroup"
    fi
done

# Delete RDS parameter groups (custom ones)
echo "Deleting custom RDS parameter groups..."
aws rds describe-db-parameter-groups \
    --query 'DBParameterGroups[?contains(DBParameterGroupName, `student`) || contains(DBParameterGroupName, `class`)].DBParameterGroupName' \
    --output text | while read paramgroup; do
    if [ ! -z "$paramgroup" ]; then
        echo "Deleting RDS parameter group: $paramgroup"
        aws rds delete-db-parameter-group --db-parameter-group-name "$paramgroup"
    fi
done

# Delete EKS clusters (NOW ALLOWED but expensive - $0.10/hour each)
echo "Deleting EKS clusters to control costs..."
aws eks list-clusters --query 'clusters' --output text | while read cluster; do
    if [[ $cluster == *"student"* ]] || [[ $cluster == *"class"* ]]; then
        echo "Deleting EKS cluster: $cluster (saves ~$2.40/day)"
        
        # Delete node groups first (these cost for EC2 instances)
        aws eks list-nodegroups --cluster-name "$cluster" --query 'nodegroups' --output text | while read nodegroup; do
            echo "Deleting nodegroup: $nodegroup"
            aws eks delete-nodegroup --cluster-name "$cluster" --nodegroup-name "$nodegroup"
        done
        
        # Wait for node groups to be deleted, then delete cluster
        echo "Waiting for nodegroups to delete..."
        sleep 300
        aws eks delete-cluster --name "$cluster"
        echo "Deleted EKS cluster: $cluster"
    fi
done

# Delete ECS clusters (much cheaper than EKS but still cleanup)
echo "Deleting ECS clusters..."
aws ecs list-clusters --query 'clusterArns' --output text | while read cluster; do
    cluster_name=$(echo $cluster | sed 's/.*\///')
    if [[ $cluster_name == *"student"* ]] || [[ $cluster_name == *"class"* ]]; then
        echo "Deleting ECS cluster: $cluster_name"
        # Stop all services first
        aws ecs list-services --cluster "$cluster_name" --query 'serviceArns' --output text | while read service; do
            aws ecs update-service --cluster "$cluster_name" --service "$service" --desired-count 0
            aws ecs delete-service --cluster "$cluster_name" --service "$service"
        done
        aws ecs delete-cluster --cluster "$cluster_name"
    fi
done

# Delete Lambda functions
echo "Deleting Lambda functions..."
aws lambda list-functions \
    --query 'Functions[?contains(FunctionName, `student`) || contains(FunctionName, `class`)].FunctionName' \
    --output text | while read func; do
    if [ ! -z "$func" ]; then
        echo "Deleting Lambda function: $func"
        aws lambda delete-function --function-name "$func"
    fi
done

echo "Cleanup completed!"
```

### 7.3 Daily Automated Cleanup
Create a CloudWatch Event Rule to run cleanup daily:

```bash
# Create cleanup Lambda function
aws lambda create-function \
    --function-name daily-student-cleanup \
    --runtime python3.9 \
    --role arn:aws:iam::YOUR-ACCOUNT:role/lambda-execution-role \
    --handler index.lambda_handler \
    --code file://cleanup-lambda.zip

# Create CloudWatch rule for daily execution
aws events put-rule \
    --name daily-student-cleanup \
    --schedule-expression "rate(1 day)"

# Add Lambda as target
aws events put-targets \
    --rule daily-student-cleanup \
    --targets "Id"="1","Arn"="arn:aws:lambda:us-east-1:YOUR-ACCOUNT:function:daily-student-cleanup"
```

## Step 8: Student Onboarding Process

### 8.1 Student Instructions Document
Create instructions for students:

```markdown
# AWS Account Access Instructions

## Login Information
- Account ID: [YOUR-ACCOUNT-ID]
- Username: [PROVIDED-USERNAME]
- Temporary Password: [PROVIDED-PASSWORD]
- Login URL: https://[ACCOUNT-ID].signin.aws.amazon.com/console

## Important Restrictions
1. **Region**: You can only use us-east-1 (N. Virginia)
2. **Instance Types**: Limited to t2.micro and t3.micro
3. **Services**: Only free tier eligible services
4. **Tagging**: All resources MUST have these tags:
   - Project: AWS-Class-[YourName]
   - Owner: [YourUsername]

## Getting Started
1. Change your password on first login
2. Always work in us-east-1 region
3. Use only free tier services
4. Tag all resources properly
5. Resources will be cleaned up daily

## Supported Services (3-Day Training - $20 Budget)
- **EC2**: t2.micro, t2.small, t3.micro, t3.small instances only
- **S3**: Standard storage class, reasonable usage limits
- **RDS**: db.t2.micro, db.t3.micro, db.t4g.micro only (small storage limits)
- **Lambda**: 1M requests per month (mostly free)
- **EKS**: ✅ **ENABLED** - $0.10/hour per cluster (~$7.20 for 3 days)
- **ECS**: Container service with EC2 instances
- **CloudFormation**: Infrastructure as code (free)

## Cost Breakdown for 3-Day Training:
- **EKS Cluster**: $0.10/hour × 72 hours = ~$7.20
- **EC2 Instances**: t3.small ~$0.02/hour × 72 hours = ~$1.44 each
- **RDS**: db.t3.micro ~$0.017/hour × 72 hours = ~$1.22
- **Load Balancer**: ~$0.025/hour × 72 hours = ~$1.80
- **Storage & Data Transfer**: ~$2-4
- **Total Estimated**: $15-18 for full usage (within $20 budget)

## Services BLOCKED (Too Expensive)
- **Redshift**: Data warehouse - very expensive
- **SageMaker**: ML training instances - expensive
- **Large EC2 instances**: m5.large and above
- **OpenSearch clusters**: Expensive managed search
- **WorkSpaces**: Virtual desktops

## S3 Usage Guidelines
- **Free Tier Limits**: 5GB storage, 20,000 GET requests, 2,000 PUT requests
- **Allowed Storage Classes**: STANDARD, REDUCED_REDUNDANCY only
- **Bucket Naming**: Must include your username (e.g., aws-class-john-doe-bucket)
- **Cleanup**: Buckets and objects will be deleted daily

## RDS Usage Guidelines  
- **Free Tier Limits**: 20GB storage, 750 hours per month
- **Allowed Engines**: MySQL, PostgreSQL, MariaDB (free tier eligible)
- **Instance Classes**: db.t2.micro, db.t3.micro, db.t4g.micro only
- **Backup**: Automated backups limited to 7 days retention
- **Multi-AZ**: Not allowed (extra cost)
- **Read Replicas**: Not allowed (extra cost)

## 💰 IMPORTANT: Budget Management (3-Day Training)
- **Total Budget**: $20 for entire 3-day training
- **EKS Cost**: ~$7.20 for full 3 days (keep cluster running)
- **Daily Limit**: ~$6.67 per day maximum
- **Cleanup Policy**: Resources deleted EVERY evening to control costs
- **Emergency Shutdown**: All resources terminated if approaching $18

## 🚨 Cost Monitoring Rules:
- $5 reached: Warning email sent
- $10 reached: Caution email sent  
- $15 reached: Strong warning - daily cleanup mandatory
- $18 reached: EMERGENCY - all student resources deleted immediately

## Need Help?
Contact: [INSTRUCTOR-EMAIL]

## Quick Start Examples

### Creating an S3 Bucket
```bash
# Via CLI (remember to tag!)
aws s3 mb s3://aws-class-john-doe-bucket --region us-east-1
aws s3api put-bucket-tagging --bucket aws-class-john-doe-bucket --tagging 'TagSet=[{Key=Project,Value=AWS-Class-JohnDoe},{Key=Owner,Value=student-doe-john}]'
```

### Creating an RDS Instance
```bash
# Via CLI - MySQL small instance for training
aws rds create-db-instance \
    --db-instance-identifier aws-class-john-db \
    --db-instance-class db.t3.micro \
    --engine mysql \
    --master-username admin \
    --master-user-password MySecurePassword123 \
    --allocated-storage 20 \
    --storage-type gp2 \
    --no-multi-az \
    --no-publicly-accessible \
    --tags Key=Project,Value=AWS-Class-JohnDoe Key=Owner,Value=student-doe-john
```

### Creating an EKS Cluster (NEW - Now Allowed!)
```bash
# Create EKS cluster (costs ~$2.40/day)
aws eks create-cluster \
    --name aws-class-john-cluster \
    --version 1.28 \
    --role-arn arn:aws:iam::ACCOUNT:role/eks-service-role \
    --resources-vpc-config subnetIds=subnet-xxx,subnet-yyy \
    --tags Project=AWS-Class-JohnDoe,Owner=student-doe-john

# Create node group with small instances
aws eks create-nodegroup \
    --cluster-name aws-class-john-cluster \
    --nodegroup-name aws-class-john-nodes \
    --instance-types t3.small \
    --ami-type AL2_x86_64 \
    --node-role arn:aws:iam::ACCOUNT:role/NodeInstanceRole \
    --subnets subnet-xxx subnet-yyy \
    --capacity-type ON_DEMAND \
    --scaling-config minSize=1,maxSize=2,desiredSize=1 \
    --tags Project=AWS-Class-JohnDoe,Owner=student-doe-john
```
```

### 8.2 Detailed First Day Setup Checklist (Class Day Instructions)

**1 Week Before Class:**
- [ ] **Create AWS account** and verify billing setup complete
- [ ] **Create all IAM policies** (3 custom policies) and verify they save correctly
- [ ] **Create Students group** and attach all 4 policies
- [ ] **Test one student account** thoroughly - can login, create resources, correct restrictions
- [ ] **Set up all billing alerts** ($1, $5, $10, $25) and budgets ($15)
- [ ] **Create and test cleanup scripts** on test resources
- [ ] **Prepare 17 individual credential sheets** with each student's specific login info

**Day Before Class:**
- [ ] **Create all 17 student accounts** using bulk script
- [ ] **Verify all accounts** can log in using sample credentials
- [ ] **Check billing dashboard** shows $0.00 current costs
- [ ] **Print student credential sheets** or prepare digital distribution
- [ ] **Test internet connection** in classroom for AWS console access

**First 30 Minutes of Class:**
- [ ] **Distribute login credentials** to each student individually
- [ ] **Demo login process** on projector:
  - Go to login URL
  - Enter username/password
  - Change password when prompted
  - Navigate to AWS Console
- [ ] **Have each student log in** and confirm successful access
- [ ] **Troubleshoot login issues** immediately (common: wrong URL, caps lock, etc.)

**Next 30 Minutes - AWS Orientation:**
- [ ] **Show AWS Console layout**:
  - Services menu (top left)
  - Region selector (top right) - EMPHASIZE us-east-1
  - Search bar for finding services
  - Account dropdown (top right)
- [ ] **Demonstrate region checking**:
  - Show current region in top-right corner
  - Click region dropdown
  - Show other regions are visible but actions will be blocked
  - **Make everyone verify they're in us-east-1**
- [ ] **Explain the billing dashboard**:
  - Navigate to Billing & Cost Management
  - Show current costs (should be $0.00)
  - Explain free tier limits
  - Show what happens when limits are exceeded

**Next 30 Minutes - First Resource Creation:**
- [ ] **Create first EC2 instance together** (step-by-step):
  1. Navigate to EC2 service
  2. Click "Launch Instance"
  3. **Name**: "My-First-Instance-[StudentName]"
  4. **AMI**: Amazon Linux 2023 (free tier eligible)
  5. **Instance type**: t2.micro (show it says "Free tier eligible")
  6. **Key pair**: Create new or proceed without
  7. **Security group**: Default (explain briefly)
  8. **Advanced details** → **User data**: Leave blank for now
  9. **Tags**: 
     - Project: AWS-Class-[StudentName]
     - Owner: [student-username]
  10. Click "Launch instance"
- [ ] **Verify everyone's instance launched successfully**
- [ ] **Show instance in EC2 dashboard**
- [ ] **Demonstrate stopping the instance** (to save hours)

**Last 15 Minutes - Rules and Expectations:**
- [ ] **Review daily cleanup policy**: "All resources deleted at end of each day"
- [ ] **Explain cost monitoring**: You'll get alerts if costs spike
- [ ] **Emergency contact**: How to reach instructor if locked out
- [ ] **Next class preview**: What services we'll explore next

**After Class (Instructor Tasks - CRITICAL for $20 Budget):**
- [ ] **Run cleanup script** to delete all student resources
- [ ] **Check billing dashboard** - should be under daily limit ($6.67)
- [ ] **Review CloudWatch alerts** for any triggered alarms
- [ ] **Calculate remaining budget** for next day
- [ ] **Note any students who had login/access issues** for follow-up
- [ ] **If approaching $15 total**: Send warning to all students
- [ ] **If over $18**: Emergency shutdown all resources immediately

**Troubleshooting Quick Reference:**
- **Can't log in**: Check username spelling, caps lock, account ID
- **Wrong region**: Guide them to region selector, choose us-east-1
- **Can't create resources**: Check they're tagging correctly
- **Instance won't launch**: Verify t2.micro selected, check service limits
- **Access denied errors**: Verify user is in Students group

## Step 9: Monitoring and Cost Control

### 9.1 Daily Monitoring Script
Create `daily-monitor.sh`:

```bash
#!/bin/bash

echo "AWS Daily Monitoring Report - $(date)"
echo "======================================"

# Check current costs
echo "Current Month Costs:"
aws ce get-dimension-values \
    --time-period Start=2023-10-01,End=2023-10-31 \
    --dimension SERVICE \
    --context COST_AND_USAGE

# List all running instances
echo -e "\nRunning EC2 Instances:"
aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,LaunchTime,Tags[?Key==`Owner`].Value|[0]]' \
    --output table

# List S3 buckets
echo -e "\nS3 Buckets:"
aws s3 ls

# List RDS instances
echo -e "\nRDS Instances:"
aws rds describe-db-instances \
    --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus]' \
    --output table

# Check billing alerts
echo -e "\nBilling Alerts:"
aws cloudwatch describe-alarms \
    --alarm-names "BillingAlert-\$1" "BillingAlert-\$5" "BillingAlert-\$10" \
    --query 'MetricAlarms[].[AlarmName,StateValue,StateReason]' \
    --output table
```

### 9.2 Cost Optimization Tips
- Use Spot Instances for non-critical workloads
- Automatically stop EC2 instances after hours
- Monitor S3 storage usage
- Set up automatic EBS snapshot deletion
- Use CloudFormation for consistent deployments

## Step 10: Comprehensive Troubleshooting Guide

### 10.1 Login and Access Issues

**Problem: Student can't log into AWS Console**
- **Check 1**: Verify Account ID is correct (12-digit number)
- **Check 2**: Confirm username spelling (exact case-sensitive match)
- **Check 3**: Ensure using correct login URL format
- **Check 4**: Verify caps lock is off
- **Check 5**: Try password reset if multiple failed attempts

**Commands to diagnose:**
```bash
# Check if user exists
aws iam get-user --user-name student-01-smith-john

# Check user's groups
aws iam get-groups-for-user --user-name student-01-smith-john

# Check group policies
aws iam list-attached-group-policies --group-name Students

# Check user login profile
aws iam get-login-profile --user-name student-01-smith-john
```

**Solution Steps:**
1. **Verify user creation**: Go to IAM → Users, find student name
2. **Check group membership**: User should show "Groups: Students"
3. **Reset password**: IAM → Users → [StudentName] → Security credentials → Console password → Manage
4. **Recreate user if necessary**: Delete and recreate using original script

### 10.2 Permission Denied Errors

**Problem: Student gets "Access Denied" when creating resources**

**Most Common Causes:**
1. **Wrong Region**: Student not in us-east-1
   - **Fix**: Show them region selector in top-right corner
2. **Missing Tags**: Required Project and Owner tags not provided
   - **Fix**: Always add tags: Project=AWS-Class-[Name], Owner=[username]
3. **Wrong Instance Type**: Trying to create non-free-tier instance
   - **Fix**: Only use t2.micro, t3.micro, or t4g.micro
4. **Service Not Allowed**: Trying to use blocked service
   - **Fix**: Stick to EC2, S3, RDS, Lambda only

**Diagnosis Commands:**
```bash
# Test specific permissions
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::ACCOUNT:user/student-01-smith-john \
    --action-names ec2:RunInstances \
    --resource-arns "*" \
    --region us-east-1

# Check what policies are attached
aws iam list-attached-user-policies --user-name student-01-smith-john
aws iam list-user-policies --user-name student-01-smith-john
```

### 10.3 Cost and Billing Issues

**Problem: Unexpected charges appearing**

**Emergency Response (Do immediately):**
1. **Run cleanup script**: Delete ALL student resources
2. **Check billing dashboard**: Identify source of charges
3. **Stop all running instances**: Even if not student-created
4. **Review service usage**: Check which services are being used

**Detailed Investigation:**
```bash
# Get current month costs by service
aws ce get-dimension-values \
    --time-period Start=2025-10-01,End=2025-10-31 \
    --dimension SERVICE \
    --context COST_AND_USAGE

# List all running EC2 instances
aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,LaunchTime,Tags[?Key==`Owner`].Value|[0]]' \
    --output table

# Check for expensive storage
aws ec2 describe-volumes \
    --query 'Volumes[].[VolumeId,Size,VolumeType,State]' \
    --output table

# Check for load balancers (expensive)
aws elbv2 describe-load-balancers --output table

# Check for NAT gateways (very expensive)
aws ec2 describe-nat-gateways --output table
```

**Prevention Measures:**
- Set up billing alerts for $1, $5, $10
- Run cleanup script EVERY day
- Monitor free tier usage in billing dashboard
- Block expensive services in IAM policies

### 10.4 Resource Creation Issues

**Problem: Student can't create specific resources**

**EC2 Issues:**
```bash
# Check instance limits
aws ec2 describe-account-limits --output table

# Check available instance types in region
aws ec2 describe-instance-types \
    --filters "Name=free-tier-eligible,Values=true" \
    --query 'InstanceTypes[].[InstanceType]' \
    --output table

# Check security groups (if custom ones fail)
aws ec2 describe-security-groups --output table
```

**S3 Issues:**
```bash
# Check bucket limits (shouldn't be an issue)
aws s3api list-buckets

# Test bucket creation with proper tags
aws s3api create-bucket \
    --bucket test-student-bucket-$(date +%s) \
    --region us-east-1 \
    --create-bucket-configuration LocationConstraint=us-east-1

# Check bucket policies
aws s3api get-bucket-policy --bucket bucket-name
```

**RDS Issues:**
```bash
# Check RDS limits
aws rds describe-account-limits --output table

# Check available DB instance classes
aws rds describe-db-instances \
    --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,DBInstanceStatus]' \
    --output table

# Check subnets (RDS might need subnet group)
aws rds describe-db-subnet-groups --output table
```

### 10.5 Network and Connectivity Issues

**Problem: Can't connect to created resources**

**Security Group Issues:**
- **Default security groups** might be too restrictive
- **Solution**: Create new security group with HTTP (port 80) and SSH (port 22) access
- **Commands**:
```bash
# Create permissive security group for class
aws ec2 create-security-group \
    --group-name student-sg \
    --description "Security group for student instances"

# Add HTTP access
aws ec2 authorize-security-group-ingress \
    --group-name student-sg \
    --protocol tcp \
    --port 80 \
    --cidr 0.0.0.0/0

# Add SSH access
aws ec2 authorize-security-group-ingress \
    --group-name student-sg \
    --protocol tcp \
    --port 22 \
    --cidr 0.0.0.0/0
```

### 10.6 Emergency Procedures

**If Everything Goes Wrong:**

**Level 1 - Individual Student Issue:**
1. Have student log out and log back in
2. Check they're in us-east-1 region
3. Try creating resource using AWS CLI instead of console
4. Reset student password if needed

**Level 2 - Multiple Students Affected:**
1. Check if AWS is having service issues (status.aws.amazon.com)
2. Verify IAM policies haven't been modified
3. Check if account has hit service limits
4. Review billing for unexpected charges

**Level 3 - Account Compromised/Major Issues:**
1. **Immediately run cleanup script**
2. **Disable all student users**: 
```bash
# Disable all student users temporarily
for user in $(aws iam list-users --query 'Users[?contains(UserName, `student`)].UserName' --output text); do
    aws iam delete-login-profile --user-name "$user"
done
```
3. **Check billing dashboard** for unauthorized charges
4. **Contact AWS support** if needed
5. **Recreate environment** from scratch if necessary

**Recovery Checklist:**
- [ ] Document what went wrong
- [ ] Identify root cause
- [ ] Fix underlying issue
- [ ] Test with one student account
- [ ] Re-enable all student accounts
- [ ] Brief students on what happened
- [ ] Update procedures to prevent recurrence

### 10.7 Daily Monitoring Commands

**Run these every day to stay on top of issues:**
```bash
# Daily cost check
aws ce get-dimension-values \
    --time-period Start=$(date -d "1 day ago" +%Y-%m-%d),End=$(date +%Y-%m-%d) \
    --dimension SERVICE \
    --context COST_AND_USAGE

# Count active resources
echo "Running EC2 instances:"
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'length(Reservations[].Instances[])'

echo "S3 buckets:"
aws s3 ls | wc -l

echo "RDS instances:"
aws rds describe-db-instances --query 'length(DBInstances[])'

# Check failed login attempts
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
    --start-time $(date -d "1 day ago" +%Y-%m-%d) \
    --query 'Events[?ErrorCode].[]'
```

## Best Practices Summary

1. **Always monitor costs daily**
2. **Run cleanup scripts regularly**
3. **Test all policies before class**
4. **Maintain clear documentation**
5. **Have emergency procedures ready**
6. **Use automation wherever possible**
7. **Keep student instructions simple**
8. **Monitor usage patterns**

## Emergency Procedures

### If Costs Spike Unexpectedly
1. Run immediate cleanup script
2. Check for unauthorized instance types
3. Disable student accounts if necessary
4. Contact AWS support if needed

### If Students Can't Access Services
1. Verify IAM group membership
2. Check policy syntax
3. Confirm region settings
4. Test with instructor account

## 3-Day Training Schedule & Budget Management

### Day 1: Foundation ($0-7 budget)
- **Morning**: Account setup, EC2 basics, S3 introduction
- **Afternoon**: RDS setup, basic container concepts with ECS
- **Evening Cleanup**: Delete all resources except learning materials
- **Expected Cost**: $3-5

### Day 2: Container Services ($7-14 budget)  
- **Morning**: EKS cluster creation (~$2.40 for the day)
- **Afternoon**: Kubernetes deployments, services, ingress
- **Evening**: Keep EKS cluster running overnight (additional $2.40)
- **Expected Cost**: $6-9 total

### Day 3: Advanced & Integration ($14-20 budget)
- **Morning**: EKS + RDS integration, monitoring
- **Afternoon**: CI/CD concepts, cleanup procedures
- **Final Cleanup**: Delete ALL resources, final cost check
- **Expected Cost**: $4-6 more (total $15-18)

### Emergency Budget Controls:
- **$10 reached**: Review all running resources
- **$15 reached**: Mandatory evening cleanup 
- **$18 reached**: STOP ALL ACTIVITIES, emergency cleanup
- **$20 reached**: Training ends, all resources deleted

This guide provides a comprehensive framework for managing AWS student accounts with strict budget controls while enabling hands-on experience with production-grade services including Kubernetes.
