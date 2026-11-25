---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

Opened the Operations section of the Optimizing the System chapter with serverless automation: an AWS Lambda function shutting down servers on a schedule and reporting to Slack, then orchestration of multiple steps with AWS Step Functions. The week replaced manual console actions with code that runs on an event.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built the first Lambda function: <br>&emsp; + Created an execution role with the EC2 and logging permissions needed <br>&emsp; + Wrote a handler listing instances by tag and stopping them <br>&emsp; + Tested with a console event and read the CloudWatch Logs output <br>&emsp; + Adjusted the timeout and memory after reading the duration metric | 30/11/2026 | 30/11/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 2 | Added scheduling and notification: <br>&emsp; + Created an EventBridge schedule rule and set the function as target <br>&emsp; + Stored the Slack webhook outside the code <br>&emsp; + Posted a run summary to a Slack channel <br>&emsp; + Confirmed the schedule fired and the message arrived | 01/12/2026 | 01/12/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 3 | Handled failure in the function: <br>&emsp; + Read the retry behaviour for asynchronous invocation <br>&emsp; + Configured a dead-letter target for failed events <br>&emsp; + Forced an error and confirmed the event was captured <br>&emsp; + Added an alarm on the function error metric | 02/12/2026 | 02/12/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 4 | Orchestrated with Step Functions: <br>&emsp; + Built a state machine with Task, Choice, and Wait states <br>&emsp; + Passed data between states and read the input and output paths <br>&emsp; + Added Retry and Catch to a failing task <br>&emsp; + Read the execution history to trace one run | 03/12/2026 | 03/12/2026 | [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared a single function against an orchestrated workflow <br>&emsp; + Documented the execution role permissions actually required <br>&emsp; + Deleted schedule rules, functions, and state machines <br>&emsp; + Kept the log groups for reference and set a retention period | 04/12/2026 | 04/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Lambda | One Python function; 128 MB memory; 30 second timeout; environment variable for the webhook | ap-southeast-1 | Within the free tier at this invocation volume |
| AWS IAM | Execution role with describe and stop instance permissions scoped by tag, plus log write access | Global | No charge |
| Amazon EventBridge | One schedule rule firing daily outside working hours | ap-southeast-1 | Scheduled rules are free |
| Amazon SQS | One queue as the dead-letter target for failed asynchronous invocations | ap-southeast-1 | Within the free tier |
| AWS Step Functions | One standard state machine with Task, Choice, Wait, Retry, and Catch | ap-southeast-1 | Billed per state transition; negligible at lab volume |
| Amazon CloudWatch | Log groups with a 7 day retention period; one alarm on the function error metric | ap-southeast-1 | Retention set to avoid indefinite log storage cost |

### Learning and Practical Outcomes

#### Lambda Execution Model and Permissions

Learned that a function has two separate permission sides: the execution role, which decides what the function may do, and the resource policy, which decides who may invoke it. Can explain why a function that runs but fails on an API call is an execution role problem, while a function that never runs is an invocation permission or trigger problem.

Scoped the execution role to the actions actually used and constrained the stop action by tag, so the function cannot stop instances outside its scope. Learned that starting from a broad managed policy and narrowing afterwards is harder than writing the narrow policy first, because the broad version hides which permissions were truly needed.

Read the duration and memory metrics and adjusted the configuration, learning that memory and CPU scale together on Lambda, so raising memory can shorten duration enough to leave cost unchanged.

#### Scheduling and External Notification

Created an EventBridge schedule rule as the trigger and learned that the schedule expression is evaluated in UTC unless a time zone is set, which is the usual reason an automation runs at an unexpected local hour.

Kept the Slack webhook out of the code in an environment variable and learned why the separation matters: the value differs per environment and must be rotatable without a code change. Noted that an environment variable is visible to anyone who can read the function configuration, so a secret store is the correct home for a value that must stay hidden.

#### Failure Handling for Asynchronous Invocation

Learned that asynchronous invocation retries automatically, and that without a dead-letter target an event exhausting its retries is lost silently. Configured a queue as the dead-letter target, forced an error, and confirmed the event arrived there.

Added an alarm on the function error metric and can explain why this matters more for scheduled automation than for a request-driven function: no user is present to notice the failure, so the only signal is the one configured in advance.

#### Orchestration with Step Functions

Learned where a state machine earns its place: when work has several steps with branching, waiting, or per-step retry, encoding that in a state machine keeps the logic visible rather than buried in one function's code. Built a workflow with Task, Choice, and Wait states and passed data between them.

Added Retry and Catch to a failing task and learned the difference: Retry repeats the same state under a backoff policy, while Catch routes to another state after retries are exhausted. Read the execution history and can trace a single run state by state, which is the capability a single large function does not provide.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The function logged an AccessDenied error on the stop call | The execution role allowed describe but not stop | Added the stop action scoped by tag to the role policy |
| The scheduled run fired at an unexpected hour | The schedule expression was evaluated in UTC | Set the time zone on the rule, then confirmed the next run time |
| No log group appeared for the function | The execution role lacked log write permission | Added the logging permissions, after which logs appeared on the next run |
| Failed invocations disappeared with no trace | No dead-letter target was configured for asynchronous invocation | Added an SQS dead-letter target and confirmed a forced failure landed there |
| The state machine ended successfully while a task had failed | The Catch path routed to a success state | Changed the Catch path to a failure state so the run reflected the outcome |

### Resource Cleanup

- [x] Deleted the EventBridge schedule rule
- [x] Deleted the Lambda function and its execution role
- [x] Deleted the dead-letter queue
- [x] Deleted the Step Functions state machine
- [x] Set a 7 day retention period on the remaining log groups
- [x] Removed the Slack webhook from the workspace configuration

### Supplementary Material

* [Lambda — Execution Role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html): reference for the permissions a function runs with.
* [Lambda — Asynchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html): reference for retries and dead-letter targets.
* [EventBridge — Schedule Expressions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html): reference for cron syntax and time zones.
* [Step Functions — Error Handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html): reference for Retry and Catch.
