---
title: "Week 16 Worklog"
date: 2027-01-04
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Week 16 Objectives

Studied security posture measurement with AWS Security Hub: enabling standards, reading control findings, aggregating across accounts, and routing findings to action. The week shifted from configuring individual controls to measuring whether the account as a whole meets a benchmark.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Enabled the service and its prerequisites: <br>&emsp; + Enabled AWS Config, which Security Hub controls depend on <br>&emsp; + Enabled Security Hub and selected the standards to apply <br>&emsp; + Waited for the first evaluation and read the initial score <br>&emsp; + Read how the score is calculated from passed and failed controls | 04/01/2027 | 04/01/2027 | [Check Security Benchmarks with AWS Security Hub](https://000018.awsfcaj.com/) |
| 2 | Worked through findings: <br>&emsp; + Sorted failed controls by severity <br>&emsp; + Read the remediation guidance on several controls <br>&emsp; + Fixed a group of findings and confirmed they moved to passed <br>&emsp; + Suppressed a finding with a recorded justification | 05/01/2027 | 05/01/2027 | [Check Security Benchmarks with AWS Security Hub](https://000018.awsfcaj.com/) |
| 3 | Aggregated across accounts and Regions: <br>&emsp; + Designated a delegated administrator for the organisation <br>&emsp; + Enabled Security Hub for member accounts <br>&emsp; + Set an aggregation Region and read the combined view <br>&emsp; + Compared findings between accounts | 06/01/2027 | 06/01/2027 | [Check Security Benchmarks with AWS Security Hub](https://000018.awsfcaj.com/) |
| 4 | Routed findings to action: <br>&emsp; + Read the finding format and how other services contribute to it <br>&emsp; + Created an EventBridge rule on imported findings <br>&emsp; + Sent high severity findings to a notification target <br>&emsp; + Read how an automation rule changes a finding at intake | 07/01/2027 | 07/01/2027 | [Check Security Benchmarks with AWS Security Hub](https://000018.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Recorded the score before and after the week's remediation <br>&emsp; + Listed the controls deliberately left failing and why <br>&emsp; + Decided what to keep enabled against its cost <br>&emsp; + Disabled standards in the member account and kept the main one | 08/01/2027 | 08/01/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Config | Recorder enabled for all supported resource types in one Region | ap-southeast-1 | Billed per configuration item recorded; the main cost of the week |
| AWS Security Hub | Foundational Security Best Practices and CIS standards enabled | ap-southeast-1 | Billed per security check and per finding ingested |
| Security Hub delegated administrator | Organisation account designated; member accounts enabled; aggregation Region set | ap-southeast-1 | Per-account billing applies to each enabled member |
| Amazon EventBridge | Rule matching imported findings filtered to high and critical severity | ap-southeast-1 | Rule evaluation is free |
| Amazon SNS | One topic with an email subscription for high severity findings | ap-southeast-1 | Within the free tier |

### Learning and Practical Outcomes

#### Security Hub and its Dependency on Config

Learned that most Security Hub controls evaluate configuration recorded by AWS Config, so Config must be enabled and recording for the controls to produce results. Can explain why findings appear empty or stale when Config is not recording the relevant resource types, which is the usual reason a freshly enabled standard shows nothing.

Read how the score aggregates passed and failed controls and understand that it is a measure of controls, not of risk: a low-severity control failing many times affects the count without being the most urgent item. Reading severity alongside the score is what makes the dashboard actionable.

#### Working Through Findings

Sorted failed controls by severity and read the remediation guidance, learning that each control states both the check it performs and the steps to satisfy it. Fixed a group of findings and confirmed they moved to passed only after the next evaluation, so the dashboard lags a fix rather than reflecting it immediately.

Suppressed one finding with a recorded justification and learned the distinction that matters: suppressing hides a finding while leaving the condition in place, so it is a decision to accept a risk and must be recorded as such rather than used to clear a dashboard.

#### Multi-account Aggregation

Designated a delegated administrator and enabled member accounts, learning that this is what makes the posture of the organisation visible in one place rather than requiring a sign-in per account. Set an aggregation Region and read the combined view.

Can explain the cost consideration this raises: Security Hub and Config are billed per account and per Region, so enabling everything everywhere is expensive, and the usual practice is to enable the Regions actually in use plus the home Region for global resources.

#### Routing Findings to Action

Read the finding format and learned that Security Hub is an aggregation point: other services contribute findings in the same format, so one rule can act on findings regardless of which service detected the condition.

Created an EventBridge rule filtered to high and critical severity and routed it to a notification topic, learning that filtering at the rule is necessary because the total finding volume is too high to notify on directly. Read how an automation rule can change a finding at intake, for example lowering severity for a known-acceptable resource, and can explain why that is preferable to suppressing each occurrence by hand.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Security Hub showed no findings after being enabled | AWS Config was not recording the relevant resource types | Enabled the Config recorder for all supported types and waited for evaluation |
| A remediated control still showed as failed | The control had not been re-evaluated since the fix | Waited for the next evaluation cycle rather than re-applying the fix |
| The member account showed no findings in the aggregated view | The account was not enabled as a member under the delegated administrator | Enabled the member account, after which its findings appeared |
| The notification target received an unmanageable volume of messages | The EventBridge rule matched all severities | Filtered the rule to high and critical severity only |
| Config charges rose faster than Security Hub charges | Config bills per configuration item recorded, and all types were enabled | Noted the driver and recorded it as a decision to review per Region |

### Resource Cleanup

- [x] Disabled Security Hub standards in the member account
- [x] Kept Security Hub and Config enabled in the main account and Region
- [x] Deleted the EventBridge rule and the SNS topic used for testing
- [x] Recorded the suppressed finding and its justification
- [x] Recorded the score before and after remediation for the report

### Supplementary Material

* [Security Hub — Prerequisites](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-prereq-config.html): reference for the dependency on AWS Config.
* [Security Hub — Security Scores](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-standards-security-score.html): reference for how the score is calculated.
* [Security Hub — Finding Format](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-findings-format.html): reference for the shared finding structure.
* [AWS Config — Pricing Drivers](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html): reference for configuration items and recording scope.
