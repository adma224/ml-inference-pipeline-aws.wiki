# AWS CDK Cheatsheet (Python Edition)

Unfortunately, the refrence guide for AWS CDK for python is very poorly organized and loaded with difficult-to-read examples and construct parameter descriptions. Here I include a reference guide for constructs, patterns, and code used across `ml-inference-pipeline-aws`. Tailored for Serverless + ML apps using CDK in Python.

This document provides syntax examples and explanations for common AWS CDK constructs in Python, particularly focused on building serverless architectures with Lambda, Aurora Serverless, API Gateway, and SSM.

---

## Environment & App Setup
Set up the CDK app and environment variables using AWS CLI credentials.
```python
from aws_cdk import App, Environment

app = App()
env = Environment(account=os.getenv("CDK_DEFAULT_ACCOUNT"), region=os.getenv("CDK_DEFAULT_REGION", "us-east-1"))
```

---

## VPC
Creates a VPC across two Availability Zones, which is required for Aurora Serverless.
```python
from aws_cdk import aws_ec2 as ec2

vpc = ec2.Vpc(self, "MyVpc", max_azs=2)
```

---

## Aurora Serverless v2 (PostgreSQL)
Provisions a serverless Aurora PostgreSQL cluster with auto-pause and scaling settings.
```python
from aws_cdk import aws_rds as rds

cluster = rds.ServerlessCluster(self, "FeedbackDB",
    engine=rds.DatabaseClusterEngine.aurora_postgres(
        version=rds.AuroraPostgresEngineVersion.VER_13_8
    ),
    vpc=vpc,
    default_database_name="mlpipeline",
    credentials=rds.Credentials.from_generated_secret("admin"),
    scaling=rds.ServerlessScalingOptions(
        auto_pause=Duration.minutes(10),
        min_capacity=rds.AuroraCapacityUnit.ACU_2,
        max_capacity=rds.AuroraCapacityUnit.ACU_8
    ),
    enable_data_api=True
)
```

---

## Lambda Function
Creates a Python Lambda function from local code with environment variables.
```python
from aws_cdk import aws_lambda as _lambda

lambda_fn = _lambda.Function(self, "MyHandler",
    runtime=_lambda.Runtime.PYTHON_3_10,
    handler="lambda_function.handler",
    code=_lambda.Code.from_asset("../lambda/my_handler"),
    vpc=vpc,
    timeout=Duration.seconds(30),
    environment={
        "MY_VAR": "value"
    }
)
```

---

## IAM Policy Attachment
Grants the Lambda permission to perform specific actions on other AWS services.
```python
from aws_cdk import aws_iam as iam

lambda_fn.add_to_role_policy(iam.PolicyStatement(
    actions=["sagemaker:InvokeEndpoint"],
    resources=["*"]
))
```

---

## Lambda-backed Custom Resource using CfnResource
Triggers a Lambda function during stack deployment to run custom logic, such as initializing a database table.
```python
from aws_cdk import CfnResource

CfnResource(self, "DBInitTrigger",
    type="Custom::DBInit",
    properties={
        "ServiceToken": db_init_fn.function_arn,
        "Version": "v1"
    }
)
```

---

## SSM Parameter Access
Read and write values to the AWS Systems Manager Parameter Store for inter-stack communication.
```python
from aws_cdk import aws_ssm as ssm

# Reading a parameter
endpoint_param = ssm.StringParameter.from_string_parameter_name(
    self, "EndpointNameParam",
    string_parameter_name="/ml-pipeline/sagemaker/endpoint-name"
)

# Writing a parameter
ssm.StringParameter(self, "MyParam",
    parameter_name="/my/param/path",
    string_value="my-value"
)
```

---

## CloudWatch Log Group for API Gateway
Creates a log group that captures access logs from API Gateway.
```python
from aws_cdk import aws_logs as logs

log_group = logs.LogGroup(self, "ApiLogs")
```

---

## API Gateway + Lambda Integration (REST)
Creates a REST API with a POST route that invokes a Lambda function.
```python
from aws_cdk import aws_apigateway as apigateway

api = apigateway.RestApi(self, "MLFrontendApi",
    deploy_options=apigateway.StageOptions(
        stage_name="prod",
        access_log_destination=apigateway.LogGroupLogDestination(log_group),
        access_log_format=apigateway.AccessLogFormat.json_with_standard_fields(),
        logging_level=apigateway.MethodLoggingLevel.INFO,
        metrics_enabled=True
    )
)

resource = api.root.add_resource("generate")
resource.add_method("POST", apigateway.LambdaIntegration(generate_fn))
```

---

## CORS Options (Manual Setup)
Adds an OPTIONS method to enable CORS for a specific API Gateway resource.
```python
resource.add_method(
    "OPTIONS",
    apigateway.MockIntegration(
        integration_responses=[{
            "statusCode": "200",
            "responseParameters": {
                "method.response.header.Access-Control-Allow-Headers": "'Content-Type'",
                "method.response.header.Access-Control-Allow-Origin": "'*'",
                "method.response.header.Access-Control-Allow-Methods": "'OPTIONS,POST,GET'"
            }
        }],
        passthrough_behavior=apigateway.PassthroughBehavior.NEVER,
        request_templates={"application/json": '{"statusCode": 200}'}
    ),
    method_responses=[{
        "statusCode": "200",
        "responseParameters": {
            "method.response.header.Access-Control-Allow-Headers": True,
            "method.response.header.Access-Control-Allow-Origin": True,
            "method.response.header.Access-Control-Allow-Methods": True
        }
    }]
)
```

---

## Output Values to SSM
Writes values like ARNs or secrets to SSM so they can be referenced in other stacks.
```python
ssm.StringParameter(self, "ClusterArnParam",
    parameter_name="/ml-pipeline/db/cluster-arn",
    string_value=cluster.cluster_arn
)
```

---

## Notes
- Always use versioned Aurora engines (e.g., `VER_13_8`) to avoid `ParameterGroup` errors.
- Use `CfnResource` for Lambda-backed initialization logic.
- Keep Lambda folder structure consistent: `lambda/handler_name/lambda_function.py`
- Use SSM parameters for cross-stack communication.
- Use `RestApi` (not `HttpApi`) when you need full control over logging, throttling, and integrations.

Let me know when to extend this cheatsheet with new stacks, patterns, or resource types.

