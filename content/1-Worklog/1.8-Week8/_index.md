---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

Built a highly available web application as the closing exercise of the Explore AWS Services chapter, combining VPC subnets across two Availability Zones, an Application Load Balancer, an Auto Scaling Group, and a multi-AZ database. The week assembled the pieces studied separately in weeks 1 to 7 into one architecture and tested its behaviour under failure.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Prepared the network layer: <br>&emsp; + Created a VPC with public and private subnets in two Availability Zones <br>&emsp; + Set route tables, an internet gateway, and a NAT gateway <br>&emsp; + Planned the security group chain from load balancer to application to database <br>&emsp; + Verified outbound access from a private subnet instance | 09/11/2026 | 09/11/2026 | [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 2 | Built the application layer: <br>&emsp; + Created a launch template with user data installing the application <br>&emsp; + Created an Auto Scaling Group spanning both private subnets <br>&emsp; + Registered the group with an Application Load Balancer target group <br>&emsp; + Set the health check path and confirmed targets turned healthy | 10/11/2026 | 10/11/2026 | [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 3 | Built the data layer: <br>&emsp; + Created a DB subnet group across both Availability Zones <br>&emsp; + Deployed an RDS instance with multi-AZ enabled <br>&emsp; + Connected the application to the writer endpoint <br>&emsp; + Read the failover behaviour and the endpoint it preserves | 11/11/2026 | 11/11/2026 | [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 4 | Tested failure and recovery: <br>&emsp; + Terminated an instance and watched the group replace it <br>&emsp; + Failed an instance health check and watched it leave the target group <br>&emsp; + Triggered a database failover and measured the reconnect gap <br>&emsp; + Read the load balancer and Auto Scaling metrics during each test | 12/11/2026 | 12/11/2026 | [Highly Available Web Application](https://000021.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Drew the architecture and labelled each failure it survives <br>&emsp; + Listed what remains a single point of failure <br>&emsp; + Deleted resources in dependency order <br>&emsp; + Confirmed the NAT gateway and elastic IP were released | 13/11/2026 | 13/11/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon VPC | Two public and two private subnets across two AZs; internet gateway; one NAT gateway | ap-southeast-1 | The NAT gateway is billed hourly plus data processed; the largest cost of the week |
| Application Load Balancer | Internet-facing listener on port 80; target group with a path-based health check | ap-southeast-1 | Billed hourly plus capacity units; deleted at the end of the week |
| EC2 Auto Scaling | Launch template with user data; minimum 2, desired 2, maximum 4 across both private subnets | ap-southeast-1 | Instance hours only; kept at t3.micro |
| Amazon RDS | Multi-AZ deployment; DB subnet group across two AZs; security group allowing only the application group | ap-southeast-1 | Multi-AZ roughly doubles instance cost; deleted after the failover test |
| Amazon CloudWatch | Target health, request count, and CPU metrics observed during the failure tests | ap-southeast-1 | Basic metrics are free; no alarms retained |

### Learning and Practical Outcomes

#### Availability as a Property of the Whole Architecture

Learned that availability is not a feature of any single service but a property of how the layers are arranged: the load balancer removes an unhealthy target, the Auto Scaling Group replaces a lost instance, and the multi-AZ database promotes a standby. Each mechanism covers a different failure, and leaving one out leaves a gap the others cannot close.

Can explain why resources must span two Availability Zones for each mechanism to help: an Auto Scaling Group confined to one subnet cannot replace capacity when that zone is impaired, and a DB subnet group in one zone cannot host a standby.

#### Network Layer and the Security Group Chain

Built public subnets for the load balancer and private subnets for the application and database, with a NAT gateway providing outbound access for instances that must not be reachable from the internet. Learned that the NAT gateway is billed while it exists regardless of traffic, which made it the first thing to delete at cleanup.

Configured the security groups as a chain, each referencing the previous group as its source rather than an address range: the load balancer group accepts the internet, the application group accepts the load balancer group, and the database group accepts the application group. Learned that referencing a group rather than a CIDR keeps the rule correct as instance addresses change.

#### Load Balancer Health Checks

Learned that the health check path decides what healthy means, and that a path returning a page while the application is still starting will mark a target healthy too early. Set the path, interval, and threshold deliberately, then watched a target move through initial, healthy, and unhealthy states.

Can distinguish the load balancer removing traffic from an unhealthy target, which is immediate, from Auto Scaling replacing that instance, which happens only when the group uses the load balancer health check type. Learned that leaving the group on EC2 health checks alone means an application failure on a running instance is never replaced.

#### Database Failover

Observed a multi-AZ failover and learned that the endpoint name does not change: the DNS record is repointed to the promoted standby, so the application reconnects to the same endpoint. Measured the gap during which connections failed and learned that the application must retry rather than assume a permanent error.

Can state what multi-AZ does and does not provide: it protects against the loss of an instance or a zone, but it is not a read-scaling mechanism and not a substitute for backups, since both copies carry the same logical data.

#### Remaining Single Points of Failure

Identified what the architecture still does not survive: the single NAT gateway in one zone, the single Region, and the absence of any backup restore path tested within the lab. Being able to name these is the part of the exercise that carries into the later reliability topics.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Targets stayed unhealthy after the group launched instances | The health check path returned 404 because the application served a different route | Corrected the health check path, after which targets turned healthy |
| Instances in the private subnet could not install packages | The route table had no route to the NAT gateway | Added the route, then re-ran the user data installation |
| The application could not reach the database | The database security group allowed a CIDR that no longer matched the instances | Changed the rule to reference the application security group instead |
| An unhealthy instance kept serving no traffic but was never replaced | The Auto Scaling Group used EC2 health checks only | Switched the group to the load balancer health check type |
| Cost rose faster than expected during the week | The NAT gateway and multi-AZ database were billed continuously | Deleted both immediately after the failover test rather than at week end |

### Resource Cleanup

- [x] Deleted the Auto Scaling Group, then the launch template
- [x] Deleted the load balancer and its target group
- [x] Deleted the RDS instance and chose not to retain a final snapshot
- [x] Deleted the NAT gateway and released its elastic IP
- [x] Deleted subnets, route tables, the internet gateway, and the VPC in dependency order
- [x] Confirmed in Cost Explorer that NAT gateway and load balancer charges stopped

### Supplementary Material

* [ELB — Target Group Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html): reference for path, interval, and thresholds.
* [EC2 Auto Scaling — Health Checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/healthcheck.html): reference for the load balancer health check type.
* [Amazon RDS — Multi-AZ Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html): reference for failover behaviour.
* [VPC — NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html): reference for outbound access and pricing.
