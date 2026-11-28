# CloudFormation Best Practices
## Enterprise-Grade Template Design Patterns

---

# Overview

Following best practices ensures your CloudFormation templates are:
- **Maintainable** - Easy to understand and modify
- **Reusable** - Work across environments
- **Secure** - Follow security best practices
- **Reliable** - Handle failures gracefully
- **Performant** - Deploy efficiently

---

# 1. Template Organization

## Use Nested Stacks for Large Templates

Break large templates into logical components:

```
project/
├── templates/
│   ├── main.yaml              # Master template
│   ├── networking/
│   │   ├── vpc.yaml           # VPC, subnets, routes
│   │   └── security-groups.yaml
│   ├── compute/
│   │   ├── ec2.yaml           # EC2 instances
│   │   └── auto-scaling.yaml
│   ├── database/
│   │   ├── rds.yaml           # RDS instances
│   │   └── dynamodb.yaml
│   └── storage/
│       └── s3.yaml            # S3 buckets
└── parameters/
    ├── dev.yaml
    ├── staging.yaml
    └── prod.yaml
```

### Master Template Example
```yaml
# main.yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Master template for application stack"

Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, staging, prod]

Resources:
  # Network Stack
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "s3://${BucketName}/templates/networking/vpc.yaml"
      Parameters:
        Environment: !Ref Environment
        VpcCidr: !Ref VpcCidr

  # Security Groups Stack
  SecurityStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: NetworkStack
    Properties:
      TemplateURL: !Sub "s3://${BucketName}/templates/networking/security-groups.yaml"
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId

  # Database Stack
  DatabaseStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: SecurityStack
    Properties:
      TemplateURL: !Sub "s3://${BucketName}/templates/database/rds.yaml"
      Parameters:
        Environment: !Ref Environment
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        DBSubnetGroup: !GetAtt NetworkStack.Outputs.DBSubnetGroup
        SecurityGroupId: !GetAtt SecurityStack.Outputs.DBSecurityGroupId

  # Compute Stack
  ComputeStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: DatabaseStack
    Properties:
      TemplateURL: !Sub "s3://${BucketName}/templates/compute/ec2.yaml"
      Parameters:
        Environment: !Ref Environment
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        SubnetIds: !GetAtt NetworkStack.Outputs.PublicSubnetIds
        SecurityGroupId: !GetAtt SecurityStack.Outputs.WebSecurityGroupId
        DBEndpoint: !GetAtt DatabaseStack.Outputs.DBEndpoint

Outputs:
  WebsiteURL:
    Value: !GetAtt ComputeStack.Outputs.WebsiteURL
```

## Use Cross-Stack References

Share resources between independent stacks:

```yaml
# network-stack.yaml
Outputs:
  VpcId:
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"

  PublicSubnetIds:
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnetIds"

# application-stack.yaml
Parameters:
  NetworkStackName:
    Type: String
    Description: "Name of the network stack"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Select [0, !Split [",", !ImportValue !Sub "${NetworkStackName}-PublicSubnetIds"]]
```

---

# 2. Resource Naming Conventions

## Consistent Naming Pattern

```yaml
# Pattern: {Project}-{Environment}-{ResourceType}-{Region/Identifier}
Resources:
  # Good naming
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "myapp-${Environment}-data-${AWS::AccountId}"
      # myapp-prod-data-123456789012

  # EC2 resources
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: !Sub "${AWS::StackName}-web-sg"
      # myapp-prod-web-sg

  # Database
  MainDatabase:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceIdentifier: !Sub "${AWS::StackName}-main-db"
      # myapp-prod-main-db
```

## Stack Name as Base

```yaml
Parameters:
  Environment:
    Type: String
    Default: "dev"

Resources:
  # All resources use stack name as prefix
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"

  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.1.0/24"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-1"

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.2.0/24"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-2"
```

---

# 3. Parameter Management

## Use Parameter Files

```yaml
# parameters/dev.yaml
Parameters:
  Environment: dev
  InstanceType: t3.micro
  DBInstanceClass: db.t3.micro
  MultiAZ: "false"
  MinSize: "1"
  MaxSize: "2"

# parameters/prod.yaml
Parameters:
  Environment: prod
  InstanceType: t3.large
  DBInstanceClass: db.t3.medium
  MultiAZ: "true"
  MinSize: "2"
  MaxSize: "6"
```

## SSM Parameter Store for Secrets

```yaml
# Store sensitive values in SSM Parameter Store
# aws ssm put-parameter --name "/myapp/db-password" --value "MySecurePassword123!" --type SecureString

Parameters:
  DBPassword:
    Type: AWS::SSM::Parameter::Value<String>
    Default: "/myapp/db/password"
    NoEcho: true

  DBUsername:
    Type: AWS::SSM::Parameter::Value<String>
    Default: "/myapp/db/username"
    NoEcho: true

Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      MasterUsername: !Ref DBUsername
      MasterUserPassword: !Ref DBPassword
```

## Use NoEcho for Sensitive Parameters

```yaml
Parameters:
  DBPassword:
    Type: String
    NoEcho: true  # Hides value in console, CLI, API
    MinLength: 8
    MaxLength: 41
    ConstraintDescription: "Password must be 8-41 characters"

  ApiKey:
    Type: String
    NoEcho: true
    Description: "Third-party API key"
```

## Validate Parameters with Rules

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, staging, prod]

  InstanceType:
    Type: String

Rules:
  ProductionInstanceType:
    Assertions:
      - Assert:
          !Or
            - !Not [!Equals [!Ref Environment, "prod"]]
            - !Contains
              - ["t3.large", "t3.xlarge", "m5.large", "m5.xlarge"]
              - !Ref InstanceType
        AssertDescription: "Production requires t3.large or larger instances"
```

---

# 4. Mappings for Environment Configuration

## Environment-Specific Settings

```yaml
Mappings:
  EnvironmentConfig:
    dev:
      InstanceType: t3.micro
      DBInstanceClass: db.t3.micro
      DBStorage: 20
      MultiAZ: false
      BackupRetentionPeriod: 0
      ASGMinSize: 1
      ASGMaxSize: 2

    staging:
      InstanceType: t3.small
      DBInstanceClass: db.t3.small
      DBStorage: 50
      MultiAZ: false
      BackupRetentionPeriod: 7
      ASGMinSize: 1
      ASGMaxSize: 4

    prod:
      InstanceType: t3.large
      DBInstanceClass: db.t3.medium
      DBStorage: 100
      MultiAZ: true
      BackupRetentionPeriod: 30
      ASGMinSize: 2
      ASGMaxSize: 10

Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !FindInMap [EnvironmentConfig, !Ref Environment, DBInstanceClass]
      AllocatedStorage: !FindInMap [EnvironmentConfig, !Ref Environment, DBStorage]
      MultiAZ: !FindInMap [EnvironmentConfig, !Ref Environment, MultiAZ]
      BackupRetentionPeriod: !FindInMap [EnvironmentConfig, !Ref Environment, BackupRetentionPeriod]

  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      MinSize: !FindInMap [EnvironmentConfig, !Ref Environment, ASGMinSize]
      MaxSize: !FindInMap [EnvironmentConfig, !Ref Environment, ASGMaxSize]
```

## Region-Specific AMIs

```yaml
Mappings:
  RegionAMIs:
    us-east-1:
      AmazonLinux2: ami-0c55b159cbfafe1f0
      Ubuntu2004: ami-0a887e403c0d3e2c9
    us-west-2:
      AmazonLinux2: ami-003634241a72fc356
      Ubuntu2004: ami-0d1cd67c26f5fca19
    eu-west-1:
      AmazonLinux2: ami-047bb4163c506cd98
      Ubuntu2004: ami-0a7d0f25e1df2d3f8
    ap-northeast-1:
      AmazonLinux2: ami-0c3fd0f5d33134a76
      Ubuntu2004: ami-0d7ed3a8f1c6c6d1f

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap [RegionAMIs, !Ref "AWS::Region", AmazonLinux2]
```

## Use SSM for Latest AMIs

```yaml
# Preferred: Use AWS-managed AMI parameters
Parameters:
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"
    Description: "Amazon Linux 2 AMI from SSM"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
```

---

# 5. Conditions for Flexibility

## Environment-Based Conditions

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, staging, prod]

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]
  IsStaging: !Equals [!Ref Environment, "staging"]
  IsDevelopment: !Equals [!Ref Environment, "dev"]
  IsNotProduction: !Not [!Equals [!Ref Environment, "prod"]]

Resources:
  # Production-only resources
  LogBucket:
    Type: AWS::S3::Bucket
    Condition: IsProduction
    Properties:
      BucketName: !Sub "${AWS::StackName}-logs"

  # Conditional properties
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !FindInMap [EnvironmentConfig, !Ref Environment, DBInstanceClass]
      MultiAZ: !If [IsProduction, true, false]
      StorageEncrypted: !If [IsProduction, true, false]
      BackupRetentionPeriod: !If [IsProduction, 30, 7]
```

## Feature Flags

```yaml
Parameters:
  EnableMonitoring:
    Type: String
    Default: "true"
    AllowedValues: ["true", "false"]

  EnableEncryption:
    Type: String
    Default: "true"

Conditions:
  MonitoringEnabled: !Equals [!Ref EnableMonitoring, "true"]
  EncryptionEnabled: !Equals [!Ref EnableEncryption, "true"]

Resources:
  # Monitoring resources
  CloudWatchDashboard:
    Type: AWS::CloudWatch::Dashboard
    Condition: MonitoringEnabled
    Properties:
      DashboardName: !Sub "${AWS::StackName}-dashboard"

  # Encryption
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      BucketEncryption: !If
        - EncryptionEnabled
        - ServerSideEncryptionConfiguration:
            - ServerSideEncryptionByDefault:
                SSEAlgorithm: aws:kms
        - !Ref "AWS::NoValue"
```

---

# 6. Security Best Practices

## Least Privilege IAM Policies

```yaml
Resources:
  # Bad: Too permissive
  BadPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action: "s3:*"  # Too permissive!
            Resource: "*"

  # Good: Least privilege
  GoodPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
              - s3:PutObject
              - s3:ListBucket
            Resource:
              - !Sub "arn:aws:s3:::${DataBucket}"
              - !Sub "arn:aws:s3:::${DataBucket}/*"
          - Effect: Allow
            Action:
              - kms:Decrypt
              - kms:GenerateDataKey
            Resource: !GetAtt EncryptionKey.Arn
```

## Encrypt Everything

```yaml
Resources:
  # S3 Bucket with encryption
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms
              KMSMasterKeyID: !Ref EncryptionKey
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true

  # RDS with encryption
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: db.t3.micro
      Engine: MySQL
      StorageEncrypted: true
      KmsKeyId: !Ref EncryptionKey

  # EBS volumes encrypted
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: t3.micro
      BlockDeviceMappings:
        - DeviceName: /dev/xvda
          Ebs:
            VolumeSize: 8
            Encrypted: true
            KmsKeyId: !Ref EncryptionKey
```

## Security Groups Best Practices

```yaml
Resources:
  # Bad: Open to the world
  BadSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: -1  # All protocols
          CidrIp: 0.0.0.0/0  # Open to world!

  # Good: Least privilege
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: "Web server security group"
      SecurityGroupIngress:
        # HTTP from anywhere
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        # HTTPS from anywhere
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: 0.0.0.0/0

  AppSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: "Application server security group"
      SecurityGroupIngress:
        # Only from web tier
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          SourceSecurityGroupId: !Ref WebSecurityGroup

  DBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: "Database security group"
      SecurityGroupIngress:
        # Only from app tier
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          SourceSecurityGroupId: !Ref AppSecurityGroup
```

---

# 7. DeletionPolicy and UpdateReplacePolicy

## Protect Critical Resources

```yaml
Resources:
  # Data bucket - preserve on stack deletion
  DataBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"

  # Database - create snapshot before deletion
  Database:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Snapshot
    UpdateReplacePolicy: Snapshot
    Properties:
      DBInstanceClass: db.t3.micro
      Engine: MySQL

  # EBS volumes - retain data
  DataVolume:
    Type: AWS::EC2::Volume
    DeletionPolicy: Retain
    Properties:
      Size: 100
      VolumeType: gp3
      Encrypted: true

  # Temporary resources - delete normally
  TempBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete  # Default
    Properties:
      BucketName: !Sub "${AWS::StackName}-temp"
```

## DeletionPolicy Decision Matrix

```
┌─────────────────────────────────────────────────────────┐
│                When to Use Each Policy                   │
├─────────────────┬───────────────────────────────────────┤
│ Delete          │ Temporary resources, test environments│
│ (Default)       │ Resources that can be recreated       │
├─────────────────┼───────────────────────────────────────┤
│ Retain          │ Production data                       │
│                 │ S3 buckets with data                  │
│                 │ DynamoDB tables                       │
│                 │ EBS volumes with data                 │
├─────────────────┼───────────────────────────────────────┤
│ Snapshot        │ RDS databases                        │
│                 │ EBS volumes                          │
│                 │ Redshift clusters                    │
│                 │ DocumentDB clusters                  │
└─────────────────┴───────────────────────────────────────┘
```

---

# 8. Resource Dependencies

## Let CloudFormation Determine Dependencies

```yaml
Resources:
  # CloudFormation automatically detects:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"

  Subnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC  # Automatic dependency
      CidrBlock: "10.0.1.0/24"

  # Use DependsOn for implicit dependencies
  InternetGateway:
    Type: AWS::EC2::InternetGateway

  VPCGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  # Route depends on attachment
  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: VPCGatewayAttachment  # Explicit dependency
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref InternetGateway
```

## Avoid Circular Dependencies

```yaml
# BAD: Circular dependency
Resources:
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      SecurityGroupIngress:
        - SourceSecurityGroupId: !Ref SecurityGroup  # Self-reference!

# GOOD: Use self-reference properly
Resources:
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: "App security group"

  # Inbound rules as separate resources
  SecurityGroupIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref SecurityGroup
      IpProtocol: tcp
      FromPort: 443
      ToPort: 443
      SourceSecurityGroupId: !Ref SecurityGroup  # Self-reference is OK here
```

---

# 9. Tags and Cost Management

## Consistent Tagging Strategy

```yaml
Parameters:
  Environment:
    Type: String
  Project:
    Type: String
    Default: "myapp"
  CostCenter:
    Type: String
    Default: "engineering"
  Owner:
    Type: String

Resources:
  # Standard tags for all resources
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"
        - Key: Environment
          Value: !Ref Environment
        - Key: Project
          Value: !Ref Project
        - Key: CostCenter
          Value: !Ref CostCenter
        - Key: Owner
          Value: !Ref Owner
        - Key: StackName
          Value: !Ref "AWS::StackName"
        - Key: ManagedBy
          Value: CloudFormation

  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-data"
        - Key: Environment
          Value: !Ref Environment
        - Key: Project
          Value: !Ref Project
```

## Use Tag Policies

```yaml
# AWS Organizations tag policies can enforce:
# - Required tags
# - Allowed values
# - Case sensitivity

# Template should comply with organization policies
Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      Tags:
        # Required by organization policy
        - Key: Name
          Value: !Sub "${AWS::StackName}-instance"
        - Key: Environment
          Value: !Ref Environment
        - Key: CostCenter
          Value: !Ref CostCenter
        - Key: Compliance
          Value: "required"
```

---

# 10. Outputs and Exports

## Meaningful Outputs

```yaml
Outputs:
  # Network outputs
  VpcId:
    Description: "The VPC ID for this stack"
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"

  PublicSubnetIds:
    Description: "Comma-separated list of public subnet IDs"
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnetIds"

  PrivateSubnetIds:
    Description: "Comma-separated list of private subnet IDs"
    Value: !Join [",", [!Ref PrivateSubnet1, !Ref PrivateSubnet2]]
    Export:
      Name: !Sub "${AWS::StackName}-PrivateSubnetIds"

  # Database outputs
  DBEndpoint:
    Description: "Database endpoint address"
    Value: !GetAtt Database.Endpoint.Address
    Export:
      Name: !Sub "${AWS::StackName}-DBEndpoint"

  DBPort:
    Description: "Database port"
    Value: !GetAtt Database.Endpoint.Port

  # Application outputs
  WebsiteURL:
    Description: "URL for the website"
    Value: !Sub "https://${CloudFrontDistribution.DomainName}/"
```

## Export Naming Convention

```yaml
# Pattern: {StackName}-{ResourceType}-{ResourceName}

Outputs:
  # Good: Clear and unique
  VpcId:
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-vpc-id"

  WebSecurityGroupId:
    Value: !Ref WebSecurityGroup
    Export:
      Name: !Sub "${AWS::StackName}-sg-web-id"

  DataBucketName:
    Value: !Ref DataBucket
    Export:
      Name: !Sub "${AWS::StackName}-bucket-data"
```

---

# 11. Validation and Testing

## Template Validation

```bash
# Validate template syntax
aws cloudformation validate-template \
  --template-body file://template.yaml

# Validate with parameters
aws cloudformation validate-template \
  --template-body file://template.yaml \
  --parameters file://parameters/prod.yaml
```

## Use Change Sets

```yaml
# Always review changes before deployment

# Create change set
aws cloudformation create-change-set \
  --stack-name my-stack \
  --change-set-name my-changes \
  --template-body file://template.yaml \
  --parameters file://parameters/prod.yaml

# Review changes
aws cloudformation describe-change-set \
  --stack-name my-stack \
  --change-set-name my-changes

# Execute if approved
aws cloudformation execute-change-set \
  --stack-name my-stack \
  --change-set-name my-changes
```

## Stack Policy

Protect critical resources from accidental updates:

```yaml
# Save as stack-policy.json
{
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "Update:*",
      "Principal": "*",
      "Resource": "LogicalResourceId/ProductionDatabase"
    },
    {
      "Effect": "Allow",
      "Action": "Update:*",
      "Principal": "*",
      "Resource": "*"
    }
  ]
}

# Apply during stack creation/update
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --stack-policy-body file://stack-policy.json
```

---

# 12. Documentation

## Use Meaningful Descriptions

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: |
  Application Stack Template
  ==========================
  
  This template creates a production-ready web application infrastructure including:
  
  - VPC with public and private subnets across 2 availability zones
  - Application Load Balancer with HTTPS
  - Auto Scaling Group with EC2 instances
  - RDS MySQL database in Multi-AZ configuration
  - ElastiCache Redis cluster for caching
  - S3 buckets for static assets and logs
  - CloudFront distribution for CDN
  
  Requirements:
  - AWS CLI configured with appropriate credentials
  - SSL certificate in AWS Certificate Manager
  - SSM parameters for database credentials
  
  Usage:
  aws cloudformation create-stack \\
    --stack-name myapp-prod \\
    --template-body file://template.yaml \\
    --parameters file://parameters/prod.yaml \\
    --capabilities CAPABILITY_IAM

Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: "Network Configuration"
        Parameters:
          - VpcCidr
          - AvailabilityZones
```

## Parameter Descriptions

```yaml
Parameters:
  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
    Description: |
      CIDR block for the VPC.
      Must be between /16 and /28.
      Example: 10.0.0.0/16 provides 65,536 IP addresses.
    AllowedPattern: "^([0-9]{1,3}\\.){3}[0-9]{1,3}/[0-9]{1,2}$"

  DBInstanceClass:
    Type: String
    Default: "db.t3.micro"
    Description: |
      Database instance class.
      Recommended for production: db.t3.medium or larger
      See: https://aws.amazon.com/rds/instance-types/
    AllowedValues:
      - db.t3.micro
      - db.t3.small
      - db.t3.medium
      - db.t3.large
```

## Resource Documentation

```yaml
Resources:
  # VPC Configuration
  # Creates a VPC with DNS hostnames and DNS support enabled
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"

  # Public Subnets
  # Subnets with auto-assignment of public IPs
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
```

---

# 13. Error Handling

## CreationPolicy for Wait Conditions

```yaml
Resources:
  WebServer:
    Type: AWS::EC2::Instance
    CreationPolicy:
      ResourceSignal:
        Count: 1
        Timeout: PT15M
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: t3.micro
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          
          # Install and configure
          yum update -y
          yum install -y httpd
          systemctl start httpd
          
          # Signal success
          /opt/aws/bin/cfn-signal --exit-code 0 \
            --resource WebServer \
            --stack ${AWS::StackName} \
            --region ${AWS::Region}
          
          # Or signal failure
          # /opt/aws/bin/cfn-signal --exit-code 1 ...
```

## UpdatePolicy for Auto Scaling

```yaml
Resources:
  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    UpdatePolicy:
      AutoScalingRollingUpdate:
        MinInstancesInService: 1
        MaxBatchSize: 1
        WaitOnResourceSignals: true
        PauseTime: PT10M
    Properties:
      MinSize: 2
      MaxSize: 4
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
```

---

# 14. Performance Optimization

## Use DependsOn Judiciously

```yaml
# Only use when necessary - let CloudFormation auto-detect dependencies

Resources:
  # No DependsOn needed - CloudFormation detects VPC reference
  Subnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC

  # DependsOn needed for implicit dependencies
  Route:
    Type: AWS::EC2::Route
    DependsOn: InternetGatewayAttachment  # Must exist before route
    Properties:
      RouteTableId: !Ref RouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref InternetGateway
```

## Optimize Resource Creation

```yaml
# Resources that can be created in parallel should not depend on each other

Resources:
  # These can be created in parallel
  DataBucket:
    Type: AWS::S3::Bucket

  LogBucket:
    Type: AWS::S3::Bucket

  ConfigBucket:
    Type: AWS::S3::Bucket

  # These must be sequential (dependencies)
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      # ...

  DatabaseSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      # ... created first
```

---

# 15. Version Control

## Git Workflow for Templates

```
project/
├── .gitignore
│   └── parameters/
│       └── prod.yaml  # Don't commit production secrets
├── templates/
│   ├── main.yaml
│   └── nested/
│       ├── vpc.yaml
│       └── database.yaml
├── parameters/
│   ├── dev.yaml
│   └── staging.yaml
├── scripts/
│   ├── deploy.sh
│   └── validate.sh
└── README.md
```

## Gitignore for CloudFormation

```gitignore
# Parameter files with secrets
parameters/prod.yaml
parameters/*-prod.yaml

# Packaged templates (with code)
packaged/

# AWS CLI credentials
.aws/

# IDE
.vscode/
.idea/
```

---

# Summary: Best Practices Checklist

```
□ Organization
  □ Use nested stacks for large deployments
  □ Organize templates by function
  □ Use consistent naming conventions

□ Parameters
  □ Use parameter files for environment configs
  □ Use NoEcho for sensitive values
  □ Use SSM Parameter Store for secrets
  □ Validate parameters with Rules

□ Security
  □ Follow least privilege for IAM
  □ Encrypt data at rest
  □ Use secure security group rules
  □ Block public access on S3 buckets

□ Reliability
  □ Use appropriate DeletionPolicy
  □ Use Change Sets for production
  □ Implement CreationPolicy for UserData
  □ Use UpdatePolicy for Auto Scaling

□ Maintainability
  □ Add meaningful descriptions
  □ Use consistent tagging
  □ Document parameters
  □ Use meaningful outputs

□ Operations
  □ Validate templates before deployment
  □ Use stack policies for protection
  □ Version control templates
  □ Test in dev/staging first
```

---

# Next Steps

Continue to `06-lab-basic-stack.md` for hands-on practice with CloudFormation.
