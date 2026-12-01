# EC2 Basic Stack - Complete Guide
## Using Existing VPC with CloudFormation

---

# Overview

ဤ guide တွင် existing VPC ကို အသုံးပြုပြီး EC2 instance တစ်ခု တည်ဆောက်နည်းကို ရှင်းပြပါမည်။

## Architecture

```
                    Existing VPC (vpc-12345)
                    ┌─────────────────────────────────┐
                    │                                 │
                    │  ┌─────────────┐                │
                    │  │  Subnet     │                │
                    │  │  (Public)   │                │
                    │  │             │                │
                    │  │  ┌───────┐  │                │
                    │  │  │  EC2  │  │                │
                    │  │  │       │  │                │
                    │  │  └───────┘  │                │
                    │  │             │                │
                    │  └─────────────┘                │
                    │                                 │
                    └─────────────────────────────────┘
```

---

# Prerequisites

## 1. Existing VPC Information

EC2 instance တည်ဆောက်ရန် အောက်ပါ information များ လိုအပ်ပါသည်:

| Information | Description | Example |
|-------------|-------------|---------|
| VPC ID | VPC identifier | `vpc-0abc123def456` |
| Subnet ID | Subnet for EC2 | `subnet-0abc123def456` |
| Security Group ID | Security group | `sg-0abc123def456` |
| Key Pair | SSH key for access | `my-key-pair` |

## 2. Get Existing VPC Info

```bash
# List all VPCs
aws ec2 describe-vpcs --query "Vpcs[*].{ID:VpcId,Cidr:CidrBlock}" --profile music

# List subnets in a VPC
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-YOUR_VPC_ID" --query "Subnets[*].{ID:SubnetId,AZ:AvailabilityZone,Cidr:CidrBlock}" --profile music

# List security groups
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=vpc-YOUR_VPC_ID" --query "SecurityGroups[*].{ID:GroupId,Name:GroupName}" --profile music

# List key pairs
aws ec2 describe-key-pairs --query "KeyPairs[*].KeyName" --profile music
```

---

# Template Structure

## File: templates/ec2-basic.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "EC2 Basic Stack - Using Existing VPC"

# ============================================
# PARAMETERS - Input values from user
# ============================================
Parameters:
  # Environment
  Environment:
    Type: String
    Description: "Deployment environment"

  # Network Configuration (Existing Resources)
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "Existing VPC ID"

  SubnetId:
    Type: AWS::EC2::Subnet::Id
    Description: "Existing Subnet ID for EC2 instance"

  SecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "Existing Security Group ID"

  # EC2 Configuration
  InstanceType:
    Type: String
    Description: "EC2 instance type"

  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: "SSH key pair name"

  # AMI Configuration
  AmiId:
    Type: AWS::EC2::Image::Id
    Description: "AMI ID for EC2 instance"

# ============================================
# RESOURCES - AWS resources to create
# ============================================
Resources:
  # EC2 Instance
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      # Instance Configuration
      InstanceType: !Ref InstanceType
      ImageId: !Ref AmiId
      KeyName: !Ref KeyName
      
      # Network Configuration
      SubnetId: !Ref SubnetId
      SecurityGroupIds:
        - !Ref SecurityGroupId
      
      # Storage
      BlockDeviceMappings:
        - DeviceName: /dev/xvda
          Ebs:
            VolumeSize: 8
            VolumeType: gp3
            Encrypted: true
      
      # User Data (Bootstrap Script)
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          # Update system
          yum update -y
          
          # Install web server
          yum install -y httpd
          
          # Start web server
          systemctl start httpd
          systemctl enable httpd
          
          # Create simple webpage
          echo "<h1>Hello from ${Environment}</h1>" > /var/www/html/index.html
      
      # Tags
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-instance"
        - Key: Environment
          Value: !Ref Environment

# ============================================
# OUTPUTS - Values to return
# ============================================
Outputs:
  InstanceId:
    Description: "EC2 Instance ID"
    Value: !Ref MyInstance

  PublicIP:
    Description: "Public IP Address"
    Value: !GetAtt MyInstance.PublicIp

  PrivateIP:
    Description: "Private IP Address"
    Value: !GetAtt MyInstance.PrivateIp

  PublicDNS:
    Description: "Public DNS Name"
    Value: !GetAtt MyInstance.PublicDnsName
```

---

# Parameter File

## File: parameters/ec2-dev.json

```json
[
  {
    "ParameterKey": "Environment",
    "ParameterValue": "dev"
  },
  {
    "ParameterKey": "VpcId",
    "ParameterValue": "vpc-YOUR_VPC_ID"
  },
  {
    "ParameterKey": "SubnetId",
    "ParameterValue": "subnet-YOUR_SUBNET_ID"
  },
  {
    "ParameterKey": "SecurityGroupId",
    "ParameterValue": "sg-YOUR_SG_ID"
  },
  {
    "ParameterKey": "InstanceType",
    "ParameterValue": "t3.micro"
  },
  {
    "ParameterKey": "KeyName",
    "ParameterValue": "my-key-pair"
  },
  {
    "ParameterKey": "AmiId",
    "ParameterValue": "ami-0abc123def456"
  }
]
```

---

# Code Block Breakdown

## 1. Parameters Section

### Why Important?
Parameters တွေက template ကို reusable ဖြစ်အောင် လုပ်ပေးပါတယ်။ Environment တစ်ခုနဲ့ တစ်ခု မတူတဲ့ values တွေ သုံးနိုင်ပါတယ်။

### Key Parameter Types

```yaml
Parameters:
  # String - Any text value
  Environment:
    Type: String
  
  # AWS::EC2::VPC::Id - Dropdown shows your VPCs in console
  VpcId:
    Type: AWS::EC2::VPC::Id
  
  # AWS::EC2::Subnet::Id - Dropdown shows your subnets
  SubnetId:
    Type: AWS::EC2::Subnet::Id
  
  # AWS::EC2::SecurityGroup::Id - Dropdown shows security groups
  SecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
  
  # AWS::EC2::KeyPair::KeyName - Dropdown shows key pairs
  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
  
  # AWS::EC2::Image::Id - AMI ID
  AmiId:
    Type: AWS::EC2::Image::Id
```

### Why Use AWS-Specific Types?

| Type | Benefit |
|------|---------|
| `AWS::EC2::VPC::Id` | Console shows dropdown with your VPCs |
| `AWS::EC2::Subnet::Id` | Validates subnet exists |
| `AWS::EC2::KeyPair::KeyName` | Shows available key pairs |

---

## 2. Resources Section

### Why Important?
Resources section မှာ AWS resources တွေကို define လုပ်ပါတယ်။ ဒါက template ရဲ့ အဓိက အစိတ်အပိုင်းပါ။

### EC2 Instance Properties Breakdown

```yaml
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      # 1. Instance Type & AMI
      InstanceType: !Ref InstanceType    # CPU, Memory config
      ImageId: !Ref AmiId                # OS image
      
      # 2. Network Configuration
      SubnetId: !Ref SubnetId            # Where to place instance
      SecurityGroupIds:                  # Firewall rules
        - !Ref SecurityGroupId
      
      # 3. Storage Configuration
      BlockDeviceMappings:               # EBS volumes
        - DeviceName: /dev/xvda
          Ebs:
            VolumeSize: 8                # 8 GB
            VolumeType: gp3              # SSD
            Encrypted: true              # Security
      
      # 4. SSH Key
      KeyName: !Ref KeyName              # For SSH access
      
      # 5. Bootstrap Script
      UserData:                          # Run on first boot
      
      # 6. Tags
      Tags:                              # Metadata
```

---

## 3. BlockDeviceMappings

### Why Important?
Storage configuration က အရေးကြီးပါတယ်။ Data တွေ သိမ်းဆည်းဖို့ လိုအပ်ပါတယ်။

```yaml
BlockDeviceMappings:
  - DeviceName: /dev/xvda          # Root volume
    Ebs:
      VolumeSize: 8                # Size in GB
      VolumeType: gp3              # General Purpose SSD
      Encrypted: true              # Encrypt for security
```

### Volume Types

| Type | Use Case | Performance |
|------|----------|-------------|
| `gp3` | General purpose | Up to 16,000 IOPS |
| `gp2` | Older generation | Up to 16,000 IOPS |
| `io1` | High performance | Up to 64,000 IOPS |
| `st1` | Throughput optimized | HDD |

---

## 4. UserData

### Why Important?
Instance create ဖြစ်ပြီးဆိုရင် အလိုအလျောက် run မယ့် script ပါ။ Software install, configure တွေ အလိုအလျောက် လုပ်ပေးပါတယ်။

```yaml
UserData:
  Fn::Base64: !Sub |
    #!/bin/bash -xe
    
    # System update
    yum update -y
    
    # Install packages
    yum install -y httpd
    
    # Start services
    systemctl start httpd
    systemctl enable httpd
    
    # Configuration
    echo "<h1>Hello</h1>" > /var/www/html/index.html
```

### UserData Must-Know

| Point | Explanation |
|-------|-------------|
| `Fn::Base64` | UserData must be Base64 encoded |
| `#!/bin/bash` | Script interpreter |
| `-xe` | x=show commands, e=exit on error |
| `!Sub` | Can use template variables |

---

## 5. Outputs Section

### Why Important?
Stack create ပြီးတဲ့အခါ အရေးကြီးတဲ့ information တွေကို ပြန်ပေးပါတယ်။

```yaml
Outputs:
  InstanceId:
    Value: !Ref MyInstance
    # Returns: i-0abc123def456

  PublicIP:
    Value: !GetAtt MyInstance.PublicIp
    # Returns: 54.123.45.67

  PrivateIP:
    Value: !GetAtt MyInstance.PrivateIp
    # Returns: 10.0.1.123
```

### Common EC2 Attributes

| Attribute | Returns |
|-----------|---------|
| `PublicIp` | Public IP address |
| `PrivateIp` | Private IP address |
| `PublicDnsName` | Public DNS name |
| `PrivateDnsName` | Private DNS name |
| `Arn` | Instance ARN |

---

# Deployment Guide

## Step 1: Get Existing VPC Information

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query "Vpcs[0].VpcId" --output text --profile music)
echo "VPC ID: $VPC_ID"

# Get Subnet ID
SUBNET_ID=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query "Subnets[0].SubnetId" --output text --profile music)
echo "Subnet ID: $SUBNET_ID"

# Get Security Group ID
SG_ID=$(aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" "Name=group-name,Values=default" --query "SecurityGroups[0].GroupId" --output text --profile music)
echo "Security Group ID: $SG_ID"

# Get Latest Amazon Linux 2 AMI
AMI_ID=$(aws ssm get-parameter --name "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2" --query "Parameter.Value" --output text --profile music)
echo "AMI ID: $AMI_ID"
```

---

## Step 2: Create Parameter File

Update `parameters/ec2-dev.json` with your values:

```json
[
  {
    "ParameterKey": "Environment",
    "ParameterValue": "dev"
  },
  {
    "ParameterKey": "VpcId",
    "ParameterValue": "vpc-0abc123def456"
  },
  {
    "ParameterKey": "SubnetId",
    "ParameterValue": "subnet-0abc123def456"
  },
  {
    "ParameterKey": "SecurityGroupId",
    "ParameterValue": "sg-0abc123def456"
  },
  {
    "ParameterKey": "InstanceType",
    "ParameterValue": "t3.micro"
  },
  {
    "ParameterKey": "KeyName",
    "ParameterValue": "my-key-pair"
  },
  {
    "ParameterKey": "AmiId",
    "ParameterValue": "ami-0abc123def456"
  }
]
```

---

## Step 3: Validate Template

```bash
aws cloudformation validate-template \
  --template-body file://templates/ec2-basic.yaml \
  --profile music
```

---

## Step 4: Deploy Stack

```bash
aws cloudformation deploy \
  --stack-name myapp-ec2-dev \
  --template-file templates/ec2-basic.yaml \
  --parameter-overrides file://parameters/ec2-dev.json \
  --profile music
```

---

## Step 5: Check Stack Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-ec2-dev \
  --query "Stacks[0].Outputs" \
  --profile music
```

---

## Step 6: SSH into Instance

```bash
# Get public IP
PUBLIC_IP=$(aws cloudformation describe-stacks \
  --stack-name myapp-ec2-dev \
  --query "Stacks[0].Outputs[?OutputKey=='PublicIP'].OutputValue" \
  --output text \
  --profile music)

# SSH (use your key pair file)
ssh -i my-key-pair.pem ec2-user@$PUBLIC_IP
```

---

# Important Concepts

## 1. Why Use Existing VPC?

| Create New VPC | Use Existing VPC |
|----------------|------------------|
| More resources | Less resources |
| More time | Faster deployment |
| More complex | Simpler |
| For testing | For production |

**Production environments often have pre-configured networks** - Security, compliance, connectivity all set up already.

---

## 2. Security Groups

### What is a Security Group?
Security Group က virtual firewall တစ်ခုပါ။ Inbound/Outbound traffic ကို control လုပ်ပါတယ်။

### Common Rules

```yaml
# Allow SSH (Port 22)
SecurityGroupIngress:
  - IpProtocol: tcp
    FromPort: 22
    ToPort: 22
    CidrIp: 0.0.0.0/0

# Allow HTTP (Port 80)
  - IpProtocol: tcp
    FromPort: 80
    ToPort: 80
    CidrIp: 0.0.0.0/0

# Allow HTTPS (Port 443)
  - IpProtocol: tcp
    FromPort: 443
    ToPort: 443
    CidrIp: 0.0.0.0/0
```

---

## 3. Instance Types

### t3 Family (Burstable)

| Type | vCPU | Memory | Use Case |
|------|------|--------|----------|
| t3.micro | 2 | 1 GB | Development, testing |
| t3.small | 2 | 2 GB | Small apps |
| t3.medium | 2 | 4 GB | Medium apps |
| t3.large | 2 | 8 GB | Larger apps |

---

## 4. Key Pairs

### What is a Key Pair?
SSH key ကို အသုံးပြုပြီး EC2 instance ကို securely access လုပ်ပါတယ်။

### Create Key Pair

```bash
# Create key pair
aws ec2 create-key-pair \
  --key-name my-key-pair \
  --query 'KeyMaterial' \
  --output text > my-key-pair.pem \
  --profile music

# Set permissions
chmod 400 my-key-pair.pem
```

---

# Troubleshooting

## Common Errors

### 1. Invalid VPC ID

```
Error: The VPC ID 'vpc-xxx' does not exist
```

**Solution:**
```bash
# Check VPC exists
aws ec2 describe-vpcs --vpc-ids vpc-xxx --profile music
```

---

### 2. Invalid Subnet ID

```
Error: The subnet ID 'subnet-xxx' does not exist
```

**Solution:**
```bash
# Check subnet exists and is in correct VPC
aws ec2 describe-subnets --subnet-ids subnet-xxx --profile music
```

---

### 3. Invalid Key Pair

```
Error: The key pair 'my-key' does not exist
```

**Solution:**
```bash
# List key pairs
aws ec2 describe-key-pairs --profile music

# Create if needed
aws ec2 create-key-pair --key-name my-key --query 'KeyMaterial' --output text > my-key.pem --profile music
```

---

### 4. Instance Limit Exceeded

```
Error: You have requested more instances than your current instance limit
```

**Solution:**
- Request limit increase from AWS Support
- Or terminate unused instances

---

# Cleanup

## Delete Stack

```bash
# Delete stack
aws cloudformation delete-stack --stack-name myapp-ec2-dev --profile music

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name myapp-ec2-dev --profile music

# Verify
aws cloudformation describe-stacks --stack-name myapp-ec2-dev --profile music
```

---

# Quick Reference

## Template File Structure

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "..."

Parameters:       # Input values
  ...

Resources:       # AWS resources (REQUIRED)
  ...

Outputs:         # Return values
  ...
```

## Common Commands

```bash
# Validate
aws cloudformation validate-template --template-body file://template.yaml

# Deploy
aws cloudformation deploy --stack-name my-stack --template-file template.yaml --parameter-overrides file://params.json

# Describe
aws cloudformation describe-stacks --stack-name my-stack

# Delete
aws cloudformation delete-stack --stack-name my-stack
```

---

# Summary

## What You Learned

| Topic | Key Point |
|-------|-----------|
| Parameters | Make template reusable |
| Resources | Define AWS resources |
| UserData | Bootstrap script |
| Outputs | Get important values |
| Existing VPC | Use pre-configured network |

## Key Files Created

```
cloudformation/
├── templates/
│   └── ec2-basic.yaml
└── parameters/
    └── ec2-dev.json
```

## Next Steps

1. Practice with different instance types
2. Add more resources (Security Group, EBS volumes)
3. Learn about Auto Scaling Groups
4. Explore UserData with more complex scripts

---

# Additional Resources

- [EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [CloudFormation EC2 Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-ec2-instance.html)
- [Instance Types](https://aws.amazon.com/ec2/instance-types/)

---

**Happy Learning! 🚀**
