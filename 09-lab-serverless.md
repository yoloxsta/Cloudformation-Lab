# Lab 4: Serverless Architecture
## Lambda, API Gateway, and DynamoDB

---

# Lab Overview

In this lab, you will:
1. Create a DynamoDB table with auto-scaling
2. Build Lambda functions with IAM roles
3. Configure API Gateway REST API
4. Implement a complete serverless CRUD API

**Time:** 60-90 minutes
**Level:** Intermediate
**Cost:** Low (serverless pay-per-use)

---

# Architecture

```
                    ┌─────────────────┐
                    │   API Gateway   │
                    │   REST API      │
                    │  (HTTP/HTTPS)   │
                    └─────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │   Lambda     │ │   Lambda     │ │   Lambda     │
    │   GET/POST   │ │    PUT       │ │   DELETE     │
    │  (Python)    │ │  (Python)    │ │  (Python)    │
    └──────────────┘ └──────────────┘ └──────────────┘
            │               │               │
            └───────────────┼───────────────┘
                            ▼
                  ┌─────────────────────┐
                  │     DynamoDB        │
                  │   Table (Items)     │
                  │   Auto-scaling      │
                  └─────────────────────┘
```

---

# Exercise 1: DynamoDB Table

## File: templates/serverless/dynamodb.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "DynamoDB Table with Auto-scaling"

Parameters:
  TableName:
    Type: String
    Default: "Items"
    Description: "DynamoDB table name"

  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

Resources:
  # DynamoDB Table
  ItemsTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-${TableName}"
      BillingMode: PAY_PER_REQUEST  # On-demand capacity
      AttributeDefinitions:
        - AttributeName: "pk"
          AttributeType: "S"
        - AttributeName: "sk"
          AttributeType: "S"
      KeySchema:
        - AttributeName: "pk"
          KeyType: "HASH"
        - AttributeName: "sk"
          KeyType: "RANGE"
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: !Equals [!Ref Environment, "prod"]
      SSESpecification:
        SSEEnabled: true
        SSEType: DEFAULT
      StreamSpecification:
        StreamViewType: NEW_AND_OLD_IMAGES
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation

Outputs:
  TableName:
    Description: "DynamoDB table name"
    Value: !Ref ItemsTable
    Export:
      Name: !Sub "${AWS::StackName}-TableName"

  TableArn:
    Description: "DynamoDB table ARN"
    Value: !GetAtt ItemsTable.Arn
    Export:
      Name: !Sub "${AWS::StackName}-TableArn"

  TableStreamArn:
    Description: "DynamoDB stream ARN"
    Value: !GetAtt ItemsTable.StreamArn
    Export:
      Name: !Sub "${AWS::StackName}-TableStreamArn"
```

---

# Exercise 2: Lambda Functions

## File: templates/serverless/lambda.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Lambda Functions for CRUD API"

Parameters:
  TableName:
    Type: String
    Description: "DynamoDB table name"

  Environment:
    Type: String
    Default: "dev"

Resources:
  # Lambda Execution Role
  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub "${AWS::StackName}-lambda-role"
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
        - PolicyName: DynamoDBAccess
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - dynamodb:GetItem
                  - dynamodb:PutItem
                  - dynamodb:UpdateItem
                  - dynamodb:DeleteItem
                  - dynamodb:Query
                  - dynamodb:Scan
                Resource:
                  - !Sub "arn:aws:dynamodb:${AWS::Region}:${AWS::AccountId}:table/${TableName}"
                  - !Sub "arn:aws:dynamodb:${AWS::Region}:${AWS::AccountId}:table/${TableName}/index/*"
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Get Items Function
  GetItemsFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-get-items"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref TableName
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          from datetime import datetime
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  # Query by partition key
                  query_params = event.get('queryStringParameters') or {}
                  pk = query_params.get('pk', 'ITEM#ALL')
                  
                  response = table.query(
                      KeyConditionExpression='pk = :pk',
                      ExpressionAttributeValues={':pk': pk}
                  )
                  
                  items = response['Items']
                  
                  return {
                      'statusCode': 200,
                      'headers': {
                          'Content-Type': 'application/json',
                          'Access-Control-Allow-Origin': '*'
                      },
                      'body': json.dumps({
                          'items': items,
                          'count': len(items)
                      })
                  }
              except Exception as e:
                  print(f"Error: {str(e)}")
                  return {
                      'statusCode': 500,
                      'headers': {'Content-Type': 'application/json'},
                      'body': json.dumps({'error': str(e)})
                  }
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Get Single Item Function
  GetItemFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-get-item"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref TableName
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  path_params = event.get('pathParameters') or {}
                  item_id = path_params.get('id')
                  
                  if not item_id:
                      return {
                          'statusCode': 400,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'Missing item ID'})
                      }
                  
                  response = table.get_item(
                      Key={
                          'pk': f'ITEM#{item_id}',
                          'sk': 'METADATA'
                      }
                  )
                  
                  item = response.get('Item')
                  
                  if not item:
                      return {
                          'statusCode': 404,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'Item not found'})
                      }
                  
                  return {
                      'statusCode': 200,
                      'headers': {
                          'Content-Type': 'application/json',
                          'Access-Control-Allow-Origin': '*'
                      },
                      'body': json.dumps(item)
                  }
              except Exception as e:
                  print(f"Error: {str(e)}")
                  return {
                      'statusCode': 500,
                      'headers': {'Content-Type': 'application/json'},
                      'body': json.dumps({'error': str(e)})
                  }
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Create Item Function
  CreateItemFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-create-item"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref TableName
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          import uuid
          from datetime import datetime
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  body = json.loads(event.get('body', '{}'))
                  
                  # Generate unique ID
                  item_id = str(uuid.uuid4())
                  timestamp = datetime.utcnow().isoformat()
                  
                  item = {
                      'pk': f'ITEM#{item_id}',
                      'sk': 'METADATA',
                      'id': item_id,
                      'name': body.get('name'),
                      'description': body.get('description', ''),
                      'price': body.get('price', 0),
                      'quantity': body.get('quantity', 0),
                      'category': body.get('category', 'general'),
                      'created_at': timestamp,
                      'updated_at': timestamp
                  }
                  
                  # Put item
                  table.put_item(Item=item)
                  
                  return {
                      'statusCode': 201,
                      'headers': {
                          'Content-Type': 'application/json',
                          'Access-Control-Allow-Origin': '*'
                      },
                      'body': json.dumps(item)
                  }
              except Exception as e:
                  print(f"Error: {str(e)}")
                  return {
                      'statusCode': 500,
                      'headers': {'Content-Type': 'application/json'},
                      'body': json.dumps({'error': str(e)})
                  }
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Update Item Function
  UpdateItemFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-update-item"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref TableName
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          from datetime import datetime
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  path_params = event.get('pathParameters') or {}
                  item_id = path_params.get('id')
                  
                  if not item_id:
                      return {
                          'statusCode': 400,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'Missing item ID'})
                      }
                  
                  body = json.loads(event.get('body', '{}'))
                  timestamp = datetime.utcnow().isoformat()
                  
                  # Build update expression
                  update_parts = []
                  expression_values = {}
                  
                  for field in ['name', 'description', 'price', 'quantity', 'category']:
                      if field in body:
                          update_parts.append(f"{field} = :{field}")
                          expression_values[f":{field}"] = body[field]
                  
                  update_parts.append('updated_at = :updated_at')
                  expression_values[':updated_at'] = timestamp
                  
                  if not update_parts:
                      return {
                          'statusCode': 400,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'No fields to update'})
                      }
                  
                  update_expression = "SET " + ", ".join(update_parts)
                  
                  response = table.update_item(
                      Key={
                          'pk': f'ITEM#{item_id}',
                          'sk': 'METADATA'
                      },
                      UpdateExpression=update_expression,
                      ExpressionAttributeValues=expression_values,
                      ReturnValues='ALL_NEW'
                  )
                  
                  return {
                      'statusCode': 200,
                      'headers': {
                          'Content-Type': 'application/json',
                          'Access-Control-Allow-Origin': '*'
                      },
                      'body': json.dumps(response['Attributes'])
                  }
              except Exception as e:
                  print(f"Error: {str(e)}")
                  return {
                      'statusCode': 500,
                      'headers': {'Content-Type': 'application/json'},
                      'body': json.dumps({'error': str(e)})
                  }
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # Delete Item Function
  DeleteItemFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-delete-item"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref TableName
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              try:
                  path_params = event.get('pathParameters') or {}
                  item_id = path_params.get('id')
                  
                  if not item_id:
                      return {
                          'statusCode': 400,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'Missing item ID'})
                      }
                  
                  # Delete item
                  response = table.delete_item(
                      Key={
                          'pk': f'ITEM#{item_id}',
                          'sk': 'METADATA'
                      },
                      ReturnValues='ALL_OLD'
                  )
                  
                  if not response.get('Attributes'):
                      return {
                          'statusCode': 404,
                          'headers': {'Content-Type': 'application/json'},
                          'body': json.dumps({'error': 'Item not found'})
                      }
                  
                  return {
                      'statusCode': 200,
                      'headers': {
                          'Content-Type': 'application/json',
                          'Access-Control-Allow-Origin': '*'
                      },
                      'body': json.dumps({'message': 'Item deleted', 'id': item_id})
                  }
              except Exception as e:
                  print(f"Error: {str(e)}")
                  return {
                      'statusCode': 500,
                      'headers': {'Content-Type': 'application/json'},
                      'body': json.dumps({'error': str(e)})
                  }
      Tags:
        - Key: Environment
          Value: !Ref Environment

Outputs:
  GetItemsFunctionArn:
    Value: !GetAtt GetItemsFunction.Arn
  
  GetItemFunctionArn:
    Value: !GetAtt GetItemFunction.Arn
  
  CreateItemFunctionArn:
    Value: !GetAtt CreateItemFunction.Arn
  
  UpdateItemFunctionArn:
    Value: !GetAtt UpdateItemFunction.Arn
  
  DeleteItemFunctionArn:
    Value: !GetAtt DeleteItemFunction.Arn
```

---

# Exercise 3: API Gateway

## File: templates/serverless/api-gateway.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "API Gateway REST API"

Parameters:
  Environment:
    Type: String
    Default: "dev"

  GetItemsFunctionArn:
    Type: String
    Description: "Get items Lambda ARN"

  GetItemFunctionArn:
    Type: String
    Description: "Get item Lambda ARN"

  CreateItemFunctionArn:
    Type: String
    Description: "Create item Lambda ARN"

  UpdateItemFunctionArn:
    Type: String
    Description: "Update item Lambda ARN"

  DeleteItemFunctionArn:
    Type: String
    Description: "Delete item Lambda ARN"

Resources:
  # REST API
  RestApi:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: !Sub "${AWS::StackName}-api"
      Description: "Items CRUD API"
      EndpointConfiguration:
        Types:
          - REGIONAL
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # /items Resource
  ItemsResource:
    Type: AWS::ApiGateway::Resource
    Properties:
      RestApiId: !Ref RestApi
      ParentId: !GetAtt RestApi.RootResourceId
      PathPart: "items"

  # /items/{id} Resource
  ItemResource:
    Type: AWS::ApiGateway::Resource
    Properties:
      RestApiId: !Ref RestApi
      ParentId: !Ref ItemsResource
      PathPart: "{id}"

  # GET /items
  GetItemsMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemsResource
      HttpMethod: GET
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${GetItemsFunctionArn}/invocations"

  # POST /items
  CreateItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemsResource
      HttpMethod: POST
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${CreateItemFunctionArn}/invocations"

  # GET /items/{id}
  GetItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: GET
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${GetItemFunctionArn}/invocations"

  # PUT /items/{id}
  UpdateItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: PUT
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${UpdateItemFunctionArn}/invocations"

  # DELETE /items/{id}
  DeleteItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: DELETE
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${DeleteItemFunctionArn}/invocations"

  # Lambda Permissions for API Gateway
  GetItemsPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref GetItemsFunctionArn
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  GetItemPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref GetItemFunctionArn
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  CreateItemPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref CreateItemFunctionArn
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  UpdateItemPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref UpdateItemFunctionArn
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  DeleteItemPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref DeleteItemFunctionArn
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  # API Deployment
  ApiDeployment:
    Type: AWS::ApiGateway::Deployment
    DependsOn:
      - GetItemsMethod
      - CreateItemMethod
      - GetItemMethod
      - UpdateItemMethod
      - DeleteItemMethod
    Properties:
      RestApiId: !Ref RestApi
      Description: "Production deployment"

  # API Stage
  ApiStage:
    Type: AWS::ApiGateway::Stage
    Properties:
      StageName: !Ref Environment
      RestApiId: !Ref RestApi
      DeploymentId: !Ref ApiDeployment
      MethodSettings:
        - ResourcePath: "/*"
          HttpMethod: "*"
          ThrottlingBurstLimit: 100
          ThrottlingRateLimit: 50
          LoggingLevel: INFO
          MetricsEnabled: true
      Tags:
        - Key: Environment
          Value: !Ref Environment

  # CloudWatch Log Group
  ApiLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/apigateway/${AWS::StackName}"
      RetentionInDays: 30

Outputs:
  ApiEndpoint:
    Description: "API Endpoint URL"
    Value: !Sub "https://${RestApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}"

  ApiId:
    Description: "REST API ID"
    Value: !Ref RestApi

  StageName:
    Description: "API Stage Name"
    Value: !Ref ApiStage
```

---

# Exercise 4: Complete Stack

## File: templates/serverless/complete.yaml

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Complete Serverless CRUD API"

Parameters:
  Environment:
    Type: String
    Default: "dev"
    AllowedValues: ["dev", "staging", "prod"]

Resources:
  # DynamoDB Table
  ItemsTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "${AWS::StackName}-items"
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: "pk"
          AttributeType: "S"
        - AttributeName: "sk"
          AttributeType: "S"
      KeySchema:
        - AttributeName: "pk"
          KeyType: "HASH"
        - AttributeName: "sk"
          KeyType: "RANGE"
      SSESpecification:
        SSEEnabled: true

  # Lambda Role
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
        - PolicyName: DynamoDBAccess
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - dynamodb:GetItem
                  - dynamodb:PutItem
                  - dynamodb:UpdateItem
                  - dynamodb:DeleteItem
                  - dynamodb:Query
                Resource: !GetAtt ItemsTable.Arn

  # Lambda Function (single function with routing)
  ApiFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "${AWS::StackName}-api"
      Runtime: python3.11
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Timeout: 10
      MemorySize: 256
      Environment:
        Variables:
          TABLE_NAME: !Ref ItemsTable
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          import uuid
          from datetime import datetime
          
          dynamodb = boto3.resource('dynamodb')
          table = dynamodb.Table(os.environ['TABLE_NAME'])
          
          def response(status_code, body):
              return {
                  'statusCode': status_code,
                  'headers': {
                      'Content-Type': 'application/json',
                      'Access-Control-Allow-Origin': '*'
                  },
                  'body': json.dumps(body)
              }
          
          def handler(event, context):
              print(f"Event: {json.dumps(event)}")
              
              http_method = event['httpMethod']
              path_params = event.get('pathParameters') or {}
              item_id = path_params.get('id')
              body = json.loads(event.get('body', '{}')) if event.get('body') else {}
              
              try:
                  if http_method == 'GET' and not item_id:
                      # GET /items
                      result = table.query(
                          KeyConditionExpression='pk = :pk',
                          ExpressionAttributeValues={':pk': 'ITEM#ALL'}
                      )
                      return response(200, {'items': result['Items']})
                  
                  elif http_method == 'GET' and item_id:
                      # GET /items/{id}
                      result = table.get_item(
                          Key={'pk': f'ITEM#{item_id}', 'sk': 'METADATA'}
                      )
                      item = result.get('Item')
                      if not item:
                          return response(404, {'error': 'Not found'})
                      return response(200, item)
                  
                  elif http_method == 'POST':
                      # POST /items
                      item_id = str(uuid.uuid4())
                      item = {
                          'pk': f'ITEM#{item_id}',
                          'sk': 'METADATA',
                          'id': item_id,
                          **body,
                          'created_at': datetime.utcnow().isoformat()
                      }
                      table.put_item(Item=item)
                      return response(201, item)
                  
                  elif http_method == 'PUT' and item_id:
                      # PUT /items/{id}
                      update_parts = []
                      values = {}
                      for k, v in body.items():
                          update_parts.append(f"{k} = :{k}")
                          values[f":{k}"] = v
                      values[':updated_at'] = datetime.utcnow().isoformat()
                      update_parts.append('updated_at = :updated_at')
                      
                      result = table.update_item(
                          Key={'pk': f'ITEM#{item_id}', 'sk': 'METADATA'},
                          UpdateExpression='SET ' + ', '.join(update_parts),
                          ExpressionAttributeValues=values,
                          ReturnValues='ALL_NEW'
                      )
                      return response(200, result['Attributes'])
                  
                  elif http_method == 'DELETE' and item_id:
                      # DELETE /items/{id}
                      table.delete_item(
                          Key={'pk': f'ITEM#{item_id}', 'sk': 'METADATA'}
                      )
                      return response(200, {'message': 'Deleted'})
                  
                  return response(400, {'error': 'Invalid request'})
              
              except Exception as e:
                  return response(500, {'error': str(e)})

  # REST API
  RestApi:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: !Sub "${AWS::StackName}-api"

  ItemsResource:
    Type: AWS::ApiGateway::Resource
    Properties:
      RestApiId: !Ref RestApi
      ParentId: !GetAtt RestApi.RootResourceId
      PathPart: "items"

  ItemResource:
    Type: AWS::ApiGateway::Resource
    Properties:
      RestApiId: !Ref RestApi
      ParentId: !Ref ItemsResource
      PathPart: "{id}"

  # Methods
  GetItemsMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemsResource
      HttpMethod: GET
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ApiFunction.Arn}/invocations"

  PostItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemsResource
      HttpMethod: POST
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ApiFunction.Arn}/invocations"

  GetItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: GET
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ApiFunction.Arn}/invocations"

  PutItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: PUT
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ApiFunction.Arn}/invocations"

  DeleteItemMethod:
    Type: AWS::ApiGateway::Method
    Properties:
      RestApiId: !Ref RestApi
      ResourceId: !Ref ItemResource
      HttpMethod: DELETE
      AuthorizationType: NONE
      Integration:
        Type: AWS_PROXY
        IntegrationHttpMethod: POST
        Uri: !Sub "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${ApiFunction.Arn}/invocations"

  LambdaPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref ApiFunction
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${RestApi}/*/*/*"

  ApiDeployment:
    Type: AWS::ApiGateway::Deployment
    DependsOn:
      - GetItemsMethod
      - PostItemMethod
      - GetItemMethod
      - PutItemMethod
      - DeleteItemMethod
    Properties:
      RestApiId: !Ref RestApi

  ApiStage:
    Type: AWS::ApiGateway::Stage
    Properties:
      StageName: !Ref Environment
      RestApiId: !Ref RestApi
      DeploymentId: !Ref ApiDeployment

Outputs:
  ApiEndpoint:
    Value: !Sub "https://${RestApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}"

  TableName:
    Value: !Ref ItemsTable

  LambdaFunction:
    Value: !Ref ApiFunction
```

---

# Exercise 5: Deploy and Test

## Deploy Stack

```bash
# Deploy complete stack
aws cloudformation deploy \
  --stack-name lab4-serverless \
  --template-file templates/serverless/complete.yaml \
  --parameter-overrides Environment=dev \
  --capabilities CAPABILITY_IAM

# Get API endpoint
API_URL=$(aws cloudformation describe-stacks \
  --stack-name lab4-serverless \
  --query "Stacks[0].Outputs[?OutputKey=='ApiEndpoint'].OutputValue" \
  --output text)

echo "API URL: $API_URL"
```

## Test CRUD Operations

```bash
# Create item
curl -X POST $API_URL/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget","description":"A test widget","price":19.99,"quantity":100}'

# Get all items
curl $API_URL/items

# Get single item (use ID from create response)
ITEM_ID="your-item-id"
curl $API_URL/items/$ITEM_ID

# Update item
curl -X PUT $API_URL/items/$ITEM_ID \
  -H "Content-Type: application/json" \
  -d '{"price":24.99,"quantity":75}'

# Delete item
curl -X DELETE $API_URL/items/$ITEM_ID
```

---

# Cleanup

```bash
# Delete stack
aws cloudformation delete-stack --stack-name lab4-serverless

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name lab4-serverless
```

---

# Lab Summary

## What You Learned

| Component | Purpose |
|-----------|---------|
| DynamoDB | Serverless database |
| Lambda | Serverless compute |
| API Gateway | Serverless API |
| IAM | Least privilege access |

## Key Concepts

1. **DynamoDB**
   - Single-table design
   - Composite primary keys
   - On-demand capacity

2. **Lambda**
   - Event-driven execution
   - IAM permissions
   - Environment variables

3. **API Gateway**
   - REST API resources
   - Lambda proxy integration
   - Stage configuration

---

# Next Steps

Continue to `10-advanced-topics.md` for advanced CloudFormation patterns.
