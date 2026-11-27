# SAM WebSocket Template

Complete wiring for a WebSocket API with an authorizer on `$connect`, a route
handler, a connections table and a worker that pushes progress. `Environment` is a
stack parameter (`development | staging | production`).

```yaml
Resources:
  ConnectionsTable:
    Type: AWS::DynamoDB::Table
    DeletionPolicy: Delete                      # ephemeral data; safe to drop
    Properties:
      TableName: !Sub ws-connections-${Environment}
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - { AttributeName: connectionId, AttributeType: S }
        - { AttributeName: jobId, AttributeType: S }
      KeySchema:
        - { AttributeName: connectionId, KeyType: HASH }
      GlobalSecondaryIndexes:
        - IndexName: byJob
          KeySchema: [{ AttributeName: jobId, KeyType: HASH }]
          Projection: { ProjectionType: KEYS_ONLY }
      TimeToLiveSpecification: { AttributeName: ttl, Enabled: true }
      SSESpecification: { SSEEnabled: true }

  WebSocketApi:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: !Sub jobs-ws-${Environment}
      ProtocolType: WEBSOCKET
      RouteSelectionExpression: $request.body.action

  # ---------- Authorizer ($connect only) ----------
  ConnectAuthorizer:
    Type: AWS::ApiGatewayV2::Authorizer
    Properties:
      ApiId: !Ref WebSocketApi
      Name: connect-authorizer
      AuthorizerType: REQUEST
      IdentitySource: [route.request.querystring.token]
      AuthorizerUri: !Sub arn:${AWS::Partition}:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${AuthorizerFunction.Arn}/invocations

  # ---------- Integration shared by all routes ----------
  RoutesIntegration:
    Type: AWS::ApiGatewayV2::Integration
    Properties:
      ApiId: !Ref WebSocketApi
      IntegrationType: AWS_PROXY
      IntegrationUri: !Sub arn:${AWS::Partition}:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${RoutesFunction.Arn}/invocations

  ConnectRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: $connect
      AuthorizationType: CUSTOM
      AuthorizerId: !Ref ConnectAuthorizer
      Target: !Sub integrations/${RoutesIntegration}
  DisconnectRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: $disconnect
      Target: !Sub integrations/${RoutesIntegration}
  SubscribeRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: subscribe
      Target: !Sub integrations/${RoutesIntegration}
  DefaultRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref WebSocketApi
      RouteKey: $default
      Target: !Sub integrations/${RoutesIntegration}

  Deployment:
    Type: AWS::ApiGatewayV2::Deployment
    DependsOn: [ConnectRoute, DisconnectRoute, SubscribeRoute, DefaultRoute]
    Properties:
      ApiId: !Ref WebSocketApi
  Stage:
    Type: AWS::ApiGatewayV2::Stage
    Properties:
      ApiId: !Ref WebSocketApi
      StageName: !Ref Environment
      DeploymentId: !Ref Deployment
      DefaultRouteSettings:
        ThrottlingBurstLimit: 100
        ThrottlingRateLimit: 50

  # ---------- Functions ----------
  AuthorizerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/ws-authorizer/
      Handler: lambda_function.lambda_handler
      Runtime: python3.12
  RoutesFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/ws-routes/
      Handler: lambda_function.lambda_handler
      Runtime: python3.12
      Timeout: 10
      Environment:
        Variables:
          CONNECTIONS_TABLE: !Ref ConnectionsTable
          JOBS_TABLE: !Ref JobsTable            # job ownership check on subscribe
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref ConnectionsTable }
        - DynamoDBReadPolicy: { TableName: !Ref JobsTable }
  JobWorkerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/job-worker/
      Handler: lambda_function.lambda_handler
      Runtime: python3.12
      Timeout: 300
      Environment:
        Variables:
          CONNECTIONS_TABLE: !Ref ConnectionsTable
          WS_CALLBACK_URL: !Sub https://${WebSocketApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}
      Policies:
        - DynamoDBCrudPolicy: { TableName: !Ref ConnectionsTable }
        - Statement:
            - Effect: Allow
              Action: execute-api:ManageConnections
              Resource: !Sub arn:${AWS::Partition}:execute-api:${AWS::Region}:${AWS::AccountId}:${WebSocketApi}/${Environment}/POST/@connections/*
      Events:
        Jobs:
          Type: SQS
          Properties:
            Queue: !GetAtt JobsQueue.Arn
            FunctionResponseTypes: [ReportBatchItemFailures]

  # ---------- Invoke permissions for API Gateway ----------
  RoutesInvokePermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !Ref RoutesFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub arn:${AWS::Partition}:execute-api:${AWS::Region}:${AWS::AccountId}:${WebSocketApi}/*
  AuthorizerInvokePermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !Ref AuthorizerFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub arn:${AWS::Partition}:execute-api:${AWS::Region}:${AWS::AccountId}:${WebSocketApi}/authorizers/${ConnectAuthorizer}

Outputs:
  WebSocketUrl:
    Value: !Sub wss://${WebSocketApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}
```

`JobsTable` and `JobsQueue` belong to the job domain and are omitted here.

## Route handler (Python)

```python
import json, os, time
import boto3

ddb = boto3.resource("dynamodb")
connections = ddb.Table(os.environ["CONNECTIONS_TABLE"])
jobs = ddb.Table(os.environ["JOBS_TABLE"])
TWO_HOURS = 7200

def lambda_handler(event, context):
    ctx = event["requestContext"]
    route, conn_id = ctx["routeKey"], ctx["connectionId"]
    user_id = (ctx.get("authorizer") or {}).get("userId")

    if route == "$connect":
        connections.put_item(Item={"connectionId": conn_id, "userId": user_id,
                                   "ttl": int(time.time()) + TWO_HOURS})
        return {"statusCode": 200}
    if route == "$disconnect":
        connections.delete_item(Key={"connectionId": conn_id})
        return {"statusCode": 200}
    if route == "subscribe":
        job_id = json.loads(event.get("body") or "{}").get("jobId")
        job = jobs.get_item(Key={"jobId": job_id}).get("Item") if job_id else None
        if not job or job.get("ownerId") != user_id:
            return {"statusCode": 403, "body": json.dumps({"error": "forbidden"})}
        connections.update_item(Key={"connectionId": conn_id},
                                UpdateExpression="SET jobId = :j",
                                ExpressionAttributeValues={":j": job_id})
        return {"statusCode": 200, "body": json.dumps({"subscribed": job_id, "status": job.get("status")})}
    return {"statusCode": 400, "body": json.dumps({"error": "unknown action"})}
```
