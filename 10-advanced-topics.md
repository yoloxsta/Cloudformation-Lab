# Advanced CloudFormation Topics
## Enterprise Patterns and Advanced Techniques

---

# Overview

This guide covers advanced CloudFormation topics for enterprise deployments:

1. Custom Resources
2. Macros and Transforms
3. Stack Sets
4. Drift Detection
5. Stack Policies
6. Change Sets in Depth
7. Troubleshooting Complex Issues

---

# 1. Custom Resources

Custom Resources allow you to write custom logic for resources not natively supported by CloudFormation.

## How Custom Resources Work

```
┌─────────────────┐     Create/Update/Delete    ┌──────────────────┐
│  CloudFormation │ ─────────────────────────────▶│   SNS Topic or   │
│     Engine      │                              │  Lambda Function │
└─────────────────┘                              └──────────────────┘
         │                                                │
         │                                                │
         │           Response (with Physical ID)          │
         │◀───────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│    Resource     │
│    Created      │
└─────────────────┘
```

## Custom Resource with Lambda

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Custom Resource Example - Generate UUID"

Resources:
  # Lambda Function for Custom Resource
  UUIDGeneratorFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-uuid-generator"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        ZipFile: |
          import json
          import uuid
          import cfnresponse
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  # Generate UUID
                  resource_id = str(uuid.uuid4())
                  
                  # Send success response
                  cfnresponse.send(
                      event, context, cfnresponse.SUCCESS,
                      {'UUID': resource_id},
                      resource_id
                  )
              except Exception as e:
                  # Send failure response
                  cfnresponse.send(
                      event, context, cfnresponse.FAILED,
                      {'Error': str(e)}
                  )

  LambdaExecutionRole:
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

  # Custom Resource
  MyUUID:
    Type: Custom::UUID
    Properties:
      ServiceToken: !GetAtt UUIDGeneratorFunction.Arn

Outputs:
  GeneratedUUID:
    Value: !GetAtt MyUUID.UUID
```

## Custom Resource for S3 Bucket Cleanup

```yaml
Resources:
  # Lambda to empty S3 bucket before deletion
  BucketEmptierFunction:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Code:
        ZipFile: |
          import json
          import boto3
          import cfnresponse
          
          s3 = boto3.client('s3')
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              bucket = event['ResourceProperties']['BucketName']
              
              try:
                  if event['RequestType'] == 'Delete':
                      # Empty bucket
                      objects = s3.list_objects_v2(Bucket=bucket)
                      if 'Contents' in objects:
                          for obj in objects['Contents']:
                              s3.delete_object(Bucket=bucket, Key=obj['Key'])
                  
                  cfnresponse.send(event, context, cfnresponse.SUCCESS, {})
              except Exception as e:
                  cfnresponse.send(event, context, cfnresponse.FAILED, {'Error': str(e)})

  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: S3Access
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:ListBucket
                  - s3:DeleteObject
                Resource:
                  - !Sub "arn:aws:s3:::${DataBucket}"
                  - !Sub "arn:aws:s3:::${DataBucket}/*"

  # S3 Bucket
  DataBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data"

  # Custom Resource to empty bucket
  EmptyBucket:
    Type: Custom::BucketEmptier
    Properties:
      ServiceToken: !GetAtt BucketEmptierFunction.Arn
      BucketName: !Ref DataBucket

Outputs:
  BucketName:
    Value: !Ref DataBucket
```

---

# 2. Macros and Transforms

Macros allow you to transform templates before processing.

## AWS::Serverless Transform (SAM)

```yaml
Transform: AWS::Serverless-2016-10-31

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: ./src
      Handler: app.handler
      Runtime: python3.11
      Events:
        Api:
          Type: HttpApi
          Properties:
            Path: /hello
            Method: GET
      Environment:
        Variables:
          TABLE_NAME: !Ref MyTable

  MyTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey:
        Name: id
        Type: String
```

## AWS::Include Transform

```yaml
Resources:
  # Include external template content
  IncludedContent:
    Type: AWS::CloudFormation::WaitConditionHandle
    Metadata:
      Transform: AWS::Include
      Location: s3://my-bucket/templates/shared-metadata.yaml
```

## Custom Macro

```yaml
# Register macro in one stack
Resources:
  TransformFunction:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt TransformRole.Arn
      Code:
        ZipFile: |
          def handler(event, context):
              # Process template
              template = event['fragment']
              
              # Add default tags to all resources
              for resource_name, resource in template.get('Resources', {}).items():
                  if 'Properties' not in resource:
                      resource['Properties'] = {}
                  if 'Tags' not in resource['Properties']:
                      resource['Properties']['Tags'] = []
                  
                  resource['Properties']['Tags'].extend([
                      {'Key': 'StackName', 'Value': event['templateParameterValues']['AWS::StackName']},
                      {'Key': 'AccountId', 'Value': event['templateParameterValues']['AWS::AccountId']}
                  ])
              
              return {
                  'requestId': event['requestId'],
                  'status': 'success',
                  'fragment': template
              }

  TransformRole:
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

  Transform:
    Type: AWS::CloudFormation::Macro
    Properties:
      Name: AddDefaultTags
      Description: "Adds default tags to all resources"
      FunctionName: !Ref TransformFunction

# Use macro in another template
Transform: AddDefaultTags

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    # Tags will be added automatically
```

---

# 3. Stack Sets

Stack Sets deploy stacks across multiple accounts and regions.

## Stack Set Architecture

```
                    ┌─────────────────────┐
                    │   Administrator     │
                    │      Account        │
                    │                     │
                    │  ┌───────────────┐  │
                    │  │  Stack Set    │  │
                    │  │  Definition   │  │
                    │  └───────────────┘  │
                    └──────────┬──────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ▼                  ▼                  ▼
    ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
    │   Target     │   │   Target     │   │   Target     │
    │  Account A   │   │  Account B   │   │  Account C   │
    │              │   │              │   │              │
    │ ┌──────────┐ │   │ ┌──────────┐ │   │ ┌──────────┐ │
    │ │Stack Inst│ │   │ │Stack Inst│ │   │ │Stack Inst│ │
    │ │Region 1  │ │   │ │Region 1  │ │   │ │Region 1  │ │
    │ └──────────┘ │   │ └──────────┘ │   │ └──────────┘ │
    │ ┌──────────┐ │   │ ┌──────────┐ │   │ ┌──────────┐ │
    │ │Stack Inst│ │   │ │Stack Inst│ │   │ │Stack Inst│ │
    │ │Region 2  │ │   │ │Region 2  │ │   │ │Region 2  │ │
    │ └──────────┘ │   │ └──────────┘ │   │ └──────────┘ │
    └──────────────┘   └──────────────┘   └──────────────┘
```

## Create Stack Set Template

```yaml
# baseline-security.yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Security baseline for all accounts"

Parameters:
  AllowedCidrBlocks:
    Type: CommaDelimitedList
    Description: "Allowed CIDR blocks for SSH"

Resources:
  # Default security group rules
  DefaultSecurityGroupIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !GetAtt VPC.DefaultSecurityGroup
      IpProtocol: -1
      SourceSecurityGroupId: !GetAtt VPC.DefaultSecurityGroup

  # CloudTrail
  CloudTrail:
    Type: AWS::CloudTrail::Trail
    Properties:
      TrailName: !Sub "${AWS::StackName}-trail"
      IsLogging: true
      S3BucketName: !Ref TrailBucket
      IncludeGlobalServiceEvents: true
      IsMultiRegionTrail: true

  TrailBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-cloudtrail-${AWS::AccountId}"
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms

  # Config Rule
  ConfigRule:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: !Sub "${AWS::StackName}-encrypted-volumes"
      Description: "Check that EBS volumes are encrypted"
      Scope:
        ComplianceResourceTypes:
          - AWS::EC2::Volume
      Source:
        Owner: AWS
        SourceIdentifier: ENCRYPTED_VOLUMES
```

## Deploy Stack Set (CLI)

```bash
# Create stack set
aws cloudformation create-stack-set \
  --stack-set-name security-baseline \
  --template-body file://baseline-security.yaml \
  --description "Security baseline for all accounts"

# Create stack instances
aws cloudformation create-stack-instances \
  --stack-set-name security-baseline \
  --accounts 111111111111 222222222222 333333333333 \
  --regions us-east-1 us-west-2 eu-west-1

# Check status
aws cloudformation describe-stack-set \
  --stack-set-name security-baseline

# List stack instances
aws cloudformation list-stack-instances \
  --stack-set-name security-baseline

# Update stack set
aws cloudformation update-stack-set \
  --stack-set-name security-baseline \
  --template-body file://baseline-security.yaml

# Delete stack instances
aws cloudformation delete-stack-instances \
  --stack-set-name security-baseline \
  --accounts 111111111111 \
  --regions us-east-1

# Delete stack set
aws cloudformation delete-stack-set \
  --stack-set-name security-baseline
```

---

# 4. Drift Detection

Drift detection identifies manual changes to stack resources.

## Run Drift Detection

```bash
# Detect drift on a stack
aws cloudformation detect-stack-drift \
  --stack-name my-stack

# Wait for completion
aws cloudformation wait stack-drift-detection-complete \
  --stack-name my-stack

# View drift results
aws cloudformation describe-stack-resource-drifts \
  --stack-name my-stack

# Detect drift on stack set
aws cloudformation detect-stack-set-drift \
  --stack-set-name my-stack-set
```

## Drift Detection Results

```json
{
  "StackResourceDriftStatus": "MODIFIED",
  "ActualProperties": {
    "BucketName": "my-bucket",
    "VersioningConfiguration": {
      "Status": "Enabled"
    }
  },
  "ExpectedProperties": {
    "BucketName": "my-bucket",
    "VersioningConfiguration": {
      "Status": "Suspended"
    }
  },
  "PropertyDifferences": [
    {
      "PropertyPath": "/VersioningConfiguration/Status",
      "ActualValue": "Enabled",
      "ExpectedValue": "Suspended",
      "DifferenceType": "NOT_EQUAL"
    }
  ]
}
```

## Handling Drift

```bash
# Option 1: Update stack to match actual (adopt changes)
aws cloudformation update-stack \
  --stack-name my-stack \
  --template-body file://updated-template.yaml

# Option 2: Revert to expected configuration
# Use AWS console or CLI to manually change resource back

# Option 3: Import drifted resource into new stack
aws cloudformation create-stack \
  --stack-name new-stack \
  --template-body file://template.yaml \
  --resources-to-import '[{"ResourceType":"AWS::S3::Bucket","LogicalResourceId":"MyBucket","ResourceIdentifier":{"BucketName":"my-bucket"}}]'
```

---

# 5. Stack Policies

Stack policies protect resources from accidental updates or deletions.

## Define Stack Policy

```json
{
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "Update:Replace",
        "Update:Delete"
      ],
      "Principal": "*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ResourceType": [
            "AWS::RDS::DBInstance",
            "AWS::S3::Bucket"
          ]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "Update:*",
      "Principal": "*",
      "Resource": "*"
    }
  ]
}
```

## Apply Stack Policy

```bash
# Apply during stack creation
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --stack-policy-body file://policy.json

# Apply policy to existing stack
aws cloudformation set-stack-policy \
  --stack-name my-stack \
  --stack-policy-body file://policy.json

# Update with override
aws cloudformation update-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --stack-policy-during-update-body file://temp-policy.json
```

## Stack Policy in Template

```yaml
Resources:
  ProtectedDatabase:
    Type: AWS::RDS::DBInstance
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      DBInstanceClass: db.t3.micro
      Engine: MySQL
      # ...

  # Use metadata to document protection
  DatabaseProtection:
    Type: AWS::CloudFormation::WaitConditionHandle
    Metadata:
      StackPolicy: |
        Protected resources:
          - ProtectedDatabase (RDS)
        Actions denied: Update:Replace, Update:Delete
```

---

# 6. Change Sets in Depth

Change Sets preview changes before execution.

## Change Set Workflow

```
┌────────────────┐
│ Updated        │
│ Template       │
└───────┬────────┘
        │
        ▼
┌────────────────┐     ┌────────────────┐
│ Create Change  │────▶│ Review Changes │
│     Set        │     │  (Approve/Reject)
└────────────────┘     └───────┬────────┘
                               │
                               ▼
                       ┌────────────────┐
                       │ Execute Change │
                       │     Set        │
                       └────────────────┘
```

## Create and Review Change Sets

```bash
# Create change set
aws cloudformation create-change-set \
  --stack-name my-stack \
  --change-set-name add-encryption \
  --template-body file://template.yaml \
  --description "Add encryption to S3 bucket"

# Wait for creation
aws cloudformation wait change-set-create-complete \
  --stack-name my-stack \
  --change-set-name add-encryption

# View change set
aws cloudformation describe-change-set \
  --stack-name my-stack \
  --change-set-name add-encryption

# Execute if approved
aws cloudformation execute-change-set \
  --stack-name my-stack \
  --change-set-name add-encryption

# Or delete if rejected
aws cloudformation delete-change-set \
  --stack-name my-stack \
  --change-set-name add-encryption
```

## Change Set Output

```json
{
  "ChangeSetName": "add-encryption",
  "ChangeSetId": "arn:aws:cloudformation:...",
  "StackName": "my-stack",
  "Status": "CREATE_COMPLETE",
  "Changes": [
    {
      "Type": "Resource",
      "ResourceChange": {
        "Action": "Modify",
        "LogicalResourceId": "DataBucket",
        "PhysicalResourceId": "my-stack-data-bucket",
        "ResourceType": "AWS::S3::Bucket",
        "Replacement": "False",
        "Scope": ["Properties"],
        "Details": [
          {
            "Target": {
              "Attribute": "Properties",
              "Name": "BucketEncryption"
            },
            "Evaluation": "Static",
            "ChangeSource": "DirectModification"
          }
        ]
      }
    }
  ]
}
```

## Change Set Actions

| Action | Description |
|--------|-------------|
| `Add` | New resource will be created |
| `Modify` | Existing resource will be updated |
| `Remove` | Resource will be deleted |
| `Import` | Existing resource will be imported |
| `DirectModification` | Properties will change |

## Replacement Scenarios

```yaml
Resources:
  # Resources that require replacement on certain changes
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-12345    # Change requires replacement
      InstanceType: t3.micro # Change can be modified in-place
      # ...

  # Use UpdateReplacePolicy
  Database:
    Type: AWS::RDS::DBInstance
    UpdateReplacePolicy: Snapshot  # Create snapshot before replacement
    Properties:
      AllocatedStorage: 20  # Change can be modified in-place
      DBInstanceClass: db.t3.micro  # Change requires replacement
```

---

# 7. Troubleshooting Complex Issues

## Stack Events

```bash
# View all stack events
aws cloudformation describe-stack-events \
  --stack-name my-stack

# Filter for failures
aws cloudformation describe-stack-events \
  --stack-name my-stack \
  --query "StackEvents[?ResourceStatus=='CREATE_FAILED']"

# Get specific resource event
aws cloudformation describe-stack-events \
  --stack-name my-stack \
  --query "StackEvents[?LogicalResourceId=='MyResource']"
```

## Common Errors and Solutions

### Error: Insufficient Permissions

```
API: ec2:RunInstances User: arn:aws:iam::123456789012:user/test is not authorized
```

**Solution:**
```bash
# Check stack execution role
aws cloudformation describe-stacks \
  --stack-name my-stack \
  --query "Stacks[0].RoleARN"

# Or use --role-arn when creating stack
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --role-arn arn:aws:iam::123456789012:role/CloudFormationRole
```

### Error: Resource Limit Exceeded

```
The following resource(s) failed to create: [MyVPC]. 
VPC Limit Exceeded.
```

**Solution:**
```bash
# Check current limits
aws ec2 describe-account-attributes \
  --attribute-names vpc-max-security-groups-per-vpc

# Request limit increase via AWS Support
```

### Error: Circular Dependency

```
Circular dependency between resources: [ResourceA, ResourceB]
```

**Solution:**
```yaml
# BAD: Circular dependency
Resources:
  ResourceA:
    Properties:
      Value: !Ref ResourceB  # Depends on B

  ResourceB:
    Properties:
      Value: !Ref ResourceA  # Depends on A

# GOOD: Remove circular reference
Resources:
  ResourceA:
    Properties:
      Value: !Ref SomeOtherResource

  ResourceB:
    Properties:
      Value: !Ref ResourceA  # Only B depends on A
```

### Error: Template Too Large

```
Template body size exceeds the limit of 51,200 bytes
```

**Solution:**
```bash
# Upload to S3 and reference
aws s3 cp template.yaml s3://my-bucket/templates/

# Use S3 URL
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-url https://my-bucket.s3.amazonaws.com/templates/template.yaml

# Or use nested stacks to break up template
```

### Error: Resource Not Found

```
Template references unknown resource: MyBucket
```

**Solution:**
```bash
# Validate template
aws cloudformation validate-template \
  --template-body file://template.yaml

# Check for typos in logical IDs
# Ensure !Ref uses exact logical ID
```

## Debugging Custom Resources

```bash
# Check Lambda logs
aws logs tail /aws/lambda/my-custom-resource-function --follow

# Check Lambda errors
aws logs filter-log-events \
  --log-group-name /aws/lambda/my-custom-resource-function \
  --filter-pattern "ERROR"

# Test Lambda locally
sam local invoke MyFunction -e event.json
```

## Rollback Debugging

```bash
# Get stack events during rollback
aws cloudformation describe-stack-events \
  --stack-name my-stack \
  --query "StackEvents[?contains(ResourceStatus, 'ROLLBACK')]"

# Check CloudTrail for API errors
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=my-stack
```

---

# 8. Performance Optimization

## Parallel Resource Creation

```yaml
Resources:
  # These resources can be created in parallel (no dependencies)
  Bucket1:
    Type: AWS::S3::Bucket

  Bucket2:
    Type: AWS::S3::Bucket

  Bucket3:
    Type: AWS::S3::Bucket

  # This resource depends on all buckets
  Distribution:
    Type: AWS::CloudFront::Distribution
    DependsOn:
      - Bucket1
      - Bucket2
      - Bucket3
    Properties:
      # ...
```

## Use DependsOn Sparingly

```yaml
# BAD: Unnecessary DependsOn
Resources:
  Subnet:
    Type: AWS::EC2::Subnet
    DependsOn: VPC  # Unnecessary! Already implied by VpcId
    Properties:
      VpcId: !Ref VPC

# GOOD: Let CloudFormation auto-detect dependencies
Resources:
  Subnet:
    Type: AWS::EC2::Subnet
    # No DependsOn needed
    Properties:
      VpcId: !Ref VPC  # Auto-detected dependency
```

## Optimize Nested Stacks

```yaml
# Use S3 for large nested templates
Resources:
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: !Sub "https://templates-bucket.s3.${AWS::Region}.amazonaws.com/vpc.yaml"
      # More efficient than inline template
```

---

# 9. CI/CD Integration

## GitHub Actions

```yaml
# .github/workflows/deploy.yaml
name: Deploy CloudFormation

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Validate templates
        run: |
          for template in templates/*.yaml; do
            aws cloudformation validate-template --template-body file://$template
          done

      - name: Deploy stack
        run: |
          aws cloudformation deploy \
            --stack-name my-app-${{ github.ref_name }} \
            --template-file templates/main.yaml \
            --parameter-overrides Environment=${{ github.ref_name }} \
            --capabilities CAPABILITY_IAM
```

## AWS CodePipeline

```yaml
# pipeline.yaml
Resources:
  ArtifactBucket:
    Type: AWS::S3::Bucket

  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      RoleArn: !GetAtt PipelineRole.Arn
      Stages:
        - Name: Source
          Actions:
            - Name: SourceAction
              ActionTypeId:
                Category: Source
                Owner: AWS
                Provider: CodeCommit
                Version: 1
              OutputArtifacts:
                - Name: SourceArtifact
              Configuration:
                RepositoryName: my-repo
                BranchName: main

        - Name: Validate
          Actions:
            - Name: ValidateTemplates
              ActionTypeId:
                Category: Build
                Owner: AWS
                Provider: CodeBuild
                Version: 1
              InputArtifacts:
                - Name: SourceArtifact
              Configuration:
                ProjectName: !Ref ValidateProject

        - Name: Deploy
          Actions:
            - Name: DeployStack
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: CloudFormation
                Version: 1
              InputArtifacts:
                - Name: SourceArtifact
              Configuration:
                ActionMode: CHANGE_SET_REPLACE
                StackName: my-app
                TemplatePath: SourceArtifact::templates/main.yaml
                Capabilities: CAPABILITY_IAM
```

---

# Summary

## Advanced Topics Checklist

```
□ Custom Resources
  □ Use for non-native AWS resources
  □ Implement Lambda-backed custom resources
  □ Handle Create, Update, Delete events

□ Macros and Transforms
  □ Use SAM for serverless applications
  □ Create custom macros for reusable logic
  □ Use AWS::Include for shared content

□ Stack Sets
  □ Deploy across accounts/regions
  □ Manage from administrator account
  □ Monitor stack instance status

□ Drift Detection
  □ Run periodic drift detection
  □ Handle drifted resources
  □ Implement compliance checks

□ Stack Policies
  □ Protect critical resources
  □ Define update/delete restrictions
  □ Use temporary overrides

□ Change Sets
  □ Always preview changes
  □ Review replacement requirements
  □ Approve before execution

□ Troubleshooting
  □ Use stack events for debugging
  □ Check CloudTrail for API errors
  □ Review Lambda logs for custom resources
```

---

# Additional Resources

- [CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html)
- [AWS Quick Starts](https://aws.amazon.com/quickstart/)
- [CloudFormation Coverage Roadmap](https://github.com/aws-cloudformation/cloudformation-coverage-roadmap)

---

# Conclusion

You have completed the CloudFormation learning guide from beginner to advanced topics. Continue practicing with real-world scenarios and explore AWS samples and Quick Starts for more complex patterns.
