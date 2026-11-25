---
title: "Week 12 Worklog"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

Studied fleet operation with AWS Systems Manager: inventory and patching across instances, running commands without SSH, and shell access through Session Manager. The week replaced per-instance key-based access with a managed, logged, and permission-controlled path.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Brought instances under management: <br>&emsp; + Read what the SSM Agent requires to register <br>&emsp; + Attached the managed instance role to the instances <br>&emsp; + Confirmed the instances appeared as managed nodes <br>&emsp; + Diagnosed one instance that failed to register | 07/12/2026 | 07/12/2026 | [Service Management and Task Automation with Systems Manager](https://000031.awsfcaj.com/) |
| 2 | Ran commands and collected inventory: <br>&emsp; + Ran a shell command across a tag-selected target group with Run Command <br>&emsp; + Read per-instance output and the command history <br>&emsp; + Enabled Inventory and read installed applications and configuration <br>&emsp; + Stored command output to S3 and to CloudWatch Logs | 08/12/2026 | 08/12/2026 | [Service Management and Task Automation with Systems Manager](https://000031.awsfcaj.com/) |
| 3 | Patched and stored configuration: <br>&emsp; + Read patch baselines and the approval rules in them <br>&emsp; + Ran Patch Manager in scan mode, then in install mode <br>&emsp; + Read the compliance report after patching <br>&emsp; + Stored configuration values in Parameter Store, including a SecureString | 09/12/2026 | 09/12/2026 | [Service Management and Task Automation with Systems Manager](https://000031.awsfcaj.com/) |
| 4 | Used Session Manager: <br>&emsp; + Opened a shell session with no inbound port and no key pair <br>&emsp; + Removed SSH from the security group and confirmed access still worked <br>&emsp; + Enabled session logging to CloudWatch Logs <br>&emsp; + Wrote an IAM policy restricting sessions by instance tag | 10/12/2026 | 10/12/2026 | [Working with Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared Session Manager against key-based SSH on access, audit, and cost <br>&emsp; + Documented the managed instance role as a reusable baseline <br>&emsp; + Deleted test instances, parameters, and associations <br>&emsp; + Set retention on the session and command log groups | 11/12/2026 | 11/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon EC2 | Three t3.micro instances, one in a private subnet with no inbound rules | ap-southeast-1 | Instance hours; terminated at week end |
| AWS IAM | Managed instance role based on the SSM managed policy; a session policy conditioned on instance tag | Global | No charge |
| Systems Manager | Managed nodes registered; Run Command, Inventory, Patch Manager scan and install | ap-southeast-1 | These capabilities are free at standard tier |
| Parameter Store | Plain string and SecureString parameters under a path prefix | ap-southeast-1 | Standard parameters are free; SecureString uses a KMS key |
| Session Manager | Session logging to CloudWatch Logs; SSH removed from the security group | ap-southeast-1 | No charge for sessions; log storage is billed |

### Learning and Practical Outcomes

#### Bringing an Instance Under Management

Learned the three conditions for an instance to become a managed node: the SSM Agent running, an instance role granting the Systems Manager permissions, and a network path to the Systems Manager endpoints, whether through an internet route or through VPC endpoints. Can explain why an instance in a private subnet with no NAT and no VPC endpoints never registers even with the role attached.

Diagnosed a non-registering instance by checking those three conditions in order, which proved faster than inspecting the agent logs first.

#### Run Command and Inventory

Ran a command across a target group selected by tag rather than by instance identifier, and can explain why tag-based targeting is the point: the command applies to whatever currently carries the tag, so a replaced instance is covered without editing the command.

Read per-instance output and learned that output is truncated in the console, which is why sending it to S3 or CloudWatch Logs is required for anything longer than a short result. Enabled Inventory and read the collected applications and configuration, understanding it as a periodic snapshot rather than a live query.

#### Patch Manager and Parameter Store

Learned that a patch baseline defines which patches are approved, by classification and severity, and with an optional delay after release. Ran a scan to see compliance without changing anything, then an install, and can explain why scanning first is the safer order.

Stored configuration in Parameter Store under a path prefix and learned the difference between a plain string and a SecureString, which is encrypted with a KMS key and decrypted only for callers permitted to use that key. Can explain why this is the correct home for the Slack webhook left in a Lambda environment variable in week 11.

#### Session Manager Compared with SSH

Opened a shell session with no inbound port open and no key pair present, then removed the SSH rule from the security group and confirmed access still worked. Can explain the security change this makes: there is no listening port to attack and no private key to distribute or lose, and access is granted through IAM rather than through possession of a key.

Enabled session logging and wrote a policy restricting sessions by instance tag, learning that this combination gives what SSH does not by default: every session attributable to an IAM identity and recorded. Noted the trade-off that access now depends on the agent and the Systems Manager endpoint being reachable, so a broken agent removes the access path.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| An instance never appeared as a managed node | The private subnet had no route to the Systems Manager endpoints | Added VPC endpoints for the Systems Manager services, after which it registered |
| Run Command reported success but output was cut off | Console output is truncated beyond a size limit | Configured the command to write output to S3 and read it there |
| A Session Manager session failed to start | The instance role lacked the Systems Manager managed policy | Attached the policy, then started a new session |
| Patch Manager reported non-compliant after a successful install | The baseline required a reboot that had not happened | Rebooted the instance, after which compliance was reported correctly |
| Reading a SecureString returned an encrypted value | The caller requested the parameter without decryption | Added the decryption option and granted use of the KMS key |

### Resource Cleanup

- [x] Terminated the three managed test instances
- [x] Deleted the VPC endpoints created for the private subnet
- [x] Deleted the parameters created under the test path prefix
- [x] Deleted the Inventory association and the patch association
- [x] Set retention on the session and command output log groups
- [x] Kept the managed instance role documented as a baseline for later weeks

### Supplementary Material

* [Systems Manager — Managed Node Requirements](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-prereqs.html): reference for agent, role, and connectivity.
* [Run Command — Targeting by Tag](https://docs.aws.amazon.com/systems-manager/latest/userguide/send-commands-multiple.html): reference for target groups.
* [Patch Manager — Patch Baselines](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-patch-baselines.html): reference for approval rules.
* [Session Manager — Logging](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html): reference for session audit records.
