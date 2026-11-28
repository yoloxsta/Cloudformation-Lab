# CloudFormation Intrinsic Functions
## Complete Reference for Dynamic Templates

---

# Overview

Intrinsic functions are built-in functions that help you assign values to properties at runtime. They make your templates dynamic and reusable.

```yaml
# Without functions - hardcoded values
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: "my-bucket-name-12345"

# With functions - dynamic values
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-${Environment}-data"
```

---

# Function Syntax

## Long Form (JSON-style)
```yaml
BucketName: 
  Fn::Sub: "${AWS::StackName}-bucket"
```

## Short Form (YAML-style)
```yaml
BucketName: !Sub "${AWS::StackName}-bucket"
```

**Important:** Short form is preferred for readability, but long form is required when:
- Using multiple functions together
- Functions are nested inside certain properties

---

# 1. Ref (Reference)

Returns the value of a parameter or the physical ID of a resource.

## Syntax
```yaml
!Ref ParameterOrResource
```

## With Parameters
```yaml
Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "Select VPC"

Resources:
  Subnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VpcId  # Returns the VPC ID value
```

## With Resources
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket

  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          aws s3 sync s3://${MyBucket} /app  # Ref returns bucket name
```

## What Ref Returns

| Resource Type | What Ref Returns |
|--------------|------------------|
| AWS::EC2::Instance | Instance ID (i-12345678) |
| AWS::EC2::VPC | VPC ID (vpc-12345678) |
| AWS::EC2::SecurityGroup | Security Group ID (sg-12345678) |
| AWS::EC2::Subnet | Subnet ID (subnet-12345678) |
| AWS::S3::Bucket | Bucket name |
| AWS::RDS::DBInstance | Database instance identifier |
| AWS::Lambda::Function | Function name |
| AWS::IAM::Role | Role ARN |
| AWS::IAM::User | User name |
| Parameters | The parameter value |

---

# 2. GetAtt (Get Attribute)

Returns an attribute value from a resource.

## Syntax
```yaml
!GetAtt ResourceName.AttributeName
```

## Examples
```yaml
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: "ami-12345678"
      InstanceType: "t3.micro"

Outputs:
  # Get the public IP
  PublicIP:
    Value: !GetAtt MyInstance.PublicIp
  
  # Get the private IP
  PrivateIP:
    Value: !GetAtt MyInstance.PrivateIp
  
  # Get the ARN
  InstanceArn:
    Value: !GetAtt MyInstance.Arn

  # Get nested attributes (RDS endpoint)
  DBEndpoint:
    Value: !GetAtt Database.Endpoint.Address
  
  DBPort:
    Value: !GetAtt Database.Endpoint.Port
```

## Common GetAtt Attributes

### EC2 Instance
```yaml
!GetAtt Instance.PublicIp          # 54.123.45.67
!GetAtt Instance.PrivateIp         # 10.0.1.123
!GetAtt Instance.PublicDnsName     # ec2-54-123-45-67.compute.amazonaws.com
!GetAtt Instance.PrivateDnsName    # ip-10-0-1-123.ec2.internal
!GetAtt Instance.Arn               # arn:aws:ec2:region:account:instance/i-xxx
```

### S3 Bucket
```yaml
!GetAtt Bucket.Arn                 # arn:aws:s3:::bucket-name
!GetAtt Bucket.DomainName          # bucket-name.s3.amazonaws.com
!GetAtt Bucket.RegionalDomainName  # bucket-name.s3.region.amazonaws.com
!GetAtt Bucket.WebsiteURL          # http://bucket-name.s3-website-region.amazonaws.com
```

### RDS Instance
```yaml
!GetAtt DB.Endpoint.Address        # mydb.abc123.us-east-1.rds.amazonaws.com
!GetAtt DB.Endpoint.Port           # 3306
!GetAtt DB.DBInstanceArn           # arn:aws:rds:region:account:db:mydb
```

### Lambda Function
```yaml
!GetAtt Function.Arn               # arn:aws:lambda:region:account:function:name
!GetAtt Function.Name              # function-name
```

### IAM Role
```yaml
!GetAtt Role.Arn                   # arn:aws:iam::account:role/role-name
!GetAtt Role.RoleId                # AROA1234567890123456
```

### Load Balancer
```yaml
!GetAtt ALB.DNSName                # my-alb-123456.region.elb.amazonaws.com
!GetAtt ALB.LoadBalancerArn        # arn:aws:elasticloadbalancing:...
!GetAtt ALB.CanonicalHostedZoneID  # Z1234567890ABC
```

### DynamoDB Table
```yaml
!GetAtt Table.Arn                  # arn:aws:dynamodb:region:account:table/name
!GetAtt Table.StreamArn            # arn:aws:dynamodb:region:account:table/name/stream/xxx
```

---

# 3. Sub (Substitute)

Substitutes variables in a string. The most versatile function.

## Syntax
```yaml
!Sub "String with ${Variable}"
```

## Pseudo Parameters (Always Available)
```yaml
!Sub "${AWS::AccountId}"           # 123456789012
!Sub "${AWS::NotificationARNs}"    # Notification ARNs
!Sub "${AWS::NoValue}"             # Remove property
!Sub "${AWS::Partition}"           # aws, aws-cn, aws-gov
!Sub "${AWS::Region}"              # us-east-1
!Sub "${AWS::StackId}"             # arn:aws:cloudformation:region:account:stack/name/guid
!Sub "${AWS::StackName}"           # my-stack
!Sub "${AWS::URLSuffix}"           # amazonaws.com
```

## Basic Substitution
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      # Simple substitution
      BucketName: !Sub "${AWS::StackName}-${AWS::Region}-data"
      # Output: my-stack-us-east-1-data

      # Multiple substitutions
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-${Environment}-bucket"
        - Key: Stack
          Value: !Ref "AWS::StackName"
```

## Sub with Parameter Mapping
```yaml
Parameters:
  Environment:
    Type: String
    Default: "prod"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      Tags:
        - Key: Name
          # Map additional variables
          Value: !Sub 
            - "${StackName}-${Env}-webserver"
            - StackName: !Ref "AWS::StackName"
              Env: !Ref Environment
```

## Sub with GetAtt
```yaml
Resources:
  LoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: !Sub "${AWS::StackName}-alb"

  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      # Use GetAtt in Sub
      LoadBalancerArn: !Sub "${LoadBalancer.Arn}"
      # Or combine with other variables
      # Value: !Sub "arn:aws:elasticloadbalancing:${AWS::Region}:${AWS::AccountId}:loadbalancer/app/${LoadBalancer.Name}/xxx"
```

## Complex Sub Examples
```yaml
Resources:
  # S3 bucket with unique name
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::AccountId}-${AWS::StackName}-${AWS::Region}"

  # IAM policy with dynamic resources
  S3AccessPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
              - s3:PutObject
            Resource: !Sub "arn:aws:s3:::${DataBucket}/*"

  # CloudWatch alarm with dynamic namespace
  CPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-high-cpu"
      Namespace: !Sub "${ProjectName}/${ServiceName}"
      MetricName: CPUUtilization
      Dimensions:
        - Name: InstanceId
          Value: !Ref WebServer

  # Lambda environment variables
  ProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      Environment:
        Variables:
          BUCKET_NAME: !Ref DataBucket
          TABLE_NAME: !Ref DataTable
          REGION: !Ref "AWS::Region"
          # Complex variable
          DYNAMODB_ENDPOINT: !Sub "https://dynamodb.${AWS::Region}.amazonaws.com"
```

---

# 4. Join

Joins multiple strings into one with a delimiter.

## Syntax
```yaml
!Join [ delimiter, [ list of strings ] ]
```

## Examples
```yaml
Parameters:
  DomainName:
    Type: String
    Default: "example.com"

Resources:
  # Simple join
  RecordSet:
    Type: AWS::Route53::RecordSet
    Properties:
      Name: !Join [".", ["www", !Ref DomainName]]
      # Result: www.example.com

  # Multiple values
  FullName:
    Type: AWS::CloudFormation::WaitConditionHandle
    # Just for demonstration
    Properties: {}

Outputs:
  # Join with Ref values
  ConnectionString:
    Value: !Join 
      - ":"
      - - !GetAtt DB.Endpoint.Address
        - !GetAtt DB.Endpoint.Port
        - !Ref DBName
    # Result: mydb.abc123.rds.amazonaws.com:3306:mydb

  # Join with multiple parts
  WebsiteURL:
    Value: !Join
      - ""
      - - "https://"
        - !GetAtt LoadBalancer.DNSName
        - "/api/v1"
    # Result: https://my-alb.region.elb.amazonaws.com/api/v1

  # Comma-separated list
  SubnetIds:
    Value: !Join
      - ","
      - - !Ref Subnet1
        - !Ref Subnet2
        - !Ref Subnet3
    # Result: subnet-123,subnet-456,subnet-789
```

## Practical Use Cases

```yaml
Resources:
  # IAM policy with multiple resources
  S3AccessRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole

  S3AccessPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyName: S3AccessPolicy
      Roles:
        - !Ref S3AccessRole
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
            Resource: !Join
              - ""
              - - "arn:aws:s3:::"
                - !Ref DataBucket
                - "/*"

  # UserData script
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      UserData:
        Fn::Base64: !Join
          - "\n"
          - - "#!/bin/bash -xe"
            - "yum update -y"
            - !Sub "aws s3 sync s3://${DataBucket} /var/www/html"
            - "systemctl restart httpd"
```

---

# 5. Split

Splits a string into a list based on a delimiter.

## Syntax
```yaml
!Split [ delimiter, string ]
```

## Examples
```yaml
Parameters:
  SubnetIds:
    Type: CommaDelimitedList
    Default: "subnet-123,subnet-456,subnet-789"

Resources:
  # Split a comma-delimited string
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Select [0, !Split [",", !Ref SubnetIdsParameter]]

  # Split an ARN
  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Select 
        - 6
        - !Split [":", !GetAtt MyRole.Arn]
      # ARN: arn:aws:iam::123456789012:role/MyRole
      # Split: ["arn", "aws", "iam", "", "123456789012", "role/MyRole"]
      # Select [6]: "role/MyRole" → But wait, let's count...
      # [0]=arn, [1]=aws, [2]=iam, [3]="", [4]=account, [5]=role/MyRole
```

## Practical Example: Parse ARN
```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket

  # Extract bucket name from ARN
  BucketName:
    Type: AWS::CloudFormation::WaitConditionHandle
    Properties: {}

Outputs:
  BucketNameFromArn:
    Description: "Extract bucket name from ARN"
    Value: !Select [0, !Split [":::", !GetAtt MyBucket.Arn]]
    # ARN: arn:aws:s3:::my-bucket-name
    # After split on ":::": ["arn:aws:s3:", "my-bucket-name"]
    # Select [0]: Actually gets the prefix, need [1] for bucket name
```

## Split with Select Pattern
```yaml
# Get first element
!Select [0, !Split [",", "a,b,c"]]
# Result: "a"

# Get last element (need to know count)
!Select [2, !Split [",", "a,b,c"]]
# Result: "c"

# Split and use multiple values
Resources:
  Instance1:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Select [0, !Split [",", !Ref SubnetIds]]

  Instance2:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !Select [1, !Split [",", !Ref SubnetIds]]
```

---

# 6. Select

Returns a single element from a list.

## Syntax
```yaml
!Select [ index, list ]
```

## Examples
```yaml
Parameters:
  AvailabilityZones:
    Type: List<AWS::EC2::AvailabilityZone::Name>
    Description: "List of availability zones"

Resources:
  # Select first AZ
  Subnet1:
    Type: AWS::EC2::Subnet
    Properties:
      AvailabilityZone: !Select [0, !Ref AvailabilityZones]

  # Select second AZ
  Subnet2:
    Type: AWS::EC2::Subnet
    Properties:
      AvailabilityZone: !Select [1, !Ref AvailabilityZones]

  # Select from AZs pseudo parameter
  Subnet3:
    Type: AWS::EC2::Subnet
    Properties:
      AvailabilityZone: !Select [0, !GetAZs ""]
      # GetAZs returns list of AZs in the current region

  # Select from GetAZs with specific region
  Subnet4:
    Type: AWS::EC2::Subnet
    Properties:
      AvailabilityZone: !Select [1, !GetAZs !Ref "AWS::Region"]
```

## Select with Hard-coded Lists
```yaml
Resources:
  # Select from a hard-coded list
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Select 
        - 0
        - - "t3.micro"
          - "t3.small"
          - "t3.medium"
      # Result: "t3.micro"

  # Conditional selection
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !Select
        - !If [IsProduction, 2, 0]
        - - "db.t3.micro"
          - "db.t3.small"
          - "db.t3.medium"
          - "db.t3.large"
```

---

# 7. GetAZs

Returns a list of Availability Zones for a region.

## Syntax
```yaml
!GetAZs region
!GetAZs ""   # Use current region
```

## Examples
```yaml
Resources:
  # Subnet in first AZ
  SubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: "10.0.1.0/24"

  # Subnet in second AZ
  SubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: "10.0.2.0/24"

  # Subnet in third AZ
  SubnetC:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [2, !GetAZs ""]
      CidrBlock: "10.0.3.0/24"
```

## Creating Subnets in All AZs
```yaml
Resources:
  # Create subnets dynamically
  # Note: This is a simplified approach
  # For production, consider explicit subnet definitions
  
  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: "10.0.0.0/20"
      MapPublicIpOnLaunch: true

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: "10.0.16.0/20"
      MapPublicIpOnLaunch: true

  PublicSubnet3:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [2, !GetAZs ""]
      CidrBlock: "10.0.32.0/20"
      MapPublicIpOnLaunch: true
```

---

# 8. Base64

Encodes a string in Base64 format. Commonly used for EC2 UserData.

## Syntax
```yaml
!Base64 string
Fn::Base64: string
```

## Examples
```yaml
Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          # Update system
          yum update -y
          
          # Install web server
          yum install -y httpd php mysql
          
          # Start services
          systemctl start httpd
          systemctl enable httpd
          
          # Configure application
          cat > /var/www/html/index.php << EOF
          <?php
          echo "<h1>Hello from ${AWS::StackName}</h1>";
          ?>
          EOF
          
          # Signal CloudFormation
          /opt/aws/bin/cfn-signal --exit-code 0 \
            --resource WebServer \
            --stack ${AWS::StackName} \
            --region ${AWS::Region}
```

## Complex UserData with Multiple Functions
```yaml
Resources:
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      UserData:
        Fn::Base64:
          Fn::Sub: |
            #!/bin/bash -xe
            # Install AWS CLI
            pip install awscli
            
            # Download configuration from S3
            aws s3 cp s3://${ConfigBucket}/app.conf /etc/app/
            
            # Set up environment
            export DB_HOST="${Database.Endpoint.Address}"
            export DB_PORT="${Database.Endpoint.Port}"
            export DB_NAME="${DBName}"
            
            # Start application
            systemctl start myapp

Outputs:
  # Decode UserData for debugging (not recommended for production)
  UserDataDecoded:
    Value: "See UserData in instance metadata"
```

---

# 9. Cidr

Splits a CIDR block into smaller CIDR blocks.

## Syntax
```yaml
!Cidr [ ipBlock, count, cidrBits ]
```

Parameters:
- `ipBlock`: The CIDR block to split
- `count`: Number of CIDR blocks to generate
- `cidrBits`: Number of bits for each subnet

## How CidrBits Works

```
Original: 10.0.0.0/16 (65,536 addresses)

If cidrBits = 8:
- Each subnet is /24 (256 addresses)
- 16 + 8 = 24

If cidrBits = 4:
- Each subnet is /20 (4,096 addresses)
- 16 + 4 = 20
```

## Examples
```yaml
Parameters:
  VpcCidr:
    Type: String
    Default: "10.0.0.0/16"
    Description: "VPC CIDR Block"

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr

  # Create 6 subnets, each with /24 (256 addresses)
  # cidrBits = 8 means /16 + 8 = /24
  PublicSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: !Select [0, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.0.0/24

  PublicSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: !Select [1, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.1.0/24

  PrivateSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: !Select [2, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.2.0/24

  PrivateSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: !Select [3, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.3.0/24

  DatabaseSubnet1:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: !Select [4, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.4.0/24

  DatabaseSubnet2:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [1, !GetAZs ""]
      CidrBlock: !Select [5, !Cidr [!Ref VpcCidr, 6, 8]]
      # Result: 10.0.5.0/24
```

## Cidr Calculation Table

```
VPC CIDR: 10.0.0.0/16

Create 4 subnets with cidrBits=8 (each gets /24):
┌─────────────────┬──────────────────┐
│ Index           │ CIDR Block       │
├─────────────────┼──────────────────┤
│ Select [0, Cidr]│ 10.0.0.0/24      │
│ Select [1, Cidr]│ 10.0.1.0/24      │
│ Select [2, Cidr]│ 10.0.2.0/24      │
│ Select [3, Cidr]│ 10.0.3.0/24      │
└─────────────────┴──────────────────┘

Create 2 subnets with cidrBits=4 (each gets /20):
┌─────────────────┬──────────────────┐
│ Index           │ CIDR Block       │
├─────────────────┼──────────────────┤
│ Select [0, Cidr]│ 10.0.0.0/20      │
│ Select [1, Cidr]│ 10.0.16.0/20     │
└─────────────────┴──────────────────┘
```

---

# 10. ImportValue

Imports a value exported from another stack.

## Syntax
```yaml
!ImportValue ExportedValueName
```

## Exporting from Stack A
```yaml
# network-stack.yaml
AWSTemplateFormatVersion: "2010-09-09"

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.1.0/24"

Outputs:
  VpcId:
    Value: !Ref VPC
    Export:
      Name: "myapp-network-vpc-id"

  PublicSubnetId:
    Value: !Ref PublicSubnet
    Export:
      Name: "myapp-network-public-subnet"
```

## Importing in Stack B
```yaml
# application-stack.yaml
AWSTemplateFormatVersion: "2010-09-09"

Parameters:
  NetworkStackName:
    Type: String
    Default: "myapp-network"

Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      SubnetId: !ImportValue "myapp-network-public-subnet"
      # Or dynamic import
      # SubnetId: !ImportValue !Sub "${NetworkStackName}-public-subnet"

  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !ImportValue "myapp-network-vpc-id"
      GroupDescription: "Web server security group"
```

## ImportValue with Sub
```yaml
Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      # Dynamic import based on parameter
      SubnetId: !ImportValue 
        !Sub "${NetworkStackName}-public-subnet"
      
      # Import in IAM policy
      IamInstanceProfile: !Ref InstanceProfile

  S3AccessPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action: s3:*
            Resource: !ImportValue 
              !Sub "${DataStackName}-bucket-arn"
```

## Important Notes on Exports

```
┌────────────────────────────────────────────────────────┐
│                Export/Import Rules                      │
├────────────────────────────────────────────────────────┤
│ 1. Export names must be unique within a region/account │
│                                                        │
│ 2. Cannot delete a stack with exports in use           │
│                                                        │
│ 3. Cannot change an exported value while in use        │
│                                                        │
│ 4. Export names must be static (no !Ref or !Sub)       │
│    ✗ Export: Name: !Sub "${Stack}-value"  # WRONG     │
│    ✓ Export: Name: myapp-vpc            # CORRECT     │
│                                                        │
│ 5. Use !ImportValue with !Sub for dynamic names        │
│    ✓ !ImportValue !Sub "${StackName}-vpc"              │
└────────────────────────────────────────────────────────┘
```

---

# 11. FindInMap

Returns a value from a mapping based on keys.

## Syntax
```yaml
!FindInMap [ MapName, TopLevelKey, SecondLevelKey ]
```

## Examples
```yaml
Mappings:
  RegionMap:
    us-east-1:
      AMI: "ami-0c55b159cbfafe1f0"
      Name: "N. Virginia"
    us-west-2:
      AMI: "ami-003634241a72fc356"
      Name: "Oregon"

  EnvironmentConfig:
    dev:
      InstanceType: "t3.micro"
      DBClass: "db.t3.micro"
      MultiAZ: false
    prod:
      InstanceType: "t3.large"
      DBClass: "db.t3.medium"
      MultiAZ: true

Resources:
  # Single lookup
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap [RegionMap, !Ref "AWS::Region", AMI]
      InstanceType: !FindInMap [EnvironmentConfig, !Ref Environment, InstanceType]

  # Multiple lookups
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !FindInMap [EnvironmentConfig, !Ref Environment, DBClass]
      MultiAZ: !FindInMap [EnvironmentConfig, !Ref Environment, MultiAZ]
```

## Three-Level Mapping
```yaml
Mappings:
  AMIMap:
    us-east-1:
      AmazonLinux2:
        x64: "ami-0c55b159cbfafe1f0"
        ARM: "ami-0aa2b7722dc1ea672"
      Ubuntu:
        x64: "ami-0a887e403c0d3e2c9"
    us-west-2:
      AmazonLinux2:
        x64: "ami-003634241a72fc356"
        ARM: "ami-08e2d40b1b7cb7c1a"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      # FindInMap only supports 2 levels directly
      # For 3+ levels, combine with Sub
      ImageId: !FindInMap 
        - AMIMap
        - !Ref "AWS::Region"
        - !Sub "AmazonLinux2${Architecture}"
```

---

# 12. If

Returns one value if a condition is true, another if false.

## Syntax
```yaml
!If [ ConditionName, ValueIfTrue, ValueIfFalse ]
```

## Examples
```yaml
Parameters:
  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "prod"]

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]

Resources:
  # Conditional instance type
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !If 
        - IsProduction
        - "t3.large"
        - "t3.micro"

  # Conditional encryption
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      # Conditional encryption
      BucketEncryption: !If
        - IsProduction
        - ServerSideEncryptionConfiguration:
            - ServerSideEncryptionByDefault:
                SSEAlgorithm: "aws:kms"
        - !Ref "AWS::NoValue"  # Remove property for dev

  # Conditional database settings
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !If [IsProduction, "db.t3.medium", "db.t3.micro"]
      MultiAZ: !If [IsProduction, true, false]
      StorageEncrypted: !If [IsProduction, true, false]
      AllocatedStorage: !If [IsProduction, 100, 20]
```

## Nested If
```yaml
Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]
  IsStaging: !Equals [!Ref Environment, "staging"]

Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: !If
        - IsProduction
        - "db.t3.large"
        - !If
          - IsStaging
          - "db.t3.medium"
          - "db.t3.micro"
      # Result:
      # prod  → db.t3.large
      # staging → db.t3.medium
      # dev   → db.t3.micro
```

---

# 13. Equals

Compares two values. Returns true if equal.

## Syntax
```yaml
!Equals [ value1, value2 ]
```

## Examples
```yaml
Conditions:
  # String comparison
  IsProduction: !Equals [!Ref Environment, "prod"]
  
  # Boolean comparison
  EncryptionEnabled: !Equals [!Ref EnableEncryption, "true"]
  
  # Number comparison
  IsDefaultPort: !Equals [!Ref Port, 3306]

  # Compare with pseudo parameter
  IsUSEast1: !Equals [!Ref "AWS::Region", "us-east-1"]
```

---

# 14. And, Or, Not

Logical operators for combining conditions.

## Syntax
```yaml
!And [ condition1, condition2, ... ]
!Or [ condition1, condition2, ... ]
!Not [ condition ]
```

## Examples
```yaml
Parameters:
  Environment:
    Type: String
    Default: "dev"

  EnableEncryption:
    Type: String
    Default: "true"
    AllowedValues: ["true", "false"]

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]
  IsStaging: !Equals [!Ref Environment, "staging"]
  EncryptionEnabled: !Equals [!Ref EnableEncryption, "true"]
  
  # And - all conditions must be true
  IsProductionAndEncrypted: !And
    - !Equals [!Ref Environment, "prod"]
    - !Equals [!Ref EnableEncryption, "true"]
  
  # Or - at least one condition must be true
  IsNonProduction: !Or
    - !Equals [!Ref Environment, "dev"]
    - !Equals [!Ref Environment, "staging"]
  
  # Not - negates the condition
  IsNotProduction: !Not [!Equals [!Ref Environment, "prod"]]
  
  # Complex combinations
  ShouldEncrypt: !Or
    - !Equals [!Ref Environment, "prod"]
    - !And
      - !Equals [!Ref Environment, "staging"]
      - !Equals [!Ref EnableEncryption, "true"]

Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      # Encrypt if production OR (staging AND encryption enabled)
      StorageEncrypted: !If [ShouldEncrypt, true, false]
```

---

# 15. Not

Negates a condition.

```yaml
Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]
  IsNotProduction: !Not [!Equals [!Ref Environment, "prod"]]
```

---

# 16. Contains

Checks if a value exists in a list. Used only in Rules.

## Syntax
```yaml
!Contains [ list, value ]
```

## Examples
```yaml
Rules:
  # Validate instance type
  ValidInstanceType:
    Assertions:
      - Assert: !Contains
          - - "t3.micro"
            - "t3.small"
            - "t3.medium"
            - "t3.large"
          - !Ref InstanceType
        AssertDescription: "Instance type must be t3.micro, t3.small, t3.medium, or t3.large"

  # Validate environment
  ValidEnvironment:
    Assertions:
      - Assert: !Contains
          - ["dev", "staging", "prod"]
          - !Ref Environment
        AssertDescription: "Environment must be dev, staging, or prod"
```

---

# 17. Each Member In, Value All

Advanced functions for Rules (Less commonly used).

```yaml
Rules:
  # EachMemberIn - check if all members of one list are in another
  AllSubnetsValid:
    Assertions:
      - Assert:
          !EachMemberIn
            - !Ref SubnetIds
            - - subnet-123
              - subnet-456
              - subnet-789
        AssertDescription: "All subnets must be from the allowed list"
```

---

# 18. Transform

Used for macros and AWS::Include.

## AWS::Include
```yaml
Resources:
  # Include external template content
  TemplateContent:
    Type: AWS::CloudFormation::WaitConditionHandle
    Metadata:
      Transform: AWS::Include
      Location: s3://my-bucket/templates/shared-metadata.yaml
```

## Custom Macro
```yaml
Transform: MyMacroName

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    # Macro will process this resource
```

---

# Function Combinations (Advanced)

## Nested Functions

```yaml
Resources:
  # Complex nested functions
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap 
        - RegionMap
        - !Ref "AWS::Region"
        - !If 
          - IsProduction
          - "ProductionAMI"
          - "DevelopmentAMI"
      
      Tags:
        - Key: Name
          Value: !Join
            - "-"
            - - !Select [0, !Split [",", !Ref ServerList]]
              - !Ref Environment
              - !Ref "AWS::Region"

  # UserData with multiple functions
  UserData: !Sub |
    #!/bin/bash
    BUCKET=${DataBucket}
    DB_ENDPOINT=${Database.Endpoint.Address}
    DB_PORT=${Database.Endpoint.Port}
```

## Combining Sub with GetAtt
```yaml
Resources:
  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      # GetAtt in Sub
      LoadBalancerArn: !Sub "${LoadBalancer.Arn}"
      
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Sub "${WebTargetGroup.Arn}"

  # Route53 record
  DNSRecord:
    Type: AWS::Route53::RecordSet
    Properties:
      Name: !Sub "api.${DomainName}"
      Type: A
      AliasTarget:
        DNSName: !GetAtt LoadBalancer.DNSName
        HostedZoneId: !GetAtt LoadBalancer.CanonicalHostedZoneID
```

---

# Quick Reference Table

| Function | Purpose | Example |
|----------|---------|---------|
| `!Ref` | Reference parameter/resource | `!Ref MyBucket` |
| `!GetAtt` | Get resource attribute | `!GetAtt Instance.PublicIp` |
| `!Sub` | String substitution | `!Sub "${AWS::StackName}-bucket"` |
| `!Join` | Join strings | `!Join [".", ["www", "example.com"]]` |
| `!Split` | Split string | `!Split [",", "a,b,c"]` |
| `!Select` | Select from list | `!Select [0, !GetAZs ""]` |
| `!GetAZs` | Get availability zones | `!GetAZs ""` |
| `!Base64` | Base64 encode | `!Base64 "string"` |
| `!Cidr` | Split CIDR blocks | `!Cidr [10.0.0.0/16, 6, 8]` |
| `!ImportValue` | Import export value | `!ImportValue "myapp-vpc"` |
| `!FindInMap` | Look up in mappings | `!FindInMap [Map, Key1, Key2]` |
| `!If` | Conditional value | `!If [Condition, TrueVal, FalseVal]` |
| `!Equals` | Compare values | `!Equals [!Ref Env, "prod"]` |
| `!And` | Logical AND | `!And [Cond1, Cond2]` |
| `!Or` | Logical OR | `!Or [Cond1, Cond2]` |
| `!Not` | Logical NOT | `!Not [Condition]` |
| `!Contains` | Check list membership | `!Contains [[a,b,c], "a"]` |

---

# Next Steps

Continue to `04-pseudo-parameters.md` to learn about AWS-provided parameters available in all templates.
