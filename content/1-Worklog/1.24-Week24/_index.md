---
title: "Week 24 Worklog"
date: 2027-03-01
weight: 24
chapter: false
pre: " <b> 1.24. </b> "
---

### Week 24 Objectives

Worked through the Serverless series of the Modernize the Application chapter: a Lambda backend over S3 and DynamoDB, a frontend calling it through API Gateway, deployment with AWS SAM, authentication with Amazon Cognito, and asynchronous order processing with SQS and SNS. The week rebuilt the application without a server to manage.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built the data and function layer: <br>&emsp; + Created a DynamoDB table and chose the partition and sort keys <br>&emsp; + Wrote Lambda functions reading and writing the table <br>&emsp; + Triggered a function from an S3 upload event <br>&emsp; + Read the table's capacity mode and its cost implication | 01/03/2027 | 01/03/2027 | [Serverless: Lambda with S3 and DynamoDB](https://000078.awsfcaj.com/) |
| 2 | Exposed an API and a frontend: <br>&emsp; + Created API Gateway routes mapped to the functions <br>&emsp; + Enabled CORS and tested from a browser page <br>&emsp; + Hosted the frontend on S3 as in week 5 <br>&emsp; + Read request and response transformation and stages | 02/03/2027 | 02/03/2027 | [Serverless: Frontend calling API Gateway](https://000079.awsfcaj.com/) |
| 3 | Deployed with SAM: <br>&emsp; + Wrote a SAM template declaring the functions, table, and API <br>&emsp; + Built and deployed with the SAM CLI and read the generated change set <br>&emsp; + Tested a function locally before deploying <br>&emsp; + Compared the template against the CloudFormation template from week 13 | 03/03/2027 | 03/03/2027 | [Serverless: Deploying with SAM](https://000080.awsfcaj.com/) |
| 4 | Added authentication and messaging: <br>&emsp; + Created a Cognito user pool and an app client <br>&emsp; + Protected the API with a Cognito authorizer and tested with a token <br>&emsp; + Published order events to SNS and consumed them from an SQS queue <br>&emsp; + Added a dead-letter queue and tested a failing consumer | 04/03/2027 | 04/03/2027 | [Serverless: Processing orders with SQS and SNS](https://000083.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared the serverless design against the week 8 and week 20 versions <br>&emsp; + Recorded where serverless fits and where it does not <br>&emsp; + Deleted the SAM stack and confirmed all resources were removed <br>&emsp; + Checked for remaining tables, queues, and user pools | 05/03/2027 | 05/03/2027 | [Modernize the Application](https://cloudjourney.awsfcaj.com/4-modernize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon DynamoDB | One table with a composite key, on-demand capacity mode | ap-southeast-1 | Billed per request; no idle cost |
| AWS Lambda | Five functions declared in the SAM template, each with a scoped role | ap-southeast-1 | Within the free tier at lab volume |
| Amazon API Gateway | HTTP API with routes per function, CORS enabled, Cognito authorizer | ap-southeast-1 | Billed per million requests |
| Amazon Cognito | One user pool with an app client and a hosted sign-in page | ap-southeast-1 | Free below the monthly active user threshold |
| Amazon SNS and SQS | One topic with a queue subscription and a dead-letter queue | ap-southeast-1 | Within the free tier |
| AWS SAM | One template deployed as a CloudFormation stack | ap-southeast-1 | No charge for the tooling |

### Learning and Practical Outcomes

#### DynamoDB Key Design

Learned that the partition key determines how data is distributed and the sort key determines ordering within a partition, so the key design decides which queries are efficient and which are not possible without a secondary index. Can explain why this is a design decision taken before writing data rather than after, unlike the relational work in week 4 where indexes can be added later.

Chose on-demand capacity and learned the comparison with provisioned mode: on-demand costs more per request but nothing when idle, which suits an unpredictable or intermittent workload such as this one.

#### Event-driven Functions

Triggered a function from an S3 upload and learned that the event carries a reference to the object rather than its content, so the function reads the object itself. Can explain why this matters for sizing: the event is small regardless of file size, and the function's memory and timeout must suit the object it will read.

Scoped each function's role to the single table or bucket it uses rather than sharing one role, applying the lesson from week 11. Can state why this is easier in a serverless design: functions are small enough that the permissions each one needs are obvious.

#### API Gateway and the Frontend

Created routes mapped to functions and learned that the API is the integration boundary, so changing a function's internals does not change the contract while changing the route or payload does.

Enabled CORS and learned the browser behaviour behind it: the preflight request must be answered before the real request is sent, so a missing CORS configuration presents as a failure with no request reaching the function. Read stages and understand them as deployed versions of the API, which is what allows a test stage to exist alongside a production one.

#### SAM Compared with CloudFormation

Wrote a SAM template and learned it is a transform over CloudFormation: the shorter resource types expand into full CloudFormation resources, so the deployment mechanism, change sets, and rollback behaviour are the same as week 13. Can explain the benefit precisely, being less boilerplate for serverless resources rather than a different deployment model.

Tested a function locally before deploying and learned the limit of that test: local invocation exercises the code but not the permissions, API integration, or event shape, so it shortens the loop without replacing a deployed test.

#### Authentication and Asynchronous Processing

Protected the API with a Cognito authorizer and learned the division: Cognito authenticates the user and issues a token, API Gateway validates the token, and the function receives the verified claims without implementing any of it.

Published order events to SNS and consumed them from a queue, learning the difference the two provide: the topic fans a message out to every subscriber, while the queue holds messages until a consumer processes them, which is what decouples a slow consumer from the request path. Added a dead-letter queue and confirmed failed messages were retained rather than lost, applying the pattern from week 11.

#### Where Serverless Fits

Recorded the comparison across the three builds of the same application: the week 8 version managed servers and paid for idle capacity, the week 20 version managed containers with faster deployment and still paid while running, and this version has no idle cost but constrains the runtime, the request duration, and the data access patterns. Can state the conclusion as a trade of operational control for operational absence.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The browser request failed with no entry in the function log | CORS was not configured, so the preflight request was rejected | Enabled CORS on the API and the route |
| A query required scanning the whole table | The access pattern did not match the key design | Added a global secondary index for that pattern |
| The S3-triggered function timed out on larger files | The timeout suited small objects only | Raised the timeout and memory for that function |
| API requests returned unauthorized with a valid-looking token | The token was an access token where the authorizer expected an identity token | Used the correct token type from the Cognito response |
| Failed messages disappeared from the queue | No dead-letter queue was configured on the subscription | Added a dead-letter queue and set the maximum receive count |

### Resource Cleanup

- [x] Deleted the SAM stack, which removed the functions, API, and table
- [x] Deleted the Cognito user pool and its app client
- [x] Deleted the SNS topic, the queue, and the dead-letter queue
- [x] Emptied and deleted the frontend and upload buckets
- [x] Set retention on the function log groups
- [x] Confirmed no DynamoDB tables or queues remained

### Supplementary Material

* [DynamoDB — Key Design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices-partition-keys.html): reference for partition and sort key choice.
* [API Gateway — Enabling CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html): reference for preflight handling.
* [AWS SAM — Template Anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html): reference for the transform over CloudFormation.
* [API Gateway — Cognito Authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html): reference for token validation and claims.
