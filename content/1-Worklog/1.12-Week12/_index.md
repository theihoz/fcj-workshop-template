---
title: "Week 12 Worklog"
date: 2026-12-07
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

{{% notice info %}}
Week 12 has not started yet. This page records the plan for the week: the objectives, the sessions intended, the configurations to be made, and the outcomes expected. It will be rewritten as a record of work once the week is complete.
{{% /notice %}}

### Week 12 Objectives

Close the Operations section with the two capabilities that make a system maintainable: fleet operation with AWS Systems Manager, and infrastructure as code with AWS CloudFormation. The first replaces per-instance key-based access with a managed, logged, permission-controlled path; the second replaces console clicking with a template that can be reviewed, versioned, and destroyed in one action.

* Bring instances under Systems Manager management and operate them without SSH.
* Patch a fleet and store configuration values, including a secret, in Parameter Store.
* Open a shell through Session Manager with no inbound port and no key pair.
* Write CloudFormation templates and update stacks safely through change sets.

### Learning and Practice Plan

| Session | Task | Planned Start Date | Planned Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Bring instances under management: <br>&emsp; + Read what the SSM Agent requires to register <br>&emsp; + Attach the managed instance role to the instances <br>&emsp; + Confirm the instances appear as managed nodes <br>&emsp; + Run a shell command across a tag-selected target group with Run Command | 07/12/2026 | 07/12/2026 | [Service Management and Task Automation with Systems Manager](https://000031.awsfcaj.com/) |
| 2 | Patch, store configuration, and open sessions: <br>&emsp; + Read patch baselines and run Patch Manager in scan then install mode <br>&emsp; + Store configuration values in Parameter Store, including a SecureString <br>&emsp; + Open a shell with Session Manager and remove SSH from the security group <br>&emsp; + Enable session logging and restrict sessions by instance tag | 08/12/2026 | 08/12/2026 | [Working with Systems Manager Session Manager](https://000058.awsfcaj.com/) |
| 3 | Learn CloudFormation template structure: <br>&emsp; + Read the Resources, Parameters, Outputs, and Mappings sections <br>&emsp; + Write a first template creating a VPC and a subnet <br>&emsp; + Create the stack and read the event list in order <br>&emsp; + Delete the stack and watch resources removed in reverse | 09/12/2026 | 09/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 4 | Parameterise and update safely: <br>&emsp; + Add parameters with types, defaults, and allowed values <br>&emsp; + Use Ref and GetAtt to link resources, and Outputs to export identifiers <br>&emsp; + Create a change set and read the planned actions before applying <br>&emsp; + Cause a failed update, observe rollback, and read DeletionPolicy | 10/12/2026 | 10/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | Review and clean up: <br>&emsp; + Compare Session Manager against key-based SSH on access, audit, and cost <br>&emsp; + Document the managed instance role as a reusable baseline <br>&emsp; + Delete test instances, parameters, associations, and stacks <br>&emsp; + Set retention on the session and command log groups | 11/12/2026 | 11/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Planned Configurations

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon EC2 | Two t3.micro instances as managed nodes, one Linux and one Windows | ap-southeast-1 | Instance hours only; terminated at the end of the week |
| AWS IAM | Managed instance role with the SSM core policy, plus a policy restricting sessions by tag | Global | No charge |
| AWS Systems Manager | Managed nodes, one Run Command document, Inventory enabled, one patch baseline run in scan then install mode | ap-southeast-1 | Standard-tier node management is free; advanced parameters are billed |
| Parameter Store | Standard parameters for configuration plus one SecureString encrypted with the AWS managed key | ap-southeast-1 | Standard parameters are free; the KMS request volume is negligible |
| Session Manager | Sessions with no inbound port; session logging to CloudWatch Logs | ap-southeast-1 | No charge for the service; log storage is billed |
| AWS CloudFormation | One VPC and subnet template, then one parameterised template with Outputs and a change set | ap-southeast-1 | No charge for stacks; the resources they create are billed |

### Expected Knowledge and Practical Skills

#### Bringing a Fleet Under Management

Learn the three conditions an instance must meet to register as a managed node: the SSM Agent running, an instance profile granting the SSM core permissions, and a network path to the Systems Manager endpoints, whether through the internet or through VPC endpoints. Expect to diagnose at least one instance that fails to register, and to check those three in that order.

Run a command across a tag-selected group rather than per instance, and read the per-instance output and command history. The point to record is that the target is chosen by attribute, so a correct tagging convention — the one established in week 7 — is what makes fleet operation possible at all.

#### Patching and Configuration Storage

Read how a patch baseline encodes approval rules, so that patching is a policy applied on a schedule rather than a manual decision per server. Run Patch Manager in scan mode first to see what would change, then in install mode, and read the compliance report afterwards.

Store configuration in Parameter Store and compare a plain String against a SecureString, which is encrypted with a KMS key and therefore also requires decrypt permission to read. This is the correct home for the kind of value that was put in a Lambda environment variable in week 11.

#### Session Manager Against Key-based SSH

Open a shell with no inbound port open and no key pair on the instance, then remove the SSH rule from the security group and confirm access still works. Be able to state the three differences that matter: no inbound port is exposed, access is granted by IAM policy rather than by possession of a key, and every session can be logged.

Write a policy restricting sessions by instance tag, and read the same gap noted in week 7: if the caller may also change tags, the tag condition can be circumvented, so the tagging action must be restricted too.

#### CloudFormation Template Structure

Read a template as four parts: Resources declaring what exists, Parameters taking the values that differ per deployment, Outputs exporting identifiers other stacks or operators need, and Mappings holding lookup values such as a per-Region AMI. Create a first stack and read the event list, which shows creation order, then delete it and watch removal happen in reverse dependency order.

Use Ref and GetAtt to link resources and learn why that matters more than it first appears: a referenced value lets CloudFormation infer the dependency graph, so explicit DependsOn is needed only where no reference exists.

#### Safe Updates and Rollback

Create a change set and read the planned actions before applying, paying attention to any action marked as requiring replacement, since replacement destroys and recreates the resource and anything stored on it. Cause a failed update deliberately and observe the automatic rollback to the previous state.

Read DeletionPolicy and UpdateReplacePolicy and be able to explain which resources warrant Retain: a database or a bucket holding data that should outlive the stack. The expected conclusion of the week is that the template is reviewable in a way console clicking is not, and that the review happens at the change set, not after the fact.

### Risks Anticipated and Checks Prepared

| Risk | Why it is expected | Check planned |
| --- | --- | --- |
| An instance does not appear as a managed node | A missing instance profile, a stopped agent, or no path to the SSM endpoints | Check the three conditions in order rather than recreating the instance |
| Reading a SecureString fails | The caller has Parameter Store access but no KMS decrypt permission | Read the error text, then add decrypt permission for the key used |
| Session Manager cannot connect from a private subnet | No internet route and no VPC endpoints for the SSM services | Decide between a NAT path and interface endpoints, and record the cost difference |
| A stack update replaces a resource unexpectedly | Some property changes require replacement rather than an in-place update | Read the change set before applying and stop if replacement is listed |
| A stack delete leaves resources behind | A non-empty S3 bucket, or a resource set to Retain | Empty the bucket first, then confirm the stack deletes cleanly |

### Planned Cleanup

- [ ] Terminate the managed node test instances and confirm their volumes are deleted
- [ ] Delete the test parameters, keeping the parameter naming convention documented
- [ ] Delete the Run Command associations and the patch baseline created for the lab
- [ ] Delete every CloudFormation stack and confirm no resource is orphaned
- [ ] Store the templates in the repository rather than only in the console
- [ ] Set retention on the session and command log groups

### Supplementary Material

* [Systems Manager — Managed Node Requirements](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-prereqs.html): reference for agent, role, and connectivity.
* [Session Manager — Getting Started](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started.html): reference for permissions and session logging.
* [Parameter Store — Parameter Types](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-about-examples.html): reference for String and SecureString.
* [CloudFormation — Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): reference for the template sections.
* [CloudFormation — Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html): reference for reviewing an update before applying it.
