---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

Use EC2 to study data management, application permissions, and load balancing: EBS snapshots, AMIs, IAM roles attached to an instance, and an Application Load Balancer in front of two servers. The week built on the single server of week 1 and turned it into a small application with its storage, its permissions, and its traffic entry point configured deliberately.

* Distinguish EBS from instance store, and a snapshot from an AMI.
* Read an IAM policy and explain what it allows on which resource.
* Give an application permissions through a role rather than through keys on the instance.
* Put an Application Load Balancer in front of the instances and watch a health check decide.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Managed EC2 storage: <br>&emsp; + Compared EBS against instance store on persistence <br>&emsp; + Mounted an attached volume and wrote test data to it <br>&emsp; + Created an EBS snapshot and read what it captures <br>&emsp; + Created a volume from the snapshot and verified the data | 05/10/2026 | 05/10/2026 | [Getting Started with Amazon EC2](https://000004.awsfcaj.com/) |
| 2 | Read IAM and permission scope: <br>&emsp; + Distinguished users, groups, roles, and policies <br>&emsp; + Read Effect, Action, Resource, and Condition in a policy document <br>&emsp; + Separated a trust policy from a permissions policy <br>&emsp; + Applied least privilege to a read-only application | 06/10/2026 | 06/10/2026 | [Access Management with IAM](https://000002.awsfcaj.com/) |
| 3 | Gave an application permissions: <br>&emsp; + Created a role with S3 read access and an EC2 trust policy <br>&emsp; + Attached the role to the instance through its instance profile <br>&emsp; + Listed a bucket from the instance with no access key stored <br>&emsp; + Removed a permission deliberately and read the resulting error | 07/10/2026 | 07/10/2026 | [Application Access through an IAM Role](https://000048.awsfcaj.com/) |
| 4 | Deployed an application and captured the environment: <br>&emsp; + Installed a sample web application and checked the service status <br>&emsp; + Compared the listening port against the security group rules <br>&emsp; + Created an AMI from the configured instance <br>&emsp; + Launched a second instance from that AMI and confirmed it served the same page | 08/10/2026 | 08/10/2026 | [Getting Started with Amazon EC2](https://000004.awsfcaj.com/) |
| 5 | Load balanced and cleaned up: <br>&emsp; + Compared ALB and NLB use cases <br>&emsp; + Created a target group, registered both instances, and set the health check path <br>&emsp; + Created an internet-facing listener and tested request distribution <br>&emsp; + Deleted the load balancer, instances, snapshots, and AMI | 09/10/2026 | 09/10/2026 | [Load Balancing Section of the FCJ Workshop](https://000006.awsfcaj.com/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon EC2 | Two t3.micro instances serving a sample application; one AMI created from the first | ap-southeast-1 | Instance hours within the free tier; both terminated at week end |
| Amazon EBS | One additional volume mounted and written to; one snapshot; one volume restored from it | ap-southeast-1 | Snapshots are billed until deleted; all were deleted |
| AWS IAM | One role with S3 read-only access, an EC2 trust policy, and an instance profile | Global | No charge |
| Application Load Balancer | Internet-facing listener on port 80; target group with both instances; health check on the application path | ap-southeast-1 | Billed hourly plus capacity units; deleted the same day |

### Learning and Practical Outcomes

#### EC2 Storage and Backup

EBS volumes are managed separately from the instance, while instance store is tied to the physical host and lost when the instance stops. Learned to read the storage type and the delete-on-termination setting to know which data survives an instance being terminated.

Mounted a volume, wrote data, took a snapshot, and restored a volume from it. Learned that a snapshot is a point-in-time copy stored independently of the volume, so it survives the volume's deletion, and that restoring creates a new volume rather than rolling the original back.

Can distinguish the two things that look similar: a snapshot preserves the data on a volume, an AMI preserves a server's configuration so a new instance can be launched from it.

#### IAM and Permission Scope

Can read the elements of a policy — Effect, Action, Resource, Condition — and say what a given document permits. Learned the separation that causes the most confusion: a trust policy says who may assume a role, a permissions policy says what the role may then do, and a role with the wrong trust policy fails before any permission is evaluated.

Applied least privilege concretely: an application that only reads objects needs neither write nor delete, and writing the narrow policy first makes a later failure informative rather than mysterious.

#### IAM Roles for EC2

Created a role with S3 read access and attached it through the instance profile, then listed a bucket from the instance with no access key written to disk. Learned that the instance receives short-lived credentials automatically and that they rotate without intervention.

Removed a permission deliberately and read the resulting error, which named the action and the resource. That is the fastest route to the cause: the error says which action was denied, so the attached role's policy is the thing to read next.

#### Web Application and the AMI

Installed a sample application, checked the service status, and compared its listening port against the security group rules. Learned the order to check when a browser cannot reach the page: the service is running, the port is the one expected, the security group allows it, and only then the address being used.

Created an AMI from the configured instance and launched a second instance from it, which served the same page with no further setup. This is the step that made the load balancer exercise possible, and the same mechanism the launch template in week 4 depends on.

#### ALB Load Balancing

An Application Load Balancer works at the HTTP level and can route on the request itself, while a Network Load Balancer works at the connection level and is the choice for non-HTTP traffic. Identified the three pieces: the listener accepts requests, the target group holds the servers, and the health check decides which of them should receive traffic.

Registered both instances, set the health check path, and watched a target move from initial to healthy. Learned that the health check path defines what healthy means, and that the load balancer removes traffic from an unhealthy target but does not replace it — which is the gap Auto Scaling fills in week 4.

Can trace the path user → load balancer → target group → instance and know what to inspect at each hop when a target is unhealthy: the path, the port, and the security group.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Data written to the extra volume was missing after a reboot | The volume was mounted manually and not recorded in the filesystem table | Added the mount entry so it mounts on boot, then verified after a reboot |
| The CLI on the instance returned AccessDenied listing the bucket | The role allowed a different bucket than the one requested | Read the resource in the error, then corrected the policy resource |
| The second instance launched from the AMI served nothing | The application service was not enabled to start on boot | Enabled the service, recreated the AMI, and relaunched |
| Both targets stayed unhealthy in the target group | The health check path did not exist on the application | Set the health check path to a route the application serves |
| The load balancer address returned a timeout | The instance security group did not accept traffic from the load balancer | Changed the rule to reference the load balancer security group as its source |

### Resource Cleanup

- [x] Deleted the load balancer and its target group
- [x] Terminated both instances and confirmed their volumes were deleted
- [x] Deregistered the AMI and deleted the snapshot behind it
- [x] Deleted the EBS snapshot and the volume restored from it
- [x] Kept the IAM role and instance profile for reuse in week 4

### Supplementary Material

* [Amazon EBS — Snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html): reference for point-in-time copies and restores.
* [IAM Roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html): reference for instance profiles and temporary credentials.
* [ALB — Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html): reference for targets, listeners, and health checks.
* [Amazon EC2 — Creating an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html): reference for capturing a configured instance.
