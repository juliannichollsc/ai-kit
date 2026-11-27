# Template Anatomy

A compact template with one HTTP function, one queue consumer in the VPC and one
scheduled job. Sections appear in the order reviewers expect.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: orders backend

Globals:
  Function:
    Runtime: python3.12
    Architectures: [arm64]
    Timeout: 30
    MemorySize: 512
    Tracing: Active
    LoggingConfig: { LogFormat: JSON, ApplicationLogLevel: INFO }
    Environment:
      Variables:
        APP_ENV: !Ref Environment
    Tags: { Project: orders, Environment: !Ref Environment, ManagedBy: sam }

Parameters:
  Environment:
    Type: String
    AllowedValues: [development, staging, production]
  AllowedOrigin:
    Type: String
    Description: Frontend origin allowed by CORS, e.g. https://app.example.com
  DbSecretName:
    Type: String
    Default: orders/app                         # Secrets Manager name, resolved at runtime
  PrivateSubnetIds:
    Type: AWS::SSM::Parameter::Value<List<AWS::EC2::Subnet::Id>>
    Default: /platform/network/private-subnet-ids
  LambdaSecurityGroupIds:
    Type: AWS::SSM::Parameter::Value<List<AWS::EC2::SecurityGroup::Id>>
    Default: /platform/network/lambda-sg-ids

Conditions:
  IsProduction: !Equals [!Ref Environment, production]

Resources:
  # ---------- API ----------
  OrdersApi:
    Type: AWS::Serverless::Api
    Properties:
      StageName: !Ref Environment
      Cors:
        AllowOrigin: !Sub "'${AllowedOrigin}'"
        AllowHeaders: "'Content-Type,Authorization'"
        AllowMethods: "'GET,POST,OPTIONS'"

  # ---------- Messaging ----------
  OrdersQueue:
    Type: AWS::SQS::Queue
    Properties:
      VisibilityTimeout: 360                    # >= 6x consumer timeout (60s)
      RedrivePolicy:
        deadLetterTargetArn: !GetAtt OrdersDlq.Arn
        maxReceiveCount: 5
  OrdersDlq:
    Type: AWS::SQS::Queue
    Properties:
      MessageRetentionPeriod: 1209600

  # ---------- Roles ----------
  ConsumerRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - { Effect: Allow, Principal: { Service: lambda.amazonaws.com }, Action: sts:AssumeRole }
      ManagedPolicyArns:
        - !Sub arn:${AWS::Partition}:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
        - !Sub arn:${AWS::Partition}:iam::aws:policy/AWSXRayDaemonWriteAccess
      Policies:
        - PolicyName: runtime
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource: !Sub arn:${AWS::Partition}:secretsmanager:${AWS::Region}:${AWS::AccountId}:secret:${DbSecretName}-*
              - Effect: Allow
                Action: [sqs:ReceiveMessage, sqs:DeleteMessage, sqs:GetQueueAttributes]
                Resource: !GetAtt OrdersQueue.Arn

  # ---------- Functions ----------
  OrdersApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub orders-api-${Environment}
      CodeUri: src/orders-api/
      Handler: index.handler
      Runtime: nodejs22.x                       # overrides Globals
      Policies:                                 # small function: SAM policy template is fine
        - SQSSendMessagePolicy: { QueueName: !GetAtt OrdersQueue.QueueName }
      Environment:
        Variables:
          QUEUE_URL: !Ref OrdersQueue
      Events:
        CreateOrder:
          Type: Api
          Properties: { RestApiId: !Ref OrdersApi, Path: /orders, Method: post }

  OrdersConsumerFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub orders-consumer-${Environment}
      CodeUri: src/orders-consumer/
      Handler: lambda_function.lambda_handler
      Role: !GetAtt ConsumerRole.Arn            # explicit role: no Policies on the function
      Timeout: 60
      ReservedConcurrentExecutions: !If [IsProduction, 10, !Ref AWS::NoValue]
      Environment:
        Variables:
          DB_SECRET_NAME: !Ref DbSecretName
      VpcConfig:
        SubnetIds: !Ref PrivateSubnetIds
        SecurityGroupIds: !Ref LambdaSecurityGroupIds
      Events:
        Queue:
          Type: SQS
          Properties:
            Queue: !GetAtt OrdersQueue.Arn
            BatchSize: 10
            FunctionResponseTypes: [ReportBatchItemFailures]

  NightlyReconcileFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub orders-reconcile-${Environment}
      CodeUri: src/orders-reconcile/
      Handler: lambda_function.lambda_handler
      Timeout: 600
      Events:
        Nightly:
          Type: ScheduleV2
          Properties:
            ScheduleExpression: cron(0 2 * * ? *)
            ScheduleExpressionTimezone: America/New_York
            Input: '{"job": "reconcile"}'

  # ---------- Log groups (explicit retention) ----------
  OrdersApiLogs:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub /aws/lambda/orders-api-${Environment}
      RetentionInDays: !If [IsProduction, 90, 14]
  OrdersConsumerLogs:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub /aws/lambda/orders-consumer-${Environment}
      RetentionInDays: !If [IsProduction, 90, 14]
  NightlyReconcileLogs:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub /aws/lambda/orders-reconcile-${Environment}
      RetentionInDays: !If [IsProduction, 90, 14]

Outputs:
  ApiUrl:
    Description: Base URL of the orders API
    Value: !Sub https://${OrdersApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}
  QueueUrl:
    Description: Orders queue URL
    Value: !Ref OrdersQueue
```

## Notes

- **Log groups must exist before the function first logs.** If a function already
  ran, Lambda created the group implicitly and the explicit resource fails with
  "already exists" — import it or delete the empty group first.
- **Function names with `${Environment}`** make console and log searches obvious, but
  a named function cannot be replaced in place; changing a property that forces
  replacement needs a rename. Leave names off if you never search by them.
- **Section order** (Globals → Parameters → Conditions → Resources grouped by
  API / messaging / roles / functions / logs → Outputs) keeps a 1,000-line template
  navigable. Use comment banners per group.
- **Handler routing by `Input`**: validate the routing field strictly.

```python
ROUTES = {"reconcile": run_reconcile}

def lambda_handler(event, context):
    job = event.get("job")
    if job not in ROUTES:
        raise ValueError(f"unknown job: {job!r}")
    return ROUTES[job](event, context)
```
