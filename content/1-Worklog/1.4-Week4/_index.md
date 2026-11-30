---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

Studied Amazon RDS, Amazon Lightsail, Amazon EC2 Auto Scaling, and Amazon CloudWatch through the First Cloud Journey workshops. The week applied the EC2, IAM role, and load balancer work from week 3 to database connectivity, application scaling, and system monitoring, which are the three pieces still missing before a complete architecture could be built.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Created a managed database: <br>&emsp; + Read database engines, DB instances, endpoints, and ports <br>&emsp; + Prepared a DB subnet group and the security group rules <br>&emsp; + Created a DB instance and connected to it from EC2 <br>&emsp; + Took a snapshot and restored it to a new instance | 12/10/2026 | 12/10/2026 | [Create a Database with Amazon RDS](https://000005.awsfcaj.com/) |
| 2 | Deployed with Lightsail: <br>&emsp; + Compared plans and blueprints and read what each plan includes <br>&emsp; + Deployed one sample application from a blueprint <br>&emsp; + Configured networking and tested browser access <br>&emsp; + Created a snapshot and read the instance upgrade workflow | 13/10/2026 | 13/10/2026 | [Optimize Costs with Amazon Lightsail](https://000045.awsfcaj.com/) |
| 3 | Scaled an application automatically: <br>&emsp; + Created a launch template from the week 3 configuration <br>&emsp; + Created an Auto Scaling Group with minimum, desired, and maximum capacity <br>&emsp; + Attached the group to the load balancer target group <br>&emsp; + Tested manual, scheduled, and dynamic scaling | 14/10/2026 | 14/10/2026 | [Application Scaling with EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | Monitored the system: <br>&emsp; + Read metrics, then log groups and log streams <br>&emsp; + Queried logs with Logs Insights and built a metric filter <br>&emsp; + Created an alarm on a CPU metric and tested it <br>&emsp; + Built a dashboard combining instance and load balancer metrics | 15/10/2026 | 15/10/2026 | [System Monitoring with CloudWatch](https://000008.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Summarized the configurations, checks, and observations of the week <br>&emsp; + Explained the role of each of the four services in one application <br>&emsp; + Deleted resources following the guides <br>&emsp; + Inspected remaining snapshots and volumes | 16/10/2026 | 16/10/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon RDS | One db.t3.micro instance; DB subnet group across two subnets; security group accepting only the application group | ap-southeast-1 | Instance hours and storage; deleted at the end of the week |
| Amazon Lightsail | One sample application instance on the smallest plan; one snapshot | ap-southeast-1 | Fixed monthly price billed hourly; the instance and snapshot were deleted |
| EC2 Auto Scaling | Launch template from the week 3 AMI; minimum 1, desired 2, maximum 4; one scheduled and one target tracking policy | ap-southeast-1 | Instance hours only; kept at t3.micro |
| Elastic Load Balancing | The week 3 Application Load Balancer reused as the target of the Auto Scaling Group | ap-southeast-1 | Billed hourly; deleted together with the group |
| Amazon CloudWatch | One metric filter, one CPU alarm, one dashboard, and a Logs Insights query | ap-southeast-1 | Basic metrics are free; the alarm and dashboard are within the free allowance |

### Learning and Practical Outcomes

#### Amazon RDS

Learned what managed means in practice: the engine, patching, backups, and failover are handled by the service, while the schema, the queries, and the connection details remain the responsibility of the application. Can distinguish the engine, the DB instance class, the endpoint, and the port, and know that an application connects to the endpoint name rather than to an address.

Created a DB instance and connected from an EC2 instance. Learned the order to check when a connection fails: the instance status first, then the endpoint and port, then the security group rule, then the credentials — because the error message often cannot distinguish a network block from a wrong password.

Took a snapshot and restored it to a new instance, learning that a restore creates a new instance with a new endpoint rather than overwriting the original. That is the detail which decides how a restore is actually used during an incident.

#### Amazon Lightsail

Lightsail bundles the instance, storage, and a data transfer allowance into one fixed monthly price, which makes it predictable in a way an assembled EC2 deployment is not. Read what each plan includes and which components are billed separately before choosing one.

Deployed a sample application from a blueprint and reached it in a browser. Learned where the trade-off sits: the simplicity comes from fewer settings being exposed, so a workload that later needs VPC-level control, Auto Scaling, or a load balancer with its own rules outgrows Lightsail and moves back to EC2.

Created a snapshot and read the upgrade workflow, which creates a larger instance from the snapshot rather than resizing in place.

#### Amazon EC2 Auto Scaling

Learned the division of responsibility that week 3 left incomplete: a load balancer distributes requests across the instances that exist, while an Auto Scaling Group changes how many exist. Neither replaces the other, and only the two together keep an application both reachable and sized to its load.

Created a launch template and a group spanning two subnets, then attached it to the week 3 target group and confirmed that new instances registered and turned healthy. Tested the three ways capacity changes: setting desired capacity manually, a scheduled action, and a target tracking policy that follows a metric.

Read the activity history after each test and learned that it is the record explaining why capacity changed, which is the first thing to read when an instance count is unexpected. Also learned that a group confined to one subnet cannot replace capacity if that Availability Zone is impaired — the point that week 8 then built on.

#### Amazon CloudWatch

Distinguished the four things the service provides: metrics as numeric measurements over time, logs as event text, alarms as an evaluation of a metric against a threshold, and dashboards as a combined view. Learned that a metric is useless without the right time range and statistic selected, so reading begins with those two choices.

Queried logs with Logs Insights and built a metric filter, which turns a recurring log pattern into a metric that an alarm can watch. Created an alarm on CPU utilization and watched it move through insufficient data, OK, and in alarm states.

Compared the CPU metric against the Auto Scaling activity history and could explain the sequence: load rose, the metric crossed the threshold, the policy added capacity, and the metric settled. Being able to read that sequence is the practical outcome of the week.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The application could not connect to the RDS endpoint | The database security group did not allow the application security group on the database port | Added the rule referencing the application group rather than a CIDR |
| The restored snapshot did not appear in the application | The restore created a new instance with a new endpoint | Pointed the application at the new endpoint and recorded this as expected behaviour |
| New Auto Scaling instances stayed unhealthy in the target group | The launch template used an AMI without the application installed | Rebuilt the AMI from the configured week 3 instance and updated the template |
| The target tracking policy did not add capacity under load | The test load was too short for the metric period to register it | Ran a longer load test and watched the metric before expecting a scaling action |
| The CPU alarm sat in insufficient data | The alarm period was shorter than the metric reporting interval | Set the period to match basic monitoring at five minutes |

### Resource Cleanup

- [x] Deleted the RDS instance and the instance restored from the snapshot
- [x] Deleted the manual DB snapshot
- [x] Deleted the Lightsail instance and its snapshot
- [x] Deleted the Auto Scaling Group, then the launch template
- [x] Deleted the load balancer and target group reused from week 3
- [x] Deleted the alarm and dashboard, keeping the Logs Insights queries as notes
- [x] Confirmed no orphaned EBS volumes or snapshots remained

### Supplementary Material

* [Amazon RDS — Getting Started](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html): reference for creating and connecting to DB instances.
* [Amazon Lightsail — Overview](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html): reference for plans and included components.
* [EC2 Auto Scaling — Capacity Limits](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-capacity-limits.html): reference for minimum, desired, and maximum capacity.
* [CloudWatch — Metric Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html): reference for turning a log pattern into a metric.
