# Lab 1: Your First CloudFormation Stack
## Hands-On Practice - Beginner Level

---

# Lab Overview

In this lab, you will:
1. Create your first CloudFormation template
2. Deploy a stack using AWS Console
3. Deploy a stack using AWS CLI
4. Update and delete a stack

**Time:** 30-45 minutes
**Level:** Beginner
**Cost:** Minimal (uses free tier eligible resources)

---

# Prerequisites

1. AWS Account with console access
2. AWS CLI installed and configured
3. Text editor (VS Code recommended)
4. Basic understanding of YAML

## Verify AWS CLI

```bash
# Check AWS CLI version
aws --version

# Verify credentials
aws sts get-caller-identity

# Should return your account ID and user ARN
```

---

# Exercise 1: Create S3 Bucket Stack

## Template: basic-s3.yaml

Create file `templates/basic-s3.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Lab 1 - Basic S3 Bucket Stack"

Parameters:
  Environment:
    Type: String
    Default: "dev"
    AllowedValues:
      - "dev"
      - "staging"
      - "prod"
    Description: "Deployment environment"

  BucketNamePrefix:
    Type: String
    Default: "myapp"
    Description: "Prefix for the bucket name"
    MinLength: 3
    MaxLength: 20

Resources:
  # S3 Bucket
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${BucketNamePrefix}-${Environment}-${AWS::AccountId}-data"
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation
        - Key: StackName
          Value: !Ref "AWS::StackName"

  # Versioned Bucket
  VersionedBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${BucketNamePrefix}-${Environment}-${AWS::AccountId}-versioned"
      VersioningConfiguration:
        Status: Enabled
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation

Outputs:
  DataBucketName:
    Description: "Name of the data bucket"
    Value: !Ref DataBucket
    Export:
      Name: !Sub "${AWS::StackName}-DataBucketName"

  DataBucketArn:
    Description: "ARN of the data bucket"
    Value: !GetAtt DataBucket.Arn

  VersionedBucketName:
    Description: "Name of the versioned bucket"
    Value: !Ref VersionedBucket

  VersionedBucketArn:
    Description: "ARN of the versioned bucket"
    Value: !GetAtt VersionedBucket.Arn
```

---

# Exercise 2: Deploy Using AWS Console

## Step-by-Step Instructions

### 1. Open CloudFormation Console

1. Sign in to AWS Management Console
2. Navigate to **CloudFormation** service
3. Ensure you're in the desired region (e.g., us-east-1)

### 2. Create Stack

1. Click **Create stack** → **With new resources (standard)**
2. Select **Upload a template file**
3. Click **Choose file** and select `basic-s3.yaml`
4. Click **Next**

### 3. Specify Stack Details

```
Stack name: lab1-basic-s3

Parameters:
  Environment: dev
  BucketNamePrefix: myapp
```

4. Click **Next**

### 4. Configure Stack Options

Leave defaults, scroll down and click **Next**

### 5. Review and Create

1. Review all settings
2. Acknowledge capabilities (if shown)
3. Click **Create stack**

### 6. Monitor Stack Creation

1. Watch the **Events** tab for progress
2. Wait for stack status to become **CREATE_COMPLETE**
3. Check the **Outputs** tab for bucket names

### 7. Verify Resources

1. Go to **S3 Console**
2. Verify both buckets exist
3. Check tags on the buckets

---

# Exercise 3: Deploy Using AWS CLI

## Step 1: Validate Template

```bash
# Validate template syntax
aws cloudformation validate-template \
  --template-body file://templates/basic-s3.yaml
```

Expected output:
```json
{
    "Parameters": [
        {
            "ParameterKey": "Environment",
            "DefaultValue": "dev",
            "Description": "Deployment environment"
        },
        {
            "ParameterKey": "BucketNamePrefix",
            "DefaultValue": "myapp",
            "Description": "Prefix for the bucket name"
        }
    ],
    "Description": "Lab 1 - Basic S3 Bucket Stack"
}
```

## Step 2: Deploy Stack

```bash
# Deploy with default parameters
aws cloudformation deploy \
  --stack-name lab1-basic-s3-cli \
  --template-file templates/basic-s3.yaml \
  --capabilities CAPABILITY_IAM

# Deploy with custom parameters
aws cloudformation deploy \
  --stack-name lab1-basic-s3-prod \
  --template-file templates/basic-s3.yaml \
  --parameter-overrides Environment=prod BucketNamePrefix=mycompany \
  --capabilities CAPABILITY_IAM
```

## Step 3: Check Stack Status

```bash
# List all stacks
aws cloudformation list-stacks \
  --stack-status-filter CREATE_COMPLETE

# Describe specific stack
aws cloudformation describe-stacks \
  --stack-name lab1-basic-s3-cli

# Get stack outputs
aws cloudformation describe-stacks \
  --stack-name lab1-basic-s3-cli \
  --query "Stacks[0].Outputs"
```

## Step 4: View Stack Resources

```bash
# List stack resources
aws cloudformation list-stack-resources \
  --stack-name lab1-basic-s3-cli

# Get specific resource
aws cloudformation describe-stack-resource \
  --stack-name lab1-basic-s3-cli \
  --logical-resource-id DataBucket
```

---

# Exercise 4: Update Stack

## Step 1: Modify Template

Update `templates/basic-s3.yaml` to add lifecycle configuration:

```yaml
Resources:
  # S3 Bucket with lifecycle rules
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${BucketNamePrefix}-${Environment}-${AWS::AccountId}-data"
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      # NEW: Add lifecycle configuration
      LifecycleConfiguration:
        Rules:
          - Id: DeleteOldVersions
            Status: Enabled
            NoncurrentVersionExpiration:
              NoncurrentDays: 30
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation
        - Key: StackName
          Value: !Ref "AWS::StackName"
        - Key: Project  # NEW tag
          Value: CloudFormationLab

  # ... rest of template
```

## Step 2: Preview Changes

```bash
# Create change set
aws cloudformation create-change-set \
  --stack-name lab1-basic-s3-cli \
  --change-set-name add-lifecycle \
  --template-body file://templates/basic-s3.yaml

# Wait for change set to be created
aws cloudformation wait change-set-create-complete \
  --stack-name lab1-basic-s3-cli \
  --change-set-name add-lifecycle

# View changes
aws cloudformation describe-change-set \
  --stack-name lab1-basic-s3-cli \
  --change-set-name add-lifecycle
```

Expected output:
```json
{
    "Changes": [
        {
            "Type": "Resource",
            "ResourceChange": {
                "Action": "Modify",
                "LogicalResourceId": "DataBucket",
                "PhysicalResourceId": "myapp-dev-123456789012-data",
                "Replacement": "False",
                "Scope": ["Properties"],
                "Details": [
                    {
                        "Target": {
                            "Attribute": "Properties",
                            "Name": "LifecycleConfiguration"
                        }
                    }
                ]
            }
        }
    ]
}
```

## Step 3: Execute Change Set

```bash
# Execute the change set
aws cloudformation execute-change-set \
  --stack-name lab1-basic-s3-cli \
  --change-set-name add-lifecycle

# Wait for update to complete
aws cloudformation wait stack-update-complete \
  --stack-name lab1-basic-s3-cli
```

## Alternative: Direct Update

```bash
# Update stack directly (bypasses change set preview)
aws cloudformation deploy \
  --stack-name lab1-basic-s3-cli \
  --template-file templates/basic-s3.yaml \
  --parameter-overrides Environment=dev BucketNamePrefix=myapp
```

---

# Exercise 5: Delete Stack

## Using Console

1. Go to CloudFormation Console
2. Select the stack `lab1-basic-s3`
3. Click **Delete**
4. Confirm deletion
5. Watch **Events** tab for deletion progress

## Using CLI

```bash
# Delete stack
aws cloudformation delete-stack \
  --stack-name lab1-basic-s3-cli

# Wait for deletion
aws cloudformation wait stack-delete-complete \
  --stack-name lab1-basic-s3-cli

# Verify deletion
aws cloudformation describe-stacks \
  --stack-name lab1-basic-s3-cli 2>&1
# Should show error: Stack does not exist
```

---

# Exercise 6: VPC Stack

## Template: basic-vpc.yaml

Create file `templates/basic-vpc.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Lab 1 - Basic VPC Stack"

Parameters:
  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
    Description: "CIDR block for VPC"
    AllowedPattern: "^([0-9]{1,3}\\.){3}[0-9]{1,3}/[0-9]{1,2}$"

  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

Resources:
  # VPC
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"
        - Key: Environment
          Value: !Ref Environment

  # Internet Gateway
  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-igw"

  # Attach IGW to VPC
  InternetGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  # Public Subnet 1
  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: !Select [0, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-1"
        - Key: Environment
          Value: !Ref Environment

  # Public Subnet 2
  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: !Select [1, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-2"

  # Public Route Table
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-rt"

  # Route to Internet
  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: InternetGatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref InternetGateway

  # Associate subnets with route table
  PublicSubnet1RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet1
      RouteTableId: !Ref PublicRouteTable

  PublicSubnet2RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet2
      RouteTableId: !Ref PublicRouteTable

Outputs:
  VpcId:
    Description: "VPC ID"
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"

  VpcCidr:
    Description: "VPC CIDR Block"
    Value: !Ref VpcCidr

  PublicSubnetIds:
    Description: "Public Subnet IDs"
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnetIds"

  PublicSubnet1Id:
    Description: "Public Subnet 1 ID"
    Value: !Ref PublicSubnet1
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnet1Id"

  PublicSubnet2Id:
    Description: "Public Subnet 2 ID"
    Value: !Ref PublicSubnet2
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnet2Id"
```

## Deploy VPC Stack

```bash
# Validate template
aws cloudformation validate-template \
  --template-body file://templates/basic-vpc.yaml

# Deploy
aws cloudformation deploy \
  --stack-name lab1-basic-vpc \
  --template-file templates/basic-vpc.yaml \
  --parameter-overrides Environment=dev VpcCidr=10.0.0.0/16

# View outputs
aws cloudformation describe-stacks \
  --stack-name lab1-basic-vpc \
  --query "Stacks[0].Outputs"
```

---

# Exercise 7: Security Group Stack

## Template: security-groups.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Lab 1 - Security Groups"

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "VPC ID"

  Environment:
    Type: String
    Default: "dev"

Resources:
  # Web Security Group
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Web server security group"
      GroupName: !Sub "${AWS::StackName}-web-sg"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: "0.0.0.0/0"
          Description: "HTTP from anywhere"
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: "0.0.0.0/0"
          Description: "HTTPS from anywhere"
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: "0.0.0.0/0"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web-sg"
        - Key: Environment
          Value: !Ref Environment

  # App Security Group
  AppSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Application server security group"
      GroupName: !Sub "${AWS::StackName}-app-sg"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          SourceSecurityGroupId: !Ref WebSecurityGroup
          Description: "From web tier"
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: "0.0.0.0/0"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-app-sg"

  # Database Security Group
  DBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Database security group"
      GroupName: !Sub "${AWS::StackName}-db-sg"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          SourceSecurityGroupId: !Ref AppSecurityGroup
          Description: "MySQL from app tier"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-db-sg"

Outputs:
  WebSecurityGroupId:
    Value: !Ref WebSecurityGroup
    Export:
      Name: !Sub "${AWS::StackName}-WebSecurityGroupId"

  AppSecurityGroupId:
    Value: !Ref AppSecurityGroup
    Export:
      Name: !Sub "${AWS::StackName}-AppSecurityGroupId"

  DBSecurityGroupId:
    Value: !Ref DBSecurityGroup
    Export:
      Name: !Sub "${AWS::StackName}-DBSecurityGroupId"
```

## Deploy Security Group Stack

```bash
# Get VPC ID from previous stack
VPC_ID=$(aws cloudformation describe-stacks \
  --stack-name lab1-basic-vpc \
  --query "Stacks[0].Outputs[?OutputKey=='VpcId'].OutputValue" \
  --output text)

# Deploy security groups
aws cloudformation deploy \
  --stack-name lab1-security-groups \
  --template-file templates/security-groups.yaml \
  --parameter-overrides VpcId=$VPC_ID Environment=dev
```

---

# Troubleshooting Common Issues

## Issue 1: Bucket Already Exists

```
Error: myapp-dev-123456789012-data already exists
```

**Solution:** S3 bucket names are globally unique. Change the bucket name prefix:

```bash
aws cloudformation deploy \
  --stack-name lab1-basic-s3 \
  --template-file templates/basic-s3.yaml \
  --parameter-overrides BucketNamePrefix=uniqueprefix
```

## Issue 2: Stack Already Exists

```
Error: Stack lab1-basic-s3 already exists
```

**Solution:** Delete the existing stack or use a different name:

```bash
# Option 1: Delete existing stack
aws cloudformation delete-stack --stack-name lab1-basic-s3

# Option 2: Use different name
aws cloudformation deploy \
  --stack-name lab1-basic-s3-new \
  --template-file templates/basic-s3.yaml
```

## Issue 3: Insufficient Permissions

```
Error: User is not authorized to perform: cloudformation:CreateStack
```

**Solution:** Ensure your IAM user/role has CloudFormation permissions:

```json
{
  "Effect": "Allow",
  "Action": [
    "cloudformation:*"
  ],
  "Resource": "*"
}
```

## Issue 4: Template Validation Error

```
Error: Template format error: Unresolved resource dependencies
```

**Solution:** Check for:
- Typos in logical IDs
- Missing `!Ref` or `!GetAtt`
- Circular dependencies

```bash
# Validate template locally
aws cloudformation validate-template \
  --template-body file://templates/basic-s3.yaml
```

---

# Lab Summary

## What You Learned

| Task | Command | Purpose |
|------|---------|---------|
| Validate | `aws cloudformation validate-template` | Check template syntax |
| Deploy | `aws cloudformation deploy` | Create/update stack |
| Describe | `aws cloudformation describe-stacks` | View stack details |
| List | `aws cloudformation list-stacks` | List all stacks |
| Delete | `aws cloudformation delete-stack` | Remove stack |

## Key Takeaways

1. **Templates define infrastructure as code**
   - YAML format is human-readable
   - Parameters make templates reusable
   - Outputs provide valuable information

2. **Stacks manage resources as a unit**
   - Create, update, delete together
   - Track status and events
   - Rollback on failure

3. **Change Sets preview updates**
   - See what will change
   - Review before execution
   - Production best practice

4. **AWS CLI enables automation**
   - Script deployments
   - Integrate with CI/CD
   - Manage multiple environments

---

# Cleanup

```bash
# Delete all lab stacks
aws cloudformation delete-stack --stack-name lab1-security-groups
aws cloudformation delete-stack --stack-name lab1-basic-vpc
aws cloudformation delete-stack --stack-name lab1-basic-s3
aws cloudformation delete-stack --stack-name lab1-basic-s3-prod

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name lab1-basic-vpc
```

---

# Next Steps

Continue to `07-lab-nested-stacks.md` to learn about nested stacks and cross-stack references.
