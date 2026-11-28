# CloudFormation Pseudo Parameters
## AWS-Provided Values Available in All Templates

---

# Overview

Pseudo parameters are predefined by AWS CloudFormation and available in all templates without being declared. They provide essential information about your stack.

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      # Use pseudo parameters without declaring them
      BucketName: !Sub "${AWS::AccountId}-${AWS::StackName}-${AWS::Region}"
```

---

# Complete List of Pseudo Parameters

| Parameter | Description | Example Value |
|-----------|-------------|---------------|
| `AWS::AccountId` | AWS account ID | `123456789012` |
| `AWS::Partition` | AWS partition | `aws`, `aws-cn`, `aws-gov` |
| `AWS::Region` | Current region | `us-east-1` |
| `AWS::StackName` | Stack name | `my-application-stack` |
| `AWS::StackId` | Stack ARN | `arn:aws:cloudformation:us-east-1:123456789012:stack/my-stack/guid` |
| `AWS::URLSuffix` | AWS URL suffix | `amazonaws.com` |
| `AWS::NotificationARNs` | Notification ARNs | `['arn:aws:sns:...']` |
| `AWS::NoValue` | Remove property | (Special value) |

---

# 1. AWS::AccountId

Returns the 12-digit AWS account ID.

## Syntax
```yaml
!Ref "AWS::AccountId"
```

## Use Cases

### Unique Resource Names
```yaml
Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      # Globally unique bucket name
      BucketName: !Sub "myapp-${AWS::AccountId}-${AWS::Region}-data"
      # Result: myapp-123456789012-us-east-1-data

  # ECR Repository
  ContainerRegistry:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: !Sub "${AWS::AccountId}/myapp"
```

### IAM Policies
```yaml
Resources:
  # S3 access policy with account ID
  S3AccessPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyName: S3Access
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
              - s3:PutObject
            Resource: !Sub 
              - "arn:aws:s3:::${BucketName}/*"
              - BucketName: !Ref DataBucket

  # Cross-account access
  CrossAccountRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub "arn:aws:iam::${AWS::AccountId}:root"
            Action: sts:AssumeRole
```

### Resource ARNs
```yaml
Resources:
  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "myapp-${AWS::StackName}-processor"
      Role: !Sub "arn:aws:iam::${AWS::AccountId}:role/${ServiceRole}"
      Environment:
        Variables:
          ACCOUNT_ID: !Ref "AWS::AccountId"
          DYNAMODB_TABLE: !Sub "arn:aws:dynamodb:${AWS::Region}:${AWS::AccountId}:table/${DataTable}"
```

---

# 2. AWS::Partition

Returns the AWS partition for the region.

## Partition Values

| Partition | Regions |
|-----------|---------|
| `aws` | Standard AWS regions (US, EU, AP, SA) |
| `aws-cn` | China regions (Beijing, Ningxia) |
| `aws-gov` | AWS GovCloud (US) |
| `aws-iso` | AWS ISO (US) |
| `aws-iso-b` | AWS ISOB (US) |

## Use Cases

### Dynamic ARN Construction
```yaml
Resources:
  # Works across all AWS partitions
  S3Bucket:
    Type: AWS::S3::Bucket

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
      PolicyName: S3Access
      Roles:
        - !Ref S3AccessRole
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
              - s3:PutObject
            Resource: !Sub 
              - "arn:${Partition}:s3:::${Bucket}/*"
              - Partition: !Ref "AWS::Partition"
                Bucket: !Ref S3Bucket
```

### Service Principal Names
```yaml
Resources:
  # Service principals that need partition
  EC2Role:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "ec2.${AWS::URLSuffix}"
            Action: sts:AssumeRole

  LambdaRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "lambda.${AWS::URLSuffix}"
            Action: sts:AssumeRole
```

### Works in All Environments
```yaml
# This template works in:
# - Standard AWS (aws)
# - AWS China (aws-cn)
# - AWS GovCloud (aws-gov)

Resources:
  # KMS Key with partition-aware ARN
  EncryptionKey:
    Type: AWS::KMS::Key
    Properties:
      Description: !Sub "${AWS::StackName} encryption key"
      KeyPolicy:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:root"
            Action: "kms:*"
            Resource: "*"
```

---

# 3. AWS::Region

Returns the AWS region where the stack is deployed.

## Syntax
```yaml
!Ref "AWS::Region"
```

## Use Cases

### Region-Specific Resources
```yaml
Mappings:
  RegionMap:
    us-east-1:
      AMI: "ami-0c55b159cbfafe1f0"
    us-west-2:
      AMI: "ami-003634241a72fc356"
    eu-west-1:
      AMI: "ami-047bb4163c506cd98"

Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !FindInMap [RegionMap, !Ref "AWS::Region", AMI]
      InstanceType: "t3.micro"
```

### Dynamic Endpoint URLs
```yaml
Resources:
  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      Environment:
        Variables:
          # Region-specific endpoints
          DYNAMODB_ENDPOINT: !Sub "https://dynamodb.${AWS::Region}.amazonaws.com"
          S3_ENDPOINT: !Sub "https://s3.${AWS::Region}.amazonaws.com"
          KINESIS_ENDPOINT: !Sub "https://kinesis.${AWS::Region}.amazonaws.com"

  # Route53 record
  ApiEndpoint:
    Type: AWS::Route53::RecordSet
    Properties:
      Name: !Sub "api.${DomainName}"
      Type: CNAME
      TTL: 300
      # Region-specific API Gateway endpoint
      ResourceRecords:
        - !Sub "${ApiId}.execute-api.${AWS::Region}.amazonaws.com"
```

### Resource Naming
```yaml
Resources:
  # Include region in resource names
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "myapp-${AWS::Region}-${AWS::AccountId}-data"

  # SNS Topic with region in name
  NotificationTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Sub "${AWS::StackName}-${AWS::Region}-alerts"

  # CloudWatch Log Group
  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/lambda/${AWS::StackName}-${AWS::Region}"
      RetentionInDays: 30
```

### ARN Construction
```yaml
Resources:
  # Full ARN with region
  DynamoDBTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-data"
      # ...

Outputs:
  TableArn:
    Value: !Sub "arn:aws:dynamodb:${AWS::Region}:${AWS::AccountId}:table/${DynamoDBTable}"
    Export:
      Name: !Sub "${AWS::StackName}-table-arn"

  # SQS Queue ARN
  QueueArn:
    Value: !Sub "arn:aws:sqs:${AWS::Region}:${AWS::AccountId}:${QueueName}"
    Export:
      Name: !Sub "${AWS::StackName}-queue-arn"
```

---

# 4. AWS::StackName

Returns the name of the CloudFormation stack.

## Syntax
```yaml
!Ref "AWS::StackName"
```

## Use Cases

### Resource Naming Convention
```yaml
Resources:
  # Consistent naming across all resources
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: "10.0.1.0/24"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-public-subnet"

  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: !Sub "${AWS::StackName} web security group"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web-sg"
```

### S3 Bucket Naming
```yaml
Resources:
  # Stack-scoped bucket names
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data-${AWS::AccountId}"
      # Ensures uniqueness across accounts

  LogBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-logs-${AWS::AccountId}"

  ArtifactBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-artifacts-${AWS::AccountId}"
```

### IAM Resource Names
```yaml
Resources:
  # IAM roles with stack name
  ExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub "${AWS::StackName}-execution-role"
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      InstanceProfileName: !Sub "${AWS::StackName}-instance-profile"
      Roles:
        - !Ref ExecutionRole

  # Policy names
  S3AccessPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyName: !Sub "${AWS::StackName}-s3-access"
      Roles:
        - !Ref ExecutionRole
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Action: s3:*
            Resource: "*"
```

### Lambda Function Names
```yaml
Resources:
  ProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-processor"
      Runtime: python3.9
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Environment:
        Variables:
          STACK_NAME: !Ref "AWS::StackName"
          LOG_GROUP: !Sub "/aws/lambda/${AWS::StackName}-processor"
```

### Log Group Naming
```yaml
Resources:
  # CloudWatch Log Groups
  ApiLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/apigateway/${AWS::StackName}-api"
      RetentionInDays: 30

  LambdaLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/lambda/${AWS::StackName}-processor"
      RetentionInDays: 30
```

### Tagging All Resources
```yaml
Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-vpc"
        - Key: Stack
          Value: !Ref "AWS::StackName"
        - Key: ManagedBy
          Value: CloudFormation

  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: "t3.micro"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-webserver"
        - Key: Stack
          Value: !Ref "AWS::StackName"
        - Key: ManagedBy
          Value: CloudFormation
```

---

# 5. AWS::StackId

Returns the unique identifier (ARN) of the stack.

## Syntax
```yaml
!Ref "AWS::StackId"
```

## Example Value
```
arn:aws:cloudformation:us-east-1:123456789012:stack/my-stack/1234abcd-12ab-34cd-56ef-1234567890ab
```

## Use Cases

### Debug Information
```yaml
Outputs:
  StackInfo:
    Description: "Full stack ARN"
    Value: !Ref "AWS::StackId"

  StackName:
    Description: "Stack name"
    Value: !Ref "AWS::StackName"

  StackRegion:
    Description: "Stack region"
    Value: !Ref "AWS::Region"

  AccountId:
    Description: "Account ID"
    Value: !Ref "AWS::AccountId"
```

### Lambda Environment
```yaml
Resources:
  ProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      Environment:
        Variables:
          STACK_ID: !Ref "AWS::StackId"
          STACK_NAME: !Ref "AWS::StackName"
          REGION: !Ref "AWS::Region"
          ACCOUNT_ID: !Ref "AWS::AccountId"
```

### CloudWatch Alarms
```yaml
Resources:
  HighCPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-high-cpu"
      AlarmDescription: !Sub |
        High CPU usage detected
        Stack: ${AWS::StackId}
        Region: ${AWS::Region}
      MetricName: CPUUtilization
      Namespace: AWS/EC2
      Statistic: Average
      Period: 300
      EvaluationPeriods: 2
      Threshold: 80
      ComparisonOperator: GreaterThanThreshold
```

---

# 6. AWS::URLSuffix

Returns the URL suffix for the AWS partition.

## URL Suffix Values

| Partition | URL Suffix |
|-----------|------------|
| `aws` | `amazonaws.com` |
| `aws-cn` | `amazonaws.com.cn` |
| `aws-gov` | `amazonaws.com` |

## Use Cases

### Service Endpoints
```yaml
Resources:
  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      Environment:
        Variables:
          # Region-specific endpoints
          S3_ENDPOINT: !Sub "https://s3.${AWS::URLSuffix}"
          DYNAMODB_ENDPOINT: !Sub "https://dynamodb.${AWS::Region}.${AWS::URLSuffix}"
          KINESIS_ENDPOINT: !Sub "https://kinesis.${AWS::Region}.${AWS::URLSuffix}"
          LAMBDA_ENDPOINT: !Sub "https://lambda.${AWS::Region}.${AWS::URLSuffix}"
```

### Service Principal Names
```yaml
Resources:
  # Service principals that need URL suffix
  EC2Role:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "ec2.${AWS::URLSuffix}"
            Action: sts:AssumeRole

  LambdaRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "lambda.${AWS::URLSuffix}"
            Action: sts:AssumeRole

  CodePipelineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "codepipeline.${AWS::URLSuffix}"
            Action: sts:AssumeRole
```

### Works in China Regions
```yaml
# This template works in both standard AWS and China regions

Resources:
  # API Gateway with correct endpoint
  ApiGateway:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: !Sub "${AWS::StackName}-api"

  # Works correctly in China (amazonaws.com.cn)
  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      Environment:
        Variables:
          API_ENDPOINT: !Sub "https://${ApiGateway}.execute-api.${AWS::Region}.${AWS::URLSuffix}"
```

---

# 7. AWS::NotificationARNs

Returns the Amazon SNS topic ARNs for notifications.

## Use Cases

### Stack Notifications
```yaml
# Set up notifications when creating/updating stack:
# aws cloudformation create-stack \
#   --stack-name my-stack \
#   --template-body file://template.yaml \
#   --notification-arns arn:aws:sns:us-east-1:123456789012:stack-notifications

# Access notification ARNs in template:
Resources:
  # Reference notification ARNs (if provided)
  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/cloudformation/${AWS::StackName}"
```

### CloudWatch Alarms
```yaml
Resources:
  HighCPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-high-cpu"
      MetricName: CPUUtilization
      Namespace: AWS/EC2
      Statistic: Average
      Period: 300
      EvaluationPeriods: 2
      Threshold: 80
      ComparisonOperator: GreaterThanThreshold
      # Use notification ARNs for alarm actions
      AlarmActions: !Ref "AWS::NotificationARNs"
```

---

# 8. AWS::NoValue

Special parameter that removes a property. Used with conditional logic.

## Syntax
```yaml
!Ref "AWS::NoValue"
```

## Use Cases

### Conditional Properties
```yaml
Parameters:
  EnableVersioning:
    Type: String
    Default: "false"
    AllowedValues: ["true", "false"]

Conditions:
  VersioningEnabled: !Equals [!Ref EnableVersioning, "true"]

Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      # Only set VersioningConfiguration if enabled
      VersioningConfiguration: !If
        - VersioningEnabled
        - Status: Enabled
        - !Ref "AWS::NoValue"  # Property removed if false
```

### Optional Encryption
```yaml
Parameters:
  EnableEncryption:
    Type: String
    Default: "true"
    AllowedValues: ["true", "false"]

Conditions:
  EncryptionEnabled: !Equals [!Ref EnableEncryption, "true"]

Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"
      # Optional encryption
      BucketEncryption: !If
        - EncryptionEnabled
        - ServerSideEncryptionConfiguration:
            - ServerSideEncryptionByDefault:
                SSEAlgorithm: "aws:kms"
                KMSMasterKeyID: !Ref EncryptionKey
        - !Ref "AWS::NoValue"  # No encryption if disabled
```

### Optional Database Properties
```yaml
Parameters:
  Environment:
    Type: String
    Default: "dev"

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]

Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceClass: "db.t3.micro"
      Engine: MySQL
      AllocatedStorage: 20
      # Production-only settings
      MultiAZ: !If [IsProduction, true, false]
      StorageEncrypted: !If [IsProduction, true, false]
      # Optional performance insights
      EnablePerformanceInsights: !If
        - IsProduction
        - true
        - !Ref "AWS::NoValue"
      PerformanceInsightsRetentionPeriod: !If
        - IsProduction
        - 7
        - !Ref "AWS::NoValue"
```

### Optional Tags
```yaml
Parameters:
  CostCenter:
    Type: String
    Default: ""
    Description: "Optional cost center tag"

Conditions:
  HasCostCenter: !Not [!Equals [!Ref CostCenter, ""]]

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: "ami-12345678"
      InstanceType: "t3.micro"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-instance"
        # Conditional tag
        - !If
          - HasCostCenter
          - Key: CostCenter
            Value: !Ref CostCenter
          - !Ref "AWS::NoValue"  # This won't work for lists
```

**Note:** `AWS::NoValue` works best for single properties. For lists (like Tags), use Conditions to include/exclude the entire list or use a different approach.

### Correct Pattern for Optional List Items
```yaml
Parameters:
  AdditionalTags:
    Type: String
    Default: ""
    Description: "Additional tags (JSON format)"

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-instance"
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation
      # AdditionalTags would need custom resource or macro to handle
```

### Optional Security Group Rules
```yaml
Parameters:
  EnableSSHAccess:
    Type: String
    Default: "false"
    AllowedValues: ["true", "false"]

Conditions:
  SSHEnabled: !Equals [!Ref EnableSSHAccess, "true"]

Resources:
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VPC
      GroupDescription: "Web security group"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: "0.0.0.0/0"
        # Optional SSH rule
        - !If
          - SSHEnabled
          - IpProtocol: tcp
            FromPort: 22
            ToPort: 22
            CidrIp: "0.0.0.0/0"
          - !Ref "AWS::NoValue"
```

---

# Practical Examples

## Complete Stack Information Output
```yaml
Outputs:
  # Stack identification
  StackName:
    Description: "Stack Name"
    Value: !Ref "AWS::StackName"
    Export:
      Name: !Sub "${AWS::StackName}-StackName"

  StackId:
    Description: "Stack ID"
    Value: !Ref "AWS::StackId"

  StackRegion:
    Description: "Deployment Region"
    Value: !Ref "AWS::Region"

  AccountId:
    Description: "AWS Account ID"
    Value: !Ref "AWS::AccountId"

  # Constructed values
  VpcId:
    Description: "VPC ID"
    Value: !Ref VPC
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"

  # Full resource ARN
  DataBucketArn:
    Description: "S3 Bucket ARN"
    Value: !Sub "arn:aws:s3:::${DataBucket}"
    Export:
      Name: !Sub "${AWS::StackName}-DataBucketArn"
```

## Multi-Region Deployment Template
```yaml
Parameters:
  Environment:
    Type: String
    Default: "prod"

Resources:
  # Resources automatically adapt to deployment region
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.0.0.0/16"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-${AWS::Region}-vpc"
        - Key: Environment
          Value: !Ref Environment
        - Key: Region
          Value: !Ref "AWS::Region"

  # Region-specific S3 bucket
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "myapp-${Environment}-${AWS::Region}-${AWS::AccountId}"
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: Stack
          Value: !Ref "AWS::StackName"

  # Lambda with all context
  ProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-${AWS::Region}-processor"
      Runtime: python3.9
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Environment:
        Variables:
          AWS_ACCOUNT_ID: !Ref "AWS::AccountId"
          AWS_REGION: !Ref "AWS::Region"
          STACK_NAME: !Ref "AWS::StackName"
          ENVIRONMENT: !Ref Environment
          DATA_BUCKET: !Ref DataBucket
```

## Cross-Partition Template
```yaml
# This template works in standard AWS, China, and GovCloud

Parameters:
  Environment:
    Type: String
    Default: "prod"

Resources:
  # KMS Key with partition-aware policy
  EncryptionKey:
    Type: AWS::KMS::Key
    Properties:
      Description: !Sub "${AWS::StackName} encryption key"
      KeyPolicy:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:root"
            Action: "kms:*"
            Resource: "*"
          - Effect: Allow
            Principal:
              Service: !Sub "lambda.${AWS::URLSuffix}"
            Action:
              - kms:Decrypt
              - kms:GenerateDataKey
            Resource: "*"

  # Lambda with correct service principal
  LambdaRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: !Sub "lambda.${AWS::URLSuffix}"
            Action: sts:AssumeRole

  LambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-processor"
      Role: !GetAtt LambdaRole.Arn
      Runtime: python3.9
      Handler: index.handler
      Environment:
        Variables:
          REGION: !Ref "AWS::Region"
          ACCOUNT: !Ref "AWS::AccountId"
```

---

# Summary Table

| Parameter | Use Case | Example |
|-----------|----------|---------|
| `AWS::AccountId` | Unique resource names, ARNs | `!Sub "${AWS::AccountId}-bucket"` |
| `AWS::Partition` | Cross-partition ARNs | `!Sub "arn:${AWS::Partition}:s3:::bucket"` |
| `AWS::Region` | Region-specific config | `!Sub "${AWS::Region}-data"` |
| `AWS::StackName` | Resource naming | `!Sub "${AWS::StackName}-vpc"` |
| `AWS::StackId` | Debug info, tracking | `!Ref "AWS::StackId"` |
| `AWS::URLSuffix` | Service endpoints | `!Sub "s3.${AWS::URLSuffix}"` |
| `AWS::NotificationARNs` | Alarm actions | `AlarmActions: !Ref "AWS::NotificationARNs"` |
| `AWS::NoValue` | Remove properties | `!If [Cond, Value, !Ref "AWS::NoValue"]` |

---

# Best Practices

1. **Use Stack Name in Resource Names**
   ```yaml
   BucketName: !Sub "${AWS::StackName}-${AWS::AccountId}-data"
   ```

2. **Include Account ID for Global Resources**
   ```yaml
   # S3 buckets must be globally unique
   BucketName: !Sub "myapp-${AWS::AccountId}-${AWS::Region}"
   ```

3. **Use Partition for Cross-Environment Templates**
   ```yaml
   Resource: !Sub "arn:${AWS::Partition}:s3:::${Bucket}"
   ```

4. **Tag All Resources with Stack Name**
   ```yaml
   Tags:
     - Key: Stack
       Value: !Ref "AWS::StackName"
   ```

5. **Output Key Pseudo Parameters**
   ```yaml
   Outputs:
     StackInfo:
       Value: !Sub "Stack: ${AWS::StackName}, Region: ${AWS::Region}"
   ```

---

# Next Steps

Continue to `05-best-practices.md` to learn CloudFormation best practices and design patterns.
