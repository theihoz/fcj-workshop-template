---
title: "Week 17 Worklog"
date: 2027-01-11
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Week 17 Objectives

Closed the Security section with application protection and encryption: filtering requests with AWS WAF and managing encryption keys with AWS KMS. The week covered the two layers left after identity work, namely what reaches the application and what protects the data at rest.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built a web ACL: <br>&emsp; + Created a web ACL and associated it with the load balancer <br>&emsp; + Added managed rule groups and read what each covers <br>&emsp; + Set rules to count mode first and read the matches <br>&emsp; + Switched to block mode after reviewing false positives | 11/01/2027 | 11/01/2027 | [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com/) |
| 2 | Wrote custom rules: <br>&emsp; + Added a rate-based rule limiting requests per address <br>&emsp; + Wrote a geographic match rule and an IP set rule <br>&emsp; + Combined conditions with a rule statement <br>&emsp; + Tested each rule and read the sampled requests | 12/01/2027 | 12/01/2027 | [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com/) |
| 3 | Observed and tuned: <br>&emsp; + Enabled WAF logging to a delivery destination <br>&emsp; + Read blocked requests and identified a legitimate one <br>&emsp; + Added a scoped-down exclusion for the false positive <br>&emsp; + Read how rule priority determines evaluation order | 13/01/2027 | 13/01/2027 | [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com/) |
| 4 | Managed keys with KMS: <br>&emsp; + Created a customer managed key and read its key policy <br>&emsp; + Encrypted an S3 bucket and an EBS volume with the key <br>&emsp; + Granted a role decrypt permission and tested access without it <br>&emsp; + Read automatic rotation and the effect of disabling a key | 14/01/2027 | 14/01/2027 | [Key Management with AWS KMS](https://000033.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Summarised which attacks WAF addresses and which it does not <br>&emsp; + Documented the key policy as a reusable pattern <br>&emsp; + Deleted the web ACL and scheduled the key for deletion <br>&emsp; + Confirmed encrypted resources were removed before the key | 15/01/2027 | 15/01/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS WAF | One regional web ACL on the load balancer; two managed rule groups; three custom rules | ap-southeast-1 | Billed per web ACL, per rule, and per million requests |
| WAF logging | Logs delivered to a destination with a field redaction configured | ap-southeast-1 | Log storage is billed |
| AWS KMS | One customer managed symmetric key with automatic rotation enabled | ap-southeast-1 | Billed monthly per key plus per request; scheduled for deletion at week end |
| Amazon S3 | Bucket default encryption using the customer managed key | ap-southeast-1 | KMS requests are billed per object operation |
| Amazon EBS | One volume encrypted with the customer managed key | ap-southeast-1 | No extra charge for encryption itself |

### Learning and Practical Outcomes

#### Web ACLs and Managed Rules

Learned that a web ACL attaches to a front door such as a load balancer, API endpoint, or distribution, and evaluates requests before they reach the application. Managed rule groups cover common categories, and reading what each group targets is necessary because enabling all of them blocks legitimate traffic for most applications.

Learned why count mode comes first: it records what a rule would do without blocking, so false positives are visible before they affect users. Can explain this as the general approach to any filtering control, since the cost of a wrong block is borne by real users.

#### Custom Rules and Priority

Added a rate-based rule and learned it counts requests per source address over a window, which addresses volumetric abuse rather than malicious content. Wrote geographic and IP set rules and combined conditions in a single statement.

Learned that rule priority determines evaluation order and that the first terminating action wins, so an allow rule placed above a block rule prevents it from ever being reached. Can explain why ordering is part of the configuration rather than a detail: the same set of rules behaves differently depending on sequence.

#### Logging and Tuning

Enabled logging and read blocked requests, identifying one legitimate request caught by a managed rule. Added a scoped-down exclusion rather than disabling the whole rule group, and can explain why the narrower change is correct: disabling a group to fix one request removes protection against everything else it covers.

Configured field redaction in the logs and learned why it matters: request logs otherwise capture headers and parameters that may contain credentials or personal data, so the log itself becomes sensitive.

#### KMS Keys and Key Policies

Learned that a KMS key never leaves the service: data keys are encrypted and decrypted by calling KMS, so access to data depends on permission to use the key rather than on possession of it. Can explain why this is the control point, since revoking key access makes the data unreadable without touching the data.

Read the key policy and learned that it is the primary authority on a key, with IAM policies able to delegate but not to override it. Tested a role without decrypt permission and confirmed the object was unreadable even with full S3 permissions, which demonstrated that the two permission sets are independent.

Read automatic rotation and understand that rotation creates new key material while retaining the old material for decrypting existing data, so rotation does not require re-encrypting anything. Learned that disabling or scheduling a key for deletion makes everything encrypted under it unreadable, which is why encrypted resources are deleted before the key.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Legitimate application requests were blocked after enabling managed rules | A managed rule matched a normal request pattern of the application | Added a scoped-down exclusion for that rule rather than disabling the group |
| A block rule never triggered despite matching traffic | An allow rule had higher priority and terminated evaluation first | Reordered the rules by priority |
| The rate-based rule did not trigger during testing | Test traffic stayed below the threshold within the evaluation window | Lowered the threshold for the test, then restored the intended value |
| A role with full S3 access could not read an encrypted object | The role had no permission to use the KMS key | Granted decrypt permission on the key to that role |
| Deleting the key was blocked by a mandatory waiting period | KMS schedules key deletion rather than deleting immediately | Scheduled deletion and confirmed the encrypted resources were removed first |

### Resource Cleanup

- [x] Disassociated and deleted the web ACL and its custom rules
- [x] Deleted the WAF log delivery configuration
- [x] Deleted the encrypted S3 objects and the encrypted EBS volume
- [x] Scheduled the customer managed key for deletion after the resources were removed
- [x] Recorded the key policy and the exclusion configuration in the repository

### Supplementary Material

* [WAF — Managed Rule Groups](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups.html): reference for what each group covers.
* [WAF — Rule Priority](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-rule-evaluation.html): reference for evaluation order and terminating actions.
* [KMS — Key Policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html): reference for the primary authority on a key.
* [KMS — Rotating Keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html): reference for automatic rotation and retained material.
