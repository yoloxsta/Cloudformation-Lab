# Lab 2: Nested Stacks and Cross-Stack References
## Building Modular Infrastructure

---

# Lab Overview

In this lab, you will:
1. Create reusable component templates
2. Build a master template with nested stacks
3. Implement cross-stack references
4. Deploy a multi-tier application stack

**Time:** 45-60 minutes
**Level:** Intermediate
**Cost:** Moderate (uses EC2 and RDS resources)

---

# Project Structure

```
cloudformation/
├── templates/
│   ├── master.yaml              # Master orchestration template
│   ├── networking/
│   │   └── vpc.yaml             # VPC, subnets, routes
│   ├── security/
│   │   └── security-groups.yaml # Security groups
│   ├── database/
│   │   └── rds.yaml             # RDS database
│   ├── compute/
│   │   └── ec2.yaml             # EC2 instances
│   └── storage/
│       └── s3.yaml              # S3 buckets
└── parameters/
    ├── dev.yaml
    └── prod.yaml
```

---

# Exercise 1: Create VPC Template

## File: templates/networking/vpc.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Nested Stack - VPC with public and private subnets"

Parameters:
  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
    Description: "CIDR block for VPC"

  AvailabilityZones:
    Type: List<AWS::EC2::AvailabilityZone::Name>
    Description: "List of availability zones"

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
      InstanceTenancy: default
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
        - Key: Environment
          Value: !Ref Environment

  # IGW Attachment
  InternetGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  # NAT Gateway EIP
  NatGatewayEIP:
    Type: AWS::EC2::EIP
    DependsOn: InternetGatewayAttachment
    Properties:
      Domain: vpc
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-nat-eip"
        - Key: Environment
          Value: !Ref Environment

  # Public Subnet 1
  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !Ref AvailabilityZones]
      CidrBlock: !Select [0, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-1"
        - Key: Environment
          Value: !Ref Environment
        - Key: Tier
          Value: Public

  # Public Subnet 2
  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !Ref AvailabilityZones]
      CidrBlock: !Select [1, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-2"
        - Key: Environment
          Value: !Ref Environment
        - Key: Tier
          Value: Public

  # Private Subnet 1
  PrivateSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !Ref AvailabilityZones]
      CidrBlock: !Select [2, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-private-1"
        - Key: Environment
          Value: !Ref Environment
        - Key: Tier
          Value: Private

  # Private Subnet 2
  PrivateSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !Ref AvailabilityZones]
      CidrBlock: !Select [3, !Cidr [!Ref VpcCidr, 6, 8]]
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-private-2"
        - Key: Environment
          Value: !Ref Environment
        - Key: Tier
          Value: Private

  # NAT Gateway
  NatGateway:
    Type: AWS::EC2::NatGateway
    DependsOn: InternetGatewayAttachment
    Properties:
      AllocationId: !GetAtt NatGatewayEIP.AllocationId
      SubnetId: !Ref PublicSubnet1
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-nat"
        - Key: Environment
          Value: !Ref Environment

  # Public Route Table
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-rt"
        - Key: Environment
          Value: !Ref Environment

  # Public Route (to Internet)
  PublicRoute:
    Type: AWS::EC2::Route
    DependsOn: InternetGatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      GatewayId: !Ref InternetGateway

  # Private Route Table
  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-private-rt"
        - Key: Environment
          Value: !Ref Environment

  # Private Route (to NAT)
  PrivateRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivateRouteTable
      DestinationCidrBlock: "0.0.0.0/0"
      NatGatewayId: !Ref NatGateway

  # Route Table Associations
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

  PrivateSubnet1RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnet1
      RouteTableId: !Ref PrivateRouteTable

  PrivateSubnet2RouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnet2
      RouteTableId: !Ref PrivateRouteTable

  # Database Subnet Group (for RDS)
  DBSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: !Sub "${AWS::StackName} database subnet group"
      SubnetIds:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-db-subnet-group"

Outputs:
  VpcId:
    Description: "VPC ID"
    Value: !Ref VPC

  VpcCidr:
    Description: "VPC CIDR Block"
    Value: !Ref VpcCidr

  PublicSubnetIds:
    Description: "List of public subnet IDs"
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]

  PublicSubnet1Id:
    Description: "Public Subnet 1 ID"
    Value: !Ref PublicSubnet1

  PublicSubnet2Id:
    Description: "Public Subnet 2 ID"
    Value: !Ref PublicSubnet2

  PrivateSubnetIds:
    Description: "List of private subnet IDs"
    Value: !Join [",", [!Ref PrivateSubnet1, !Ref PrivateSubnet2]]

  PrivateSubnet1Id:
    Description: "Private Subnet 1 ID"
    Value: !Ref PrivateSubnet1

  PrivateSubnet2Id:
    Description: "Private Subnet 2 ID"
    Value: !Ref PrivateSubnet2

  DBSubnetGroupName:
    Description: "Database subnet group name"
    Value: !Ref DBSubnetGroup

  NatGatewayEIP:
    Description: "NAT Gateway EIP"
    Value: !Ref NatGatewayEIP
```

---

# Exercise 2: Create Security Groups Template

## File: templates/security/security-groups.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Nested Stack - Security Groups"

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "VPC ID"

  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

  AllowedSshCidr:
    Type: String
    Default: "0.0.0.0/0"
    Description: "Allowed CIDR block for SSH access"

Resources:
  # Web Security Group (ALB)
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Web/ALB security group"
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
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          CidrIp: "0.0.0.0/0"
          Description: "To app tier"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web-sg"
        - Key: Environment
          Value: !Ref Environment

  # Application Security Group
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
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: !Ref AllowedSshCidr
          Description: "SSH access"
      SecurityGroupEgress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          CidrIp: "0.0.0.0/0"
          Description: "To database"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-app-sg"
        - Key: Environment
          Value: !Ref Environment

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
        - Key: Environment
          Value: !Ref Environment

Outputs:
  WebSecurityGroupId:
    Description: "Web security group ID"
    Value: !Ref WebSecurityGroup

  AppSecurityGroupId:
    Description: "App security group ID"
    Value: !Ref AppSecurityGroup

  DBSecurityGroupId:
    Description: "Database security group ID"
    Value: !Ref DBSecurityGroup
```

---

# Exercise 3: Create Database Template

## File: templates/database/rds.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Nested Stack - RDS MySQL Database"

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "VPC ID"

  DBSubnetGroupName:
    Type: String
    Description: "Database subnet group name"

  DBSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "Database security group ID"

  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

  DBInstanceClass:
    Type: String
    Default: "db.t3.micro"
    Description: "Database instance class"

  DBName:
    Type: String
    Default: "myapp"
    Description: "Database name"

  DBUsername:
    Type: String
    Default: "admin"
    NoEcho: true
    Description: "Database username"

  DBPassword:
    Type: String
    NoEcho: true
    Description: "Database password"

  MultiAZ:
    Type: String
    Default: "false"
    AllowedValues: ["true", "false"]
    Description: "Enable Multi-AZ deployment"

Mappings:
  EnvironmentConfig:
    dev:
      BackupRetentionPeriod: 0
      StorageEncrypted: false
    staging:
      BackupRetentionPeriod: 7
      StorageEncrypted: true
    prod:
      BackupRetentionPeriod: 30
      StorageEncrypted: true

Resources:
  # Database Instance
  Database:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Snapshot
    Properties:
      DBInstanceClass: !Ref DBInstanceClass
      Engine: MySQL
      EngineVersion: "8.0"
      DBName: !Ref DBName
      MasterUsername: !Ref DBUsername
      MasterUserPassword: !Ref DBPassword
      AllocatedStorage: 20
      StorageType: gp3
      StorageEncrypted: !FindInMap [EnvironmentConfig, !Ref Environment, StorageEncrypted]
      VPCSecurityGroups:
        - !Ref DBSecurityGroupId
      DBSubnetGroupName: !Ref DBSubnetGroupName
      MultiAZ: !Equals [!Ref MultiAZ, "true"]
      BackupRetentionPeriod: !FindInMap [EnvironmentConfig, !Ref Environment, BackupRetentionPeriod]
      PreferredBackupWindow: "03:00-04:00"
      PreferredMaintenanceWindow: "sun:04:00-sun:05:00"
      AutoMinorVersionUpgrade: true
      PubliclyAccessible: false
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-db"
        - Key: Environment
          Value: !Ref Environment

Outputs:
  DBEndpoint:
    Description: "Database endpoint"
    Value: !GetAtt Database.Endpoint.Address

  DBPort:
    Description: "Database port"
    Value: !GetAtt Database.Endpoint.Port

  DBName:
    Description: "Database name"
    Value: !Ref DBName
```

---

# Exercise 4: Create EC2 Template

## File: templates/compute/ec2.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Nested Stack - EC2 Web Servers"

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "VPC ID"

  SubnetIds:
    Type: List<AWS::EC2::Subnet::Id>
    Description: "List of subnet IDs"

  WebSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "Web security group ID"

  AppSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "App security group ID"

  Environment:
    Type: String
    Default: "dev"

  InstanceType:
    Type: String
    Default: "t3.micro"
    Description: "EC2 instance type"

  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: "SSH key pair name"

  DBEndpoint:
    Type: String
    Description: "Database endpoint"

  DBName:
    Type: String
    Description: "Database name"

Resources:
  # IAM Role
  EC2Role:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-ec2-role"

  # Instance Profile
  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref EC2Role

  # Launch Template
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateName: !Sub "${AWS::StackName}-launch-template"
      LaunchTemplateData:
        InstanceType: !Ref InstanceType
        ImageId: !GetAtt LatestAmi.ImageId
        KeyName: !Ref KeyName
        IamInstanceProfile:
          Arn: !GetAtt InstanceProfile.Arn
        SecurityGroupIds:
          - !Ref WebSecurityGroupId
          - !Ref AppSecurityGroupId
        UserData:
          Fn::Base64: !Sub |
            #!/bin/bash -xe
            # Update system
            yum update -y
            
            # Install web server
            yum install -y httpd php mysql
            
            # Configure application
            cat > /var/www/html/config.php << EOF
            <?php
            define('DB_HOST', '${DBEndpoint}');
            define('DB_NAME', '${DBName}');
            ?>
            EOF
            
            # Start web server
            systemctl start httpd
            systemctl enable httpd
            
            # Signal success
            /opt/aws/bin/cfn-signal --exit-code 0 \
              --resource WebServerGroup \
              --stack ${AWS::StackName} \
              --region ${AWS::Region}
        TagSpecifications:
          - ResourceType: instance
            Tags:
              - Key: Name
                Value: !Sub "${AWS::StackName}-web"
              - Key: Environment
                Value: !Ref Environment

  # AMI Lookup (Lambda)
  LatestAmi:
    Type: Custom::LatestAmi
    Properties:
      ServiceToken: !GetAtt AmiLookupFunction.Arn
      Region: !Ref "AWS::Region"

  AmiLookupFunction:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.9
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Code:
        ZipFile: |
          import boto3
          import cfnresponse
          import json
          
          def handler(event, context):
              try:
                  region = event['ResourceProperties']['Region']
                  ec2 = boto3.client('ec2', region_name=region)
                  response = ec2.describe_images(
                      Owners=['amazon'],
                      Filters=[
                          {'Name': 'name', 'Values': ['amzn2-ami-hvm-*-x86_64-gp2']},
                          {'Name': 'state', 'Values': ['available']}
                      ]
                  )
                  latest = max(response['Images'], key=lambda x: x['CreationDate'])
                  cfnresponse.send(event, context, cfnresponse.SUCCESS, 
                      {'ImageId': latest['ImageId']})
              except Exception as e:
                  cfnresponse.send(event, context, cfnresponse.FAILED, {})

  LambdaRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: EC2DescribeImages
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: ec2:DescribeImages
                Resource: "*"

  # Auto Scaling Group
  WebServerGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    CreationPolicy:
      ResourceSignal:
        Count: 1
        Timeout: PT10M
    UpdatePolicy:
      AutoScalingRollingUpdate:
        MinInstancesInService: 0
        MaxBatchSize: 1
        PauseTime: PT5M
    Properties:
      VPCZoneIdentifier: !Ref SubnetIds
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
      MinSize: 1
      MaxSize: 3
      DesiredCapacity: 1
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web"
          PropagateAtLaunch: true
        - Key: Environment
          Value: !Ref Environment
          PropagateAtLaunch: true

Outputs:
  AutoScalingGroupName:
    Description: "Auto Scaling Group name"
    Value: !Ref WebServerGroup

  LaunchTemplateId:
    Description: "Launch Template ID"
    Value: !Ref LaunchTemplate
```

---

# Exercise 5: Create Master Template

## File: templates/master.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: |
  Master Stack - Three-tier Web Application
  Deploys VPC, Security Groups, RDS, and EC2 instances

Parameters:
  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]
    Description: "Deployment environment"

  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
    Description: "CIDR block for VPC"

  DBInstanceClass:
    Type: String
    Default: "db.t3.micro"
    Description: "Database instance class"

  DBName:
    Type: String
    Default: "myapp"
    Description: "Database name"

  DBUsername:
    Type: String
    Default: "admin"
    NoEcho: true
    Description: "Database username"

  DBPassword:
    Type: String
    NoEcho: true
    MinLength: 8
    Description: "Database password"

  InstanceType:
    Type: String
    Default: "t3.micro"
    Description: "EC2 instance type"

  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: "SSH key pair name"

  TemplateBucket:
    Type: String
    Description: "S3 bucket containing nested templates"

Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: "Environment"
        Parameters:
          - Environment
      - Label:
          default: "Network"
        Parameters:
          - VpcCidr
      - Label:
          default: "Database"
        Parameters:
          - DBInstanceClass
          - DBName
          - DBUsername
          - DBPassword
      - Label:
          default: "Compute"
        Parameters:
          - InstanceType
          - KeyName
      - Label:
          default: "Template Location"
        Parameters:
          - TemplateBucket

Resources:
  # Network Stack
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "https://${TemplateBucket}.s3.${AWS::Region}.${AWS::URLSuffix}/templates/networking/vpc.yaml"
      Parameters:
        VpcCidr: !Ref VpcCidr
        AvailabilityZones: !Split [",", !Join [",", !GetAZs ""]]
        Environment: !Ref Environment
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: StackType
          Value: Network

  # Security Stack
  SecurityStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "https://${TemplateBucket}.s3.${AWS::Region}.${AWS::URLSuffix}/templates/security/security-groups.yaml"
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        Environment: !Ref Environment
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: StackType
          Value: Security

  # Database Stack
  DatabaseStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "https://${TemplateBucket}.s3.${AWS::Region}.${AWS::URLSuffix}/templates/database/rds.yaml"
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        DBSubnetGroupName: !GetAtt NetworkStack.Outputs.DBSubnetGroupName
        DBSecurityGroupId: !GetAtt SecurityStack.Outputs.DBSecurityGroupId
        Environment: !Ref Environment
        DBInstanceClass: !Ref DBInstanceClass
        DBName: !Ref DBName
        DBUsername: !Ref DBUsername
        DBPassword: !Ref DBPassword
        MultiAZ: !If [IsProduction, "true", "false"]
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: StackType
          Value: Database

  # Compute Stack
  ComputeStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "https://${TemplateBucket}.s3.${AWS::Region}.${AWS::URLSuffix}/templates/compute/ec2.yaml"
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        SubnetIds: !Split [",", !GetAtt NetworkStack.Outputs.PublicSubnetIds]
        WebSecurityGroupId: !GetAtt SecurityStack.Outputs.WebSecurityGroupId
        AppSecurityGroupId: !GetAtt SecurityStack.Outputs.AppSecurityGroupId
        Environment: !Ref Environment
        InstanceType: !Ref InstanceType
        KeyName: !Ref KeyName
        DBEndpoint: !GetAtt DatabaseStack.Outputs.DBEndpoint
        DBName: !GetAtt DatabaseStack.Outputs.DBName
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: StackType
          Value: Compute

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]

Outputs:
  VpcId:
    Description: "VPC ID"
    Value: !GetAtt NetworkStack.Outputs.VpcId

  DBEndpoint:
    Description: "Database endpoint"
    Value: !GetAtt DatabaseStack.Outputs.DBEndpoint

  AutoScalingGroupName:
    Description: "Auto Scaling Group name"
    Value: !GetAtt ComputeStack.Outputs.AutoScalingGroupName

  StackNames:
    Description: "Nested stack names"
    Value: !Join [",", 
      - !Ref NetworkStack
      - !Ref SecurityStack
      - !Ref DatabaseStack
      - !Ref ComputeStack
    ]
```

---

# Exercise 6: Deploy the Stack

## Step 1: Upload Templates to S3

```bash
# Create S3 bucket for templates
BUCKET_NAME="my-cfn-templates-$(aws sts get-caller-identity --query Account --output text)"
aws s3 mb s3://$BUCKET_NAME

# Upload templates
aws s3 sync templates/ s3://$BUCKET_NAME/templates/

# Verify upload
aws s3 ls s3://$BUCKET_NAME/templates/ --recursive
```

## Step 2: Create Parameter File

## File: parameters/dev.yaml

```yaml
Parameters:
  Environment: dev
  VpcCidr: "10.0.0.0/16"
  DBInstanceClass: db.t3.micro
  DBName: myapp
  DBUsername: admin
  DBPassword: MySecurePassword123!
  InstanceType: t3.micro
  KeyName: my-key-pair
  TemplateBucket: my-cfn-templates-123456789012
```

## Step 3: Deploy

```bash
# Deploy master stack
aws cloudformation deploy \
  --stack-name myapp-dev \
  --template-file templates/master.yaml \
  --parameter-overrides \
      Environment=dev \
      VpcCidr=10.0.0.0/16 \
      DBInstanceClass=db.t3.micro \
      DBName=myapp \
      DBUsername=admin \
      DBPassword=MySecurePassword123! \
      InstanceType=t3.micro \
      KeyName=my-key-pair \
      TemplateBucket=$BUCKET_NAME \
  --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND

# Wait for completion
aws cloudformation wait stack-create-complete \
  --stack-name myapp-dev

# View stack outputs
aws cloudformation describe-stacks \
  --stack-name myapp-dev \
  --query "Stacks[0].Outputs"
```

## Step 4: Verify Deployment

```bash
# List all nested stacks
aws cloudformation list-stacks \
  --stack-status-filter CREATE_COMPLETE \
  --query "StackSummaries[?contains(StackName, 'myapp-dev')].StackName"

# View nested stack resources
aws cloudformation describe-stack-resources \
  --stack-name myapp-dev-NetworkStack-XXXXX
```

---

# Exercise 7: Cross-Stack References

Alternative approach using exports and imports:

## Export from Network Stack

```yaml
# templates/networking/vpc.yaml
Outputs:
  VpcId:
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"

  PublicSubnetIds:
    Value: !Join [",", [!Ref PublicSubnet1, !Ref PublicSubnet2]]
    Export:
      Name: !Sub "${AWS::StackName}-PublicSubnetIds"
```

## Import in Application Stack

```yaml
# templates/application/app.yaml
Parameters:
  NetworkStackName:
    Type: String
    Description: "Name of the network stack"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Select 
        - 0 
        - !Split [",", !ImportValue !Sub "${NetworkStackName}-PublicSubnetIds"]
      # ...
```

## Deploy with Cross-Stack References

```bash
# Deploy network stack first
aws cloudformation deploy \
  --stack-name myapp-network \
  --template-file templates/networking/vpc.yaml

# Deploy application stack (imports from network)
aws cloudformation deploy \
  --stack-name myapp-application \
  --template-file templates/application/app.yaml \
  --parameter-overrides NetworkStackName=myapp-network
```

---

# Troubleshooting Nested Stacks

## Issue 1: Template Not Found

```
Error: Template URL must reference a valid S3 object
```

**Solution:** Ensure templates are uploaded to S3:

```bash
# Check if template exists
aws s3 ls s3://$BUCKET_NAME/templates/master.yaml

# Re-upload if needed
aws s3 cp templates/master.yaml s3://$BUCKET_NAME/templates/
```

## Issue 2: Nested Stack Failed

```
Error: Embedded stack arn:aws:cloudformation:... was not successfully created
```

**Solution:** Check the nested stack events:

```bash
# Find the failed nested stack
aws cloudformation describe-stacks \
  --stack-name myapp-dev \
  --query "Stacks[0].Outputs"

# Check events of failed stack
aws cloudformation describe-stack-events \
  --stack-name myapp-dev-NetworkStack-XXXXX
```

## Issue 3: Circular Dependency

```
Error: Circular dependency between resources
```

**Solution:** Review `DependsOn` and resource references. Ensure nested stacks are ordered correctly.

---

# Cleanup

```bash
# Delete master stack (also deletes nested stacks)
aws cloudformation delete-stack --stack-name myapp-dev

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name myapp-dev

# Delete S3 bucket
aws s3 rb s3://$BUCKET_NAME --force
```

---

# Lab Summary

## What You Learned

1. **Nested Stacks**
   - Break large templates into components
   - Use `AWS::CloudFormation::Stack` resource type
   - Pass parameters between stacks
   - Reference outputs from nested stacks

2. **Cross-Stack References**
   - Export values from one stack
   - Import values in another stack
   - Use `!ImportValue` function
   - Manage dependencies between stacks

3. **Master Template Pattern**
   - Orchestrate multiple stacks
   - Pass outputs as inputs
   - Manage deployment order

## Best Practices

| Practice | Description |
|----------|-------------|
| Template Organization | Separate by function (network, security, compute) |
| Parameter Passing | Use stack parameters, not exports, for nested stacks |
| Naming Convention | Include stack name in resource names |
| Version Control | Store templates in Git, upload to S3 for deployment |
| Testing | Deploy to dev environment first |

---

# Next Steps

Continue to `08-lab-ec2-asg.md` to learn about EC2, Auto Scaling Groups, and Load Balancers.
