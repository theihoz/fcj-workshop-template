---
title: "Worklog"
date: 2026-09-23
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

**On this page** you will find the worklog of a 13-week internship at First Cloud Journey — AWS Study Group, running from **23/09/2026 to 18/12/2026**. Each week records the objectives set, the tasks carried out session by session, the configurations applied, the problems encountered, and the knowledge gained.

The programme follows the chapter order of [First Cloud Journey](https://cloudjourney.awsfcaj.com/): the AWS foundations first, then the core services assembled into one highly available architecture, then migration, and finally automation and infrastructure as code. AWS Documentation is added per topic for configuration and concept reference.

Weeks that have already taken place are recorded as completed work. Weeks that have not yet begun are recorded as a plan: objectives, the sessions intended, and the expected outcomes.

## Weekly Overview

### Phase 1 — AWS Foundations (Weeks 1–4)

**Week 1:** [FCAJ orientation, AWS service categories, account, Console, CLI, and introductory EC2](1.1-week1/)
- Internship rules, learning method, and a way to record practice
- AWS service categories: compute, storage, networking, database
- AWS account, Management Console, and AWS CLI configuration
- Launching an EC2 instance, SSH access, and attaching an EBS volume

**Week 2:** [Amazon S3, Amazon CloudFront, caching, and the content delivery flow](1.2-week2/)
- Buckets, objects, keys, and prefixes
- CloudFront distributions, origins, and edge locations
- Cache hit and cache miss, and how cache duration affects updates
- The user → CloudFront → S3 request path

**Week 3:** [EC2 storage, EBS snapshots, AMIs, IAM roles, and ALB load balancing](1.3-week3/)
- EBS against instance store, mounting a volume, and snapshots
- IAM users, roles, policies, and least privilege
- An IAM role attached to EC2 instead of keys on the instance
- Application Load Balancer listeners, target groups, and health checks

**Week 4:** [Amazon RDS, Amazon Lightsail, EC2 Auto Scaling, and Amazon CloudWatch](1.4-week4/)
- Managed databases, endpoints, and application connectivity
- Lightsail plans and blueprints for a simple deployment
- Launch templates and Auto Scaling capacity limits
- Metrics, logs, Logs Insights, alarms, and dashboards

### Phase 2 — Core Services and a Complete Architecture (Weeks 5–8)

**Week 5:** [Hybrid DNS with Route 53, S3 static website hosting, and AWS Cloud9](1.5-week5/)
- Public and private hosted zones, and the A, CNAME, and alias record types
- Route 53 Resolver inbound and outbound endpoints with forwarding rules
- Static website hosting, bucket policies, and website against REST endpoints
- A browser IDE on Cloud9 and its managed temporary credentials

**Week 6:** [AWS Budgets, Cost Explorer, EC2 right-sizing, and AWS Support](1.6-week6/)
- Cost budgets with alerts on actual and forecast spend
- Reading cost by service, Region, and usage type
- Compute Optimizer findings and changing an instance type
- Support plans, case severity, and Trusted Advisor checks

**Week 7:** [AWS CLI on EC2, tags and Resource Groups, and tag-based IAM access](1.7-week7/)
- Instance profiles against access keys on the instance
- Query, filters, and output formats in the CLI
- A tagging convention, Resource Groups, and cost allocation tags
- The aws:ResourceTag and aws:RequestTag condition keys

**Week 8:** [A highly available web application across two Availability Zones](1.8-week8/)
- Public and private subnets in two AZs with a NAT gateway
- An Auto Scaling Group behind an Application Load Balancer
- A multi-AZ RDS deployment and its failover behaviour
- Failure testing, and naming the single points of failure that remain

### Phase 3 — Migration (Weeks 9–10)

**Week 9:** [Server migration with AWS VM Import/Export](1.9-week9/)
- Rehost, replatform, and refactor as migration strategies
- Staging a disk image in S3 and the vmimport service role
- Running an import task through to an AMI
- Validating the migrated server and recording the manual corrections

**Week 10:** [Database migration with AWS DMS and AWS SCT](1.10-week10/)
- Schema conversion between engines and the assessment report
- A replication instance, endpoints, and table mappings
- Full load followed by change data capture
- Data validation, the cutover sequence, and its rollback point

### Phase 4 — Automation, Infrastructure as Code, and Closing (Weeks 11–13)

**Week 11:** [Serverless automation with AWS Lambda, EventBridge, and Step Functions](1.11-week11/) — *planned*
- An execution role and a function that stops servers by tag
- An EventBridge schedule and a notification to Slack
- Retry behaviour, a dead-letter target, and an error alarm
- A Step Functions state machine with Task, Choice, Retry, and Catch

**Week 12:** [Fleet operations with Systems Manager and infrastructure as code with CloudFormation](1.12-week12/) — *planned*
- Managed nodes, Run Command, Inventory, and Patch Manager
- Shell access with Session Manager and no inbound port
- Template structure: Resources, Parameters, Outputs, and Mappings
- Change sets, rollback, DeletionPolicy, and UpdateReplacePolicy

**Week 13:** [Closing the internship: the workshop, a cost and security review, and handover](1.13-week13/) — *planned*
- Rebuilding the week 8 architecture from a single template
- Completing the workshop content on private S3 access through VPC endpoints
- A cost review of the whole period and a security review of what remains
- Final documentation, self-evaluation, and the handover session

## Closing Deliverables

By the end of week 13 the internship produces:

- **Worklog:** 13 weeks of objectives, configurations, problems, and outcomes
- **Workshop:** a complete guide to reaching Amazon S3 privately from a VPC and from on-premises
- **Infrastructure as code:** CloudFormation templates for the highly available architecture
- **Operational notes:** a weekly cleanup routine, a tagging convention, and a cost control baseline
- **Self-evaluation:** the services practised, the services only read about, and what to study next
