# Lab 3: EC2, Auto Scaling, and Load Balancing
## Building Scalable Compute Infrastructure

---

# Lab Overview

In this lab, you will:
1. Create an Application Load Balancer
2. Build a Launch Template for EC2 instances
3. Configure Auto Scaling Group with scaling policies
4. Implement health checks and self-healing

**Time:** 60-90 minutes
**Level:** Intermediate
**Cost:** Moderate (uses EC2, ALB, and CloudWatch)

---

# Architecture

```
                    Internet
                        │
                        ▼
            ┌───────────────────────┐
            │  Application Load     │
            │      Balancer         │
            │  (Public Subnets)     │
            └───────────────────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │  EC2 #1  │  │  EC2 #2  │  │  EC2 #N  │
    │ Private  │  │ Private  │  │ Private  │
    │ Subnet A │  │ Subnet A │  │ Subnet B │
    └──────────┘  └──────────┘  └──────────┘
          │             │             │
          └─────────────┼─────────────┘
                        ▼
              ┌─────────────────┐
              │     RDS MySQL    │
              │  (Private DB)   │
              └─────────────────┘
```

---

# Exercise 1: Create Launch Template

## File: templates/compute/launch-template.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "EC2 Launch Template with Auto Scaling"

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: "VPC ID"

  SubnetIds:
    Type: List<AWS::EC2::Subnet::Id>
    Description: "List of subnet IDs for instances"

  AlbSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "ALB security group ID"

  AppSecurityGroupId:
    Type: AWS::EC2::SecurityGroup::Id
    Description: "App security group ID"

  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

  InstanceType:
    Type: String
    Default: "t3.micro"
    AllowedValues: ["t3.micro", "t3.small", "t3.medium", "t3.large"]

  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: "SSH key pair name"

  MinSize:
    Type: Number
    Default: 2
    MinValue: 1
    MaxValue: 10
    Description: "Minimum number of instances"

  MaxSize:
    Type: Number
    Default: 6
    MinValue: 1
    MaxValue: 20
    Description: "Maximum number of instances"

  DesiredCapacity:
    Type: Number
    Default: 2
    MinValue: 1
    MaxValue: 10
    Description: "Desired number of instances"

Mappings:
  EnvironmentConfig:
    dev:
      ImageId: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"
      InstanceType: "t3.micro"
    staging:
      ImageId: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"
      InstanceType: "t3.small"
    prod:
      ImageId: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"
      InstanceType: "t3.medium"

Resources:
  # Instance IAM Role
  EC2InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub "${AWS::StackName}-ec2-role"
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
        - arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
      Policies:
        - PolicyName: S3ReadAccess
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:ListBucket
                Resource: "*"
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Instance Profile
  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      InstanceProfileName: !Sub "${AWS::StackName}-instance-profile"
      Roles:
        - !Ref EC2InstanceRole

  # Security Group for ALB
  ALBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Application Load Balancer Security Group"
      GroupName: !Sub "${AWS::StackName}-alb-sg"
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
          SourceSecurityGroupId: !Ref AppSecurityGroupId
          Description: "To app instances"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-alb-sg"
        - Key: Environment
          Value: !Ref Environment

  # Application Security Group
  AppSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !Ref VpcId
      GroupDescription: "Application Security Group"
      GroupName: !Sub "${AWS::StackName}-app-sg"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          SourceSecurityGroupId: !Ref ALBSecurityGroup
          Description: "From ALB"
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: "10.0.0.0/8"
          Description: "SSH from VPC"
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: "0.0.0.0/0"
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-app-sg"
        - Key: Environment
          Value: !Ref Environment

  # Launch Template
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateName: !Sub "${AWS::StackName}-launch-template"
      LaunchTemplateData:
        InstanceType: !Ref InstanceType
        ImageId: !Ref LatestAmiId
        KeyName: !Ref KeyName
        IamInstanceProfile:
          Arn: !GetAtt InstanceProfile.Arn
        SecurityGroupIds:
          - !Ref AppSecurityGroup
        Monitoring:
          Enabled: true
        MetadataOptions:
          HttpTokens: required
          HttpPutResponseHopLimit: 1
          InstanceMetadataTags: enabled
        UserData:
          Fn::Base64: !Sub |
            #!/bin/bash -xe
            
            # Install CloudWatch agent
            yum install -y amazon-cloudwatch-agent
            
            # Configure CloudWatch agent
            cat > /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json << 'EOF'
            {
              "agent": {
                "metrics_collection_interval": 60,
                "run_as_user": "root"
              },
              "metrics": {
                "namespace": "${AWS::StackName}",
                "metrics_collected": {
                  "mem": { "measurement": ["mem_used_percent"] },
                  "disk": { 
                    "measurement": ["disk_used_percent"],
                    "resources": ["/"]
                  }
                }
              },
              "logs": {
                "logs_collected": {
                  "files": {
                    "collect_list": [{
                      "file_path": "/var/log/messages",
                      "log_group_name": "/aws/ec2/${AWS::StackName}/system",
                      "log_stream_name": "{instance_id}"
                    }]
                  }
                }
              }
            }
            EOF
            
            # Start CloudWatch agent
            /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s
            
            # Install web server
            yum install -y httpd php
            
            # Create health check endpoint
            mkdir -p /var/www/html/health
            echo '{"status":"healthy","timestamp":"'$(date -Iseconds)'"}' > /var/www/html/health/index.php
            
            # Create application
            cat > /var/www/html/index.php << 'EOF'
            <?php
            header('Content-Type: application/json');
            echo json_encode([
              'hostname' => gethostname(),
              'ip' => $_SERVER['SERVER_ADDR'],
              'timestamp' => date('c'),
              'environment' => '${Environment}'
            ]);
            ?>
            EOF
            
            # Start web server
            systemctl start httpd
            systemctl enable httpd
        TagSpecifications:
          - ResourceType: instance
            Tags:
              - Key: Name
                Value: !Sub "${AWS::StackName}-app"
              - Key: Environment
                Value: !Ref Environment
              - Key: ManagedBy
                Value: CloudFormation
          - ResourceType: volume
            Tags:
              - Key: Name
                Value: !Sub "${AWS::StackName}-app-volume"
              - Key: Environment
                Value: !Ref Environment

  # SSM Parameter for latest AMI
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"
    Description: "Latest Amazon Linux 2 AMI"

  # Application Load Balancer
  ApplicationLoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: !Sub "${AWS::StackName}-alb"
      Type: application
      Scheme: internet-facing
      VpcId: !Ref VpcId
      Subnets: !Ref SubnetIds
      SecurityGroups:
        - !Ref ALBSecurityGroup
      LoadBalancerAttributes:
        - Key: idle_timeout.timeout_seconds
          Value: "60"
        - Key: deletion_protection.enabled
          Value: !If [IsProduction, "true", "false"]
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-alb"
        - Key: Environment
          Value: !Ref Environment

  # ALB Target Group
  ALBTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: !Sub "${AWS::StackName}-tg"
      Port: 8080
      Protocol: HTTP
      VpcId: !Ref VpcId
      TargetType: instance
      HealthCheckEnabled: true
      HealthCheckPath: /health/
      HealthCheckIntervalSeconds: 30
      HealthCheckTimeoutSeconds: 5
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 3
      Matcher:
        HttpCode: "200"
      Targets: []  # ASG will register instances
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-tg"
        - Key: Environment
          Value: !Ref Environment

  # ALB Listener (HTTP)
  ALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref ApplicationLoadBalancer
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref ALBTargetGroup

  # Auto Scaling Group
  AutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    CreationPolicy:
      ResourceSignal:
        Count: !Ref MinSize
        Timeout: PT10M
    UpdatePolicy:
      AutoScalingRollingUpdate:
        MinInstancesInService: !If [IsProduction, 1, 0]
        MaxBatchSize: 1
        WaitOnResourceSignals: true
        PauseTime: PT5M
        SuspendProcesses:
          - HealthCheck
          - ReplaceUnhealthy
          - AZRebalance
          - AlarmNotification
          - ScheduledActions
    Properties:
      VPCZoneIdentifier: !Ref SubnetIds
      LaunchTemplate:
        LaunchTemplateId: !Ref LaunchTemplate
        Version: !GetAtt LaunchTemplate.LatestVersionNumber
      MinSize: !Ref MinSize
      MaxSize: !Ref MaxSize
      DesiredCapacity: !Ref DesiredCapacity
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
      TargetGroupARNs:
        - !Ref ALBTargetGroup
      TerminationPolicies:
        - OldestInstance
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-app"
          PropagateAtLaunch: true
        - Key: Environment
          Value: !Ref Environment
          PropagateAtLaunch: true

  # Scale Up Policy
  ScaleUpPolicy:
    Type: AWS::AutoScaling::ScalingPolicy
    Properties:
      AutoScalingGroupName: !Ref AutoScalingGroup
      PolicyType: TargetTrackingScaling
      TargetTrackingConfiguration:
        PredefinedMetricSpecification:
          PredefinedMetricType: ASGAverageCPUUtilization
        TargetValue: 70.0
        ScaleOutCooldown: 60
        ScaleInCooldown: 300

  # Scale Down Policy (Optional)
  ScaleDownPolicy:
    Type: AWS::AutoScaling::ScalingPolicy
    Properties:
      AutoScalingGroupName: !Ref AutoScalingGroup
      PolicyType: SimpleScaling
      AdjustmentType: ChangeInCapacity
      ScalingAdjustment: -1
      Cooldown: 300

  # CloudWatch Alarm for High CPU
  HighCPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-high-cpu"
      AlarmDescription: "Scale up when CPU > 80%"
      Namespace: AWS/EC2
      MetricName: CPUUtilization
      Dimensions:
        - Name: AutoScalingGroupName
          Value: !Ref AutoScalingGroup
      Statistic: Average
      Period: 300
      EvaluationPeriods: 2
      Threshold: 80
      ComparisonOperator: GreaterThanThreshold
      AlarmActions:
        - !Ref ScaleUpPolicy
      TreatMissingData: breaching

  # CloudWatch Alarm for Low CPU
  LowCPUAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub "${AWS::StackName}-low-cpu"
      AlarmDescription: "Scale down when CPU < 30%"
      Namespace: AWS/EC2
      MetricName: CPUUtilization
      Dimensions:
        - Name: AutoScalingGroupName
          Value: !Ref AutoScalingGroup
      Statistic: Average
      Period: 300
      EvaluationPeriods: 2
      Threshold: 30
      ComparisonOperator: LessThanThreshold
      AlarmActions:
        - !Ref ScaleDownPolicy
      TreatMissingData: breaching

Conditions:
  IsProduction: !Equals [!Ref Environment, "prod"]

Outputs:
  LoadBalancerDNS:
    Description: "ALB DNS Name"
    Value: !GetAtt ApplicationLoadBalancer.DNSName

  LoadBalancerURL:
    Description: "Application URL"
    Value: !Sub "http://${ApplicationLoadBalancer.DNSName}"

  AutoScalingGroupName:
    Description: "Auto Scaling Group Name"
    Value: !Ref AutoScalingGroup

  LaunchTemplateId:
    Description: "Launch Template ID"
    Value: !Ref LaunchTemplate

  TargetGroupArn:
    Description: "Target Group ARN"
    Value: !Ref ALBTargetGroup
```

---

# Exercise 2: Deploy the Stack

## Step 1: Get VPC Information

```bash
# If you have an existing VPC, get the info
VPC_ID="vpc-12345678"

# Get subnet IDs
SUBNET_IDS="subnet-12345678,subnet-87654321"

# Or create from previous lab
aws cloudformation deploy \
  --stack-name lab-vpc \
  --template-file templates/networking/vpc.yaml
```

## Step 2: Create Key Pair

```bash
# Create key pair
aws ec2 create-key-pair \
  --key-name lab-key-pair \
  --query 'KeyMaterial' \
  --output text > lab-key-pair.pem

# Set permissions
chmod 400 lab-key-pair.pem
```

## Step 3: Deploy Compute Stack

```bash
# Deploy
aws cloudformation deploy \
  --stack-name lab3-ec2-asg \
  --template-file templates/compute/launch-template.yaml \
  --parameter-overrides \
    VpcId=$VPC_ID \
    SubnetIds=$SUBNET_IDS \
    Environment=dev \
    InstanceType=t3.micro \
    KeyName=lab-key-pair \
    MinSize=2 \
    MaxSize=6 \
    DesiredCapacity=2 \
  --capabilities CAPABILITY_IAM

# Wait for completion
aws cloudformation wait stack-create-complete \
  --stack-name lab3-ec2-asg

# Get outputs
aws cloudformation describe-stacks \
  --stack-name lab3-ec2-asg \
  --query "Stacks[0].Outputs"
```

## Step 4: Test the Application

```bash
# Get ALB URL
ALB_URL=$(aws cloudformation describe-stacks \
  --stack-name lab3-ec2-asg \
  --query "Stacks[0].Outputs[?OutputKey=='LoadBalancerURL'].OutputValue" \
  --output text)

# Test endpoint
curl $ALB_URL

# Test health check
curl $ALB_URL/health/
```

---

# Exercise 3: Test Auto Scaling

## Step 1: View Current State

```bash
# View ASG instances
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-name lab3-ec2-asg \
  --query "AutoScalingGroups[0].Instances[*].{InstanceId:InstanceId,HealthStatus:HealthStatus,LaunchTemplate:LaunchTemplate.LaunchTemplateId}"

# View instance details
aws ec2 describe-instances \
  --filters "Name=tag:aws:autoscaling:groupName,Values=lab3-ec2-asg" \
  --query "Reservations[*].Instances[*].{InstanceId:InstanceId,State:State.Name,PrivateIP:PrivateIpAddress}"
```

## Step 2: Stress Test for Scale Out

```bash
# SSH into one instance
INSTANCE_ID=$(aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-name lab3-ec2-asg \
  --query "AutoScalingGroups[0].Instances[0].InstanceId" \
  --output text)

# Using SSM Session Manager (if enabled)
aws ssm start-session --target $INSTANCE_ID

# Install and run stress
sudo yum install -y stress
stress --cpu 2 --timeout 300

# Or from your local machine, run multiple requests
for i in {1..100}; do
  curl -s $ALB_URL > /dev/null &
done
wait

# Watch ASG scale
watch -n 10 'aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-name lab3-ec2-asg \
  --query "AutoScalingGroups[0].{Min:MinSize,Max:MaxSize,Desired:DesiredCapacity,Capacity:Instances[*].InstanceId}"'
```

## Step 3: Monitor CloudWatch Metrics

```bash
# View CPU metric
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=lab3-ec2-asg \
  --statistics Average \
  --period 60 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ)

# View alarm state
aws cloudwatch describe-alarms \
  --alarm-names lab3-ec2-asg-high-cpu lab3-ec2-asg-low-cpu
```

---

# Exercise 4: Instance Refresh

Instance Refresh replaces instances while maintaining availability.

```bash
# Start instance refresh
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name lab3-ec2-asg \
  --strategy Rolling \
  --preferences \
    MinHealthyPercentage=90,InstanceWarmup=60

# Check status
aws autoscaling describe-instance-refreshes \
  --auto-scaling-group-name lab3-ec2-asg

# Cancel if needed
aws autoscaling cancel-instance-refresh \
  --auto-scaling-group-name lab3-ec2-asg
```

---

# Exercise 5: Scheduled Scaling

Add scheduled scaling for predictable traffic patterns:

```yaml
# Add to template

# Scale up during business hours
ScaleUpSchedule:
  Type: AWS::AutoScaling::ScheduledAction
  Properties:
    AutoScalingGroupName: !Ref AutoScalingGroup
    MinSize: !Ref MinSize
    MaxSize: !Ref MaxSize
    DesiredCapacity: !If [IsProduction, 4, 2]
    Recurrence: "0 9 * * MON-FRI"  # 9 AM weekdays
    TimeZone: "America/New_York"

# Scale down at night
ScaleDownSchedule:
  Type: AWS::AutoScaling::ScheduledAction
  Properties:
    AutoScalingGroupName: !Ref AutoScalingGroup
    MinSize: !Ref MinSize
    MaxSize: !Ref MaxSize
    DesiredCapacity: !If [IsProduction, 2, 1]
    Recurrence: "0 18 * * MON-FRI"  # 6 PM weekdays
    TimeZone: "America/New_York"
```

---

# Exercise 6: Application Deployment Strategies

## Strategy 1: Blue/Green Deployment

```yaml
Resources:
  # Blue ASG
  BlueASG:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      LaunchTemplate:
        LaunchTemplateId: !Ref BlueLaunchTemplate
        Version: !GetAtt BlueLaunchTemplate.LatestVersionNumber
      # ...

  # Green ASG
  GreenASG:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      LaunchTemplate:
        LaunchTemplateId: !Ref GreenLaunchTemplate
        Version: !GetAtt GreenLaunchTemplate.LatestVersionNumber
      # ...

  # Blue Target Group
  BlueTG:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      # ...

  # Green Target Group
  GreenTG:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      # ...

  # ALB Listener with weighted routing
  ALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      DefaultActions:
        - Type: forward
          ForwardConfig:
            TargetGroups:
              - TargetGroupArn: !Ref BlueTG
                Weight: 90
              - TargetGroupArn: !Ref GreenTG
                Weight: 10
```

## Strategy 2: Immutable Deployment

```yaml
Resources:
  # New Launch Template Version
  NewLaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateName: !Sub "${AWS::StackName}-launch-template-v2"
      LaunchTemplateData:
        # Updated configuration
        ImageId: !Ref NewAmiId
        # ...

  # Instance Refresh triggers replacement
  # Run: aws autoscaling start-instance-refresh
```

---

# Exercise 7: Health Checks and Self-Healing

## EC2 Status Checks

```bash
# View instance status
aws ec2 describe-instance-status \
  --instance-ids $INSTANCE_ID

# Status includes:
# - System Status (AWS infrastructure)
# - Instance Status (EC2 checks)
# - Attached EBS Status
```

## ELB Health Checks

Instances marked unhealthy are replaced:

```yaml
# Already configured in template
HealthCheckType: ELB
HealthCheckGracePeriod: 300
```

## Custom Health Checks

```bash
# Set instance to unhealthy
aws autoscaling set-instance-health \
  --instance-id $INSTANCE_ID \
  --health-status Unhealthy

# ASG will terminate and replace
```

## CloudWatch Agent Metrics

CloudWatch agent sends custom metrics:

```yaml
# In UserData
cat > /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json << 'EOF'
{
  "metrics": {
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"]
      },
      "disk": {
        "measurement": ["disk_used_percent"],
        "resources": ["/"]
      }
    }
  }
}
EOF
```

---

# Troubleshooting Guide

## Instance Not Launching

```bash
# Check launch template
aws ec2 describe-launch-template-versions \
  --launch-template-id lt-12345678

# Check ASG activities
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name lab3-ec2-asg
```

## Instances Unhealthy

```bash
# Check ELB target health
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:...

# Check instance status
aws ec2 describe-instance-status \
  --instance-ids i-12345678

# Check CloudWatch logs
aws logs tail /aws/ec2/lab3-ec2-asg/system --follow
```

## ASG Not Scaling

```bash
# Check scaling policies
aws autoscaling describe-policies \
  --auto-scaling-group-name lab3-ec2-asg

# Check alarms
aws cloudwatch describe-alarms \
  --alarm-names lab3-ec2-asg-high-cpu

# Check CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=lab3-ec2-asg \
  --statistics Average \
  --period 60 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ)
```

---

# Cleanup

```bash
# Delete ASG stack
aws cloudformation delete-stack --stack-name lab3-ec2-asg

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name lab3-ec2-asg

# Delete key pair
aws ec2 delete-key-pair --key-name lab-key-pair
rm lab-key-pair.pem

# Delete VPC (if created for this lab)
aws cloudformation delete-stack --stack-name lab-vpc
```

---

# Lab Summary

## What You Learned

| Component | Purpose |
|-----------|---------|
| Launch Template | Define instance configuration |
| Auto Scaling Group | Manage instance pool |
| Application Load Balancer | Distribute traffic |
| Target Group | Route to healthy instances |
| Scaling Policies | Adjust capacity automatically |
| CloudWatch Alarms | Monitor and alert |

## Key Concepts

1. **Launch Templates**
   - Define instance configuration
   - Version control changes
   - Include UserData for bootstrap

2. **Auto Scaling Groups**
   - Maintain desired capacity
   - Health checks and replacement
   - Scaling policies for elasticity

3. **Load Balancing**
   - Distribute traffic across instances
   - Health checks for routing
   - Support multiple listeners

4. **Monitoring**
   - CloudWatch metrics and alarms
   - Custom metrics via agent
   - Automatic scaling response

---

# Next Steps

Continue to `09-lab-serverless.md` to learn about Lambda, API Gateway, and DynamoDB.
