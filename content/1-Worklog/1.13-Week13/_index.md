---
title: "Week 13 Worklog"
date: 2026-12-14
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Week 13 Objectives

Closed the Operations section with infrastructure as code using AWS CloudFormation: writing templates, creating and updating stacks, reading change sets before applying them, and handling rollback. The week rebuilt the week 8 architecture as a template so it could be created and destroyed repeatably.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Learned template structure: <br>&emsp; + Read the Resources, Parameters, Outputs, and Mappings sections <br>&emsp; + Wrote a first template creating a VPC and a subnet <br>&emsp; + Created the stack and read the event list in order <br>&emsp; + Deleted the stack and watched resources removed in reverse | 14/12/2026 | 14/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 2 | Parameterised and referenced: <br>&emsp; + Added parameters with types, defaults, and allowed values <br>&emsp; + Used Ref and GetAtt to link resources <br>&emsp; + Added Outputs exporting the subnet and security group identifiers <br>&emsp; + Used a pseudo parameter for the Region and account | 15/12/2026 | 15/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 3 | Updated stacks safely: <br>&emsp; + Created a change set and read the planned actions before applying <br>&emsp; + Made an update requiring replacement and read the warning <br>&emsp; + Caused a failed update and observed automatic rollback <br>&emsp; + Read the DeletionPolicy and UpdateReplacePolicy attributes | 16/12/2026 | 16/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 4 | Rebuilt the week 8 architecture as a template: <br>&emsp; + Declared the VPC, subnets, load balancer, Auto Scaling Group, and database <br>&emsp; + Used DependsOn where ordering was not inferred <br>&emsp; + Created the full stack from one template and tested the application <br>&emsp; + Deleted the whole stack in one action and confirmed nothing remained | 17/12/2026 | 17/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared console creation against template creation on repeatability and review <br>&emsp; + Listed which values belong in parameters and which in the template body <br>&emsp; + Stored the templates in the repository <br>&emsp; + Confirmed all stacks were deleted and no resources were orphaned | 18/12/2026 | 18/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS CloudFormation | Four stacks created and deleted; change sets used before every update | ap-southeast-1 | The service is free; the resources it creates are billed |
| Amazon VPC | VPC, subnets, route tables, and internet gateway declared in the template | ap-southeast-1 | No charge for these components themselves |
| Application Load Balancer | Declared with listener and target group, created and deleted through the stack | ap-southeast-1 | Billed hourly while the stack existed |
| EC2 Auto Scaling | Launch template and group declared with parameterised capacity | ap-southeast-1 | Instance hours only; capacity kept at the minimum |
| Amazon RDS | Declared with DeletionPolicy set to Delete for the lab | ap-southeast-1 | Instance hours and storage; removed with the stack |

### Learning and Practical Outcomes

#### Template Structure and Stack Lifecycle

Learned the sections of a template and what each is for: Resources declares what exists, Parameters accepts values at creation, Outputs publishes values for reference, and Mappings holds lookup tables such as per-Region image identifiers. Can explain that a stack is the unit of lifecycle, so creation, update, and deletion all apply to the set rather than to individual resources.

Read the event list during creation and deletion and learned that CloudFormation orders operations from the dependency graph, creating in dependency order and deleting in reverse. Being able to read the first failing event is the fastest route to a cause, because later events are consequences of it.

#### References and Parameters

Used Ref to reference a resource or parameter value and GetAtt to reach an attribute of a created resource, and learned that these references are what build the dependency graph, so explicit ordering is rarely needed. Used DependsOn only where an ordering requirement existed that no reference expressed.

Added parameters with types, defaults, and allowed values, and learned where the boundary sits: what differs between environments belongs in a parameter, while what defines the architecture belongs in the template body. Over-parameterising makes a template configurable but no longer a statement of the intended design.

#### Change Sets and Rollback

Created change sets before applying updates and learned to read the planned action per resource, particularly whether an update is in place or requires replacement. Can explain why this matters: a replacement creates a new resource and deletes the old one, which loses any data the old resource held.

Caused a failed update and watched the automatic rollback return the stack to its previous state, learning that rollback protects consistency but can itself fail and leave the stack needing manual attention. Read DeletionPolicy and UpdateReplacePolicy and understand that Retain is what protects a database from being destroyed by a stack change, which is the setting a production template needs and a lab template does not.

#### Infrastructure as Code Compared with Console Work

Rebuilt the week 8 architecture from one template and can state what changed in practice: the architecture became reviewable as a file, repeatable without a checklist, and removable in one action with no orphaned resources. The cleanup problems of weeks 8 and 9 do not recur, because deletion follows the same dependency graph as creation.

Can also name the cost: a template must be written and debugged before it helps, and an error in a template applies to every resource it creates, so a change set review takes the place of noticing a mistake in the console.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Stack creation failed on the load balancer resource | The subnets referenced were in a single Availability Zone | Changed the template to reference both subnets, then recreated the stack |
| An update replaced the database instead of modifying it | The changed property required replacement | Read the change set first in later updates and avoided that property |
| Stack deletion failed and left resources behind | The S3 bucket in the stack was not empty | Emptied the bucket, then retried the deletion |
| A rollback left the stack in a state that blocked updates | The rollback itself failed partway | Continued the rollback from the console, then deleted and recreated the stack |
| The AMI identifier worked in one Region and failed in another | Image identifiers are Region-specific | Moved the identifiers into a Mappings section keyed by Region |

### Resource Cleanup

- [x] Deleted all four CloudFormation stacks created during the week
- [x] Confirmed the load balancer, Auto Scaling Group, and database were removed with their stack
- [x] Emptied and removed the bucket that had blocked a stack deletion
- [x] Checked for orphaned resources left by failed rollbacks
- [x] Committed the templates to the repository for reuse

### Supplementary Material

* [CloudFormation — Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): reference for the template sections.
* [CloudFormation — Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html): reference for reviewing updates before applying.
* [CloudFormation — Resource Attributes](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html): reference for DeletionPolicy and UpdateReplacePolicy.
* [CloudFormation — Intrinsic Functions](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html): reference for Ref, GetAtt, and pseudo parameters.
