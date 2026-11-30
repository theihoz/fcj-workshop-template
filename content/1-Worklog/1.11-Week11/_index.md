---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

{{% notice info %}}
Week 11 has not started yet. This page records the plan for the week: the objectives, the sessions intended, the configurations to be made, and the outcomes expected. It will be rewritten as a record of work once the week is complete.
{{% /notice %}}

### Week 11 Objectives

Open the Operations section of the Optimizing the System chapter with serverless automation: an AWS Lambda function that shuts down servers on a schedule and reports to Slack, then orchestration of several steps with AWS Step Functions. The aim of the week is to replace manual console actions with code that runs on an event.

* Write a Lambda function with an execution role scoped to the actions it actually uses.
* Trigger the function on a schedule with Amazon EventBridge and notify a Slack channel.
* Handle failure deliberately: retries, a dead-letter target, and an alarm on the error metric.
* Build a Step Functions state machine with branching, waiting, and per-step error handling.

### Learning and Practice Plan

| Session | Task | Planned Start Date | Planned Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Build the first Lambda function: <br>&emsp; + Create an execution role with the EC2 and logging permissions needed <br>&emsp; + Write a handler listing instances by tag and stopping them <br>&emsp; + Test with a console event and read the CloudWatch Logs output <br>&emsp; + Adjust the timeout and memory after reading the duration metric | 30/11/2026 | 30/11/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 2 | Add scheduling and notification: <br>&emsp; + Create an EventBridge schedule rule and set the function as target <br>&emsp; + Store the Slack webhook outside the code <br>&emsp; + Post a run summary to a Slack channel <br>&emsp; + Confirm the schedule fires and the message arrives | 01/12/2026 | 01/12/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 3 | Handle failure in the function: <br>&emsp; + Read the retry behaviour for asynchronous invocation <br>&emsp; + Configure a dead-letter target for failed events <br>&emsp; + Force an error and confirm the event is captured <br>&emsp; + Add an alarm on the function error metric | 02/12/2026 | 02/12/2026 | [Automated Server Shutdown and Slack Messaging with Lambda](https://000022.awsfcaj.com/) |
| 4 | Orchestrate with Step Functions: <br>&emsp; + Build a state machine with Task, Choice, and Wait states <br>&emsp; + Pass data between states and read the input and output paths <br>&emsp; + Add Retry and Catch to a failing task <br>&emsp; + Read the execution history to trace one run | 03/12/2026 | 03/12/2026 | [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/) |
| 5 | Review and clean up: <br>&emsp; + Compare a single function against an orchestrated workflow <br>&emsp; + Document the execution role permissions actually required <br>&emsp; + Delete schedule rules, functions, and state machines <br>&emsp; + Keep the log groups for reference and set a retention period | 04/12/2026 | 04/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Planned Configurations

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Lambda | One Python function; 128 MB memory; 30 second timeout; environment variable for the webhook | ap-southeast-1 | Expected within the free tier at this invocation volume |
| AWS IAM | Execution role with describe and stop instance permissions scoped by tag, plus log write access | Global | No charge |
| Amazon EventBridge | One schedule rule firing daily outside working hours | ap-southeast-1 | Scheduled rules are free |
| Amazon SQS | One queue as the dead-letter target for failed asynchronous invocations | ap-southeast-1 | Expected within the free tier |
| AWS Step Functions | One standard state machine with Task, Choice, Wait, Retry, and Catch | ap-southeast-1 | Billed per state transition; negligible at lab volume |
| Amazon CloudWatch | Log groups with a 7 day retention period; one alarm on the function error metric | ap-southeast-1 | Retention set to avoid indefinite log storage cost |

### Expected Knowledge and Practical Skills

#### Lambda Execution Model and Permissions

Learn that a function has two separate permission sides: the execution role, which decides what the function may do, and the resource policy, which decides who may invoke it. Be able to explain why a function that runs but fails on an API call is an execution role problem, while a function that never runs is an invocation permission or trigger problem.

Scope the execution role to the actions actually used and constrain the stop action by tag, so the function cannot stop instances outside its scope. The intention is to write the narrow policy first rather than attaching a broad managed policy and narrowing later, because the broad version hides which permissions were truly needed.

Read the duration and memory metrics and adjust the configuration. Memory and CPU scale together on Lambda, so raising memory can shorten duration enough to leave cost roughly unchanged, and the plan is to confirm that on the function's own metrics.

#### Scheduling and External Notification

Create an EventBridge schedule rule as the trigger. A schedule expression is evaluated in UTC unless a time zone is set, which is the usual reason an automation runs at an unexpected local hour, so the next run time will be checked after the rule is created.

Keep the Slack webhook out of the code in an environment variable, since the value differs per environment and must be rotatable without a code change. Note the limit of that choice: an environment variable is visible to anyone who can read the function configuration, so a secret store is the correct home for a value that must stay hidden.

#### Failure Handling for Asynchronous Invocation

Learn that asynchronous invocation retries automatically, and that without a dead-letter target an event exhausting its retries is lost silently. Configure a queue as the dead-letter target, force an error, and confirm the event arrives there.

Add an alarm on the function error metric. This matters more for scheduled automation than for a request-driven function: no user is present to notice the failure, so the only signal is the one configured in advance.

#### Orchestration with Step Functions

Identify where a state machine earns its place: when work has several steps with branching, waiting, or per-step retry, encoding that in a state machine keeps the logic visible rather than buried in one function's code. Build a workflow with Task, Choice, and Wait states and pass data between them.

Add Retry and Catch to a failing task and distinguish the two: Retry repeats the same state under a backoff policy, while Catch routes to another state after retries are exhausted. Read the execution history and trace a single run state by state, which is the capability a single large function does not provide.

### Risks Anticipated and Checks Prepared

| Risk | Why it is expected | Check planned |
| --- | --- | --- |
| The function logs AccessDenied on the stop call | The execution role is written narrowly and may allow describe but not stop | Read the CloudWatch Logs entry and add only the missing action, scoped by tag |
| The scheduled run fires at an unexpected hour | Schedule expressions are evaluated in UTC by default | Set the time zone on the rule and confirm the next run time before leaving it enabled |
| No log group appears for the function | A missing log write permission in the execution role | Check the role policy before concluding the function did not run |
| Failed invocations disappear with no trace | Asynchronous invocation discards an event after its retries | Configure the dead-letter queue first, then force a failure to confirm capture |
| A state machine ends successfully while a task failed | A Catch path routed to a success state | Route the Catch path to a failure state so the run reflects the outcome |

### Planned Cleanup

- [ ] Delete the EventBridge schedule rule
- [ ] Delete the Lambda function and its execution role
- [ ] Delete the dead-letter queue
- [ ] Delete the Step Functions state machine
- [ ] Set a 7 day retention period on the remaining log groups
- [ ] Remove the Slack webhook from the workspace configuration

### Supplementary Material

* [Lambda — Execution Role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html): reference for the permissions a function runs with.
* [Lambda — Asynchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html): reference for retries and dead-letter targets.
* [EventBridge — Schedule Expressions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html): reference for cron syntax and time zones.
* [Step Functions — Error Handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html): reference for Retry and Catch.
