---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

Studied cost management and support on AWS: budget tracking with AWS Budgets, usage cost visualization with Cost Explorer, instance right-sizing for Amazon EC2, and the request workflow of AWS Support. The week turned the resources created in weeks 1 to 5 into an object of cost observation rather than only configuration.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Set up budget tracking: <br>&emsp; + Enabled Billing data access for IAM users <br>&emsp; + Created a cost budget with a monthly threshold <br>&emsp; + Added alert actions at 80% and 100% of the threshold <br>&emsp; + Subscribed an email address and verified the notification | 26/10/2026 | 26/10/2026 | [Manage Usage Costs with AWS Budgets](https://000007.awsfcaj.com/) |
| 2 | Read cost data: <br>&emsp; + Opened Cost Explorer and selected the time range and granularity <br>&emsp; + Grouped cost by service, Region, and usage type <br>&emsp; + Filtered to the resources created in previous weeks <br>&emsp; + Read the forecast and its confidence range | 27/10/2026 | 27/10/2026 | [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/) |
| 3 | Studied instance right-sizing: <br>&emsp; + Read the CloudWatch metrics used to judge utilization <br>&emsp; + Opened Compute Optimizer and read its recommendations <br>&emsp; + Compared instance families and sizes against the workload <br>&emsp; + Changed the instance type on a stopped test instance | 28/10/2026 | 28/10/2026 | [Right-sizing Amazon EC2 Resources](https://000032.awsfcaj.com/) |
| 4 | Worked with AWS Support: <br>&emsp; + Compared the support plans and their response targets <br>&emsp; + Read the case categories and severity levels <br>&emsp; + Created a service limit increase case <br>&emsp; + Read Trusted Advisor checks available on the current plan | 29/10/2026 | 29/10/2026 | [Request Support with AWS Support](https://000009.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Summarized the cost drivers of the first six weeks <br>&emsp; + Listed which resources are billed while idle <br>&emsp; + Kept the budget and removed test resources <br>&emsp; + Recorded a cleanup routine to reuse each week | 30/10/2026 | 30/10/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Budgets | One cost budget with a monthly threshold; alerts at 80% actual and 100% forecast | Global | The first two budgets are free of charge |
| Cost Explorer | Daily granularity; grouping by service and usage type; forecast enabled | Global | Reading in the console is free; API requests are billed per request |
| Compute Optimizer | Opt-in enabled for the account; EC2 recommendations reviewed | ap-southeast-1 | No charge for the recommendations themselves |
| Amazon EC2 | One test instance resized from t3.micro to t3.small while stopped | ap-southeast-1 | Terminated after the comparison; the EBS volume was deleted with it |
| AWS Support | One service limit increase case on the Basic plan | Global | The Basic plan includes account and billing cases at no charge |

### Learning and Practical Outcomes

#### AWS Budgets

A budget sets a threshold and evaluates spend against it, then notifies through a subscriber list. Learned the difference between an alert on actual spend, which fires after cost has already accrued, and an alert on forecast spend, which fires earlier but can move as the forecast changes.

Created a cost budget and confirmed the notification reached the subscribed address. Learned that Billing data is not visible to IAM users until the account-level access setting is enabled, which is a common reason a budget appears empty for a non-root user.

Can explain why a budget is a control on surprise rather than a limit: it reports and notifies, but it does not stop a resource from running. That distinction matters when planning how to keep a learning account inexpensive.

#### Reading Cost with Cost Explorer

Can select a time range and granularity, then group cost by service, Region, and usage type to find where spend actually sits. Learned that usage type is the level at which a single service separates into its billable components, which is what made the Route 53 Resolver endpoint charge from week 5 visible.

Read the forecast together with its confidence range and understand that a short history produces a wide range. Learned that cost data is not instantaneous: charges appear after a processing delay, so a budget and a chart can disagree for a few hours without either being wrong.

#### EC2 Right-sizing

Right-sizing compares the capacity provisioned against the capacity actually used, judged from metrics over a period rather than a single reading. Learned which signals matter: CPU utilization, network throughput, and, where the agent is installed, memory utilization, because memory is not reported by default.

Reviewed Compute Optimizer recommendations and read how a finding is classified as over-provisioned, under-provisioned, or optimized. Changed the instance type on a stopped instance and confirmed the change took effect on start, learning that the instance must be stopped for the type change and that the root volume and private address survive it.

#### AWS Support and Trusted Advisor

Compared the support plans by response target and case type, and learned that the Basic plan covers account and billing cases while technical guidance requires a paid plan. Created a service limit increase case and learned that limits are per Region, which is the reason a quota that looks sufficient in one Region blocks work in another.

Read the Trusted Advisor checks available on the current plan and can place them in the cost, security, fault tolerance, performance, and service limit categories.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The Billing pages were not visible to the IAM user | IAM access to Billing data was not enabled at the account level | Enabled the setting from the root user, then signed in again as the IAM user |
| The budget showed no spend on the day it was created | Cost data arrives after a processing delay | Waited for the next data refresh instead of recreating the budget |
| The instance type change was rejected | The instance was still running | Stopped the instance, changed the type, then started it again |
| Memory utilization was absent from the right-sizing view | The CloudWatch agent was not installed on the instance | Noted that memory requires the agent, and judged the recommendation on CPU and network only |
| The service limit increase case was slower than expected | The request was raised on the Basic plan with no technical response target | Continued the lab against the existing limit while the case remained open |

### Resource Cleanup

- [x] Terminated the resized test instance and confirmed its EBS volume was deleted
- [x] Kept the cost budget in place as an ongoing control
- [x] Reviewed Cost Explorer grouped by service for unexpected charges
- [x] Confirmed no Route 53 Resolver endpoints remained from week 5
- [x] Recorded a weekly cleanup routine: elastic IPs, snapshots, volumes, endpoints, load balancers

### Supplementary Material

* [AWS Budgets — Creating a Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html): reference for thresholds and alert types.
* [Cost Explorer — Usage Types](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html): reference for grouping and filtering cost data.
* [Compute Optimizer — EC2 Recommendations](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html): reference for how findings are classified.
* [Service Quotas — Requesting an Increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html): reference for per-Region limits.
