---
title: "Week 13 Worklog"
date: 2026-12-14
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

{{% notice info %}}
Week 13 has not started yet. This page records the plan for the closing week of the internship: the objectives, the sessions intended, the deliverables to be finished, and the reviews to be carried out. It will be rewritten as a record of work once the week is complete.
{{% /notice %}}

### Week 13 Objectives

Close the 13-week internship by turning the work of the previous twelve weeks into finished deliverables: the week 8 architecture rebuilt from a single CloudFormation template, the workshop on private access to Amazon S3 completed end to end, a cost review of the whole period, a security review of what remains, and a handover session.

* Rebuild the highly available architecture from one template and destroy it in one action.
* Finish and verify the workshop: S3 access from a VPC, from on-premises, and endpoint policies.
* Review the cost of the whole internship and state where the spend actually went.
* Review the security posture of the account and close what should not be left open.
* Finish the documentation, the self-evaluation, and the handover.

### Learning and Practice Plan

| Session | Task | Planned Start Date | Planned Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Rebuild the week 8 architecture as a template: <br>&emsp; + Declare the VPC, subnets, load balancer, Auto Scaling Group, and database <br>&emsp; + Use DependsOn only where ordering is not inferred from a reference <br>&emsp; + Create the full stack from one template and test the application <br>&emsp; + Delete the whole stack in one action and confirm nothing remains | 14/12/2026 | 14/12/2026 | [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/) |
| 2 | Complete the workshop build: <br>&emsp; + Deploy the two VPCs, the Transit Gateway, and the VPN instance from the prerequisites <br>&emsp; + Create the gateway endpoint and test S3 access from the cloud VPC <br>&emsp; + Create the interface endpoint and test access from the simulated on-premises side <br>&emsp; + Verify DNS resolution on both paths | 15/12/2026 | 15/12/2026 | [Workshop — Access S3 from VPC](../../5-workshop/5.3-s3-vpc/) |
| 3 | Finish the workshop content: <br>&emsp; + Write and test the endpoint policy section <br>&emsp; + Re-run every step from a clean account to check the instructions <br>&emsp; + Capture the screenshots and the architecture diagram <br>&emsp; + Verify the cleanup section removes every billable resource | 16/12/2026 | 16/12/2026 | [Workshop — VPC Endpoint Policies](../../5-workshop/5.5-policy/) |
| 4 | Review cost and security: <br>&emsp; + Read Cost Explorer across the whole internship grouped by service and by tag <br>&emsp; + List the five resources that drove most of the spend and why <br>&emsp; + Review IAM users, access keys, and roles, and remove what is unused <br>&emsp; + Check for public buckets, open security groups, and unencrypted volumes | 17/12/2026 | 17/12/2026 | [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/) |
| 5 | Finish documentation and hand over: <br>&emsp; + Complete the worklog, proposal, blog posts, and self-evaluation pages <br>&emsp; + Write the services practised against the services only read about <br>&emsp; + Present the workshop and the architecture to the team <br>&emsp; + Verify every account resource is cleaned up | 18/12/2026 | 18/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Planned Configurations

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS CloudFormation | One template covering the week 8 architecture; parameters for instance type and capacity; Outputs for the load balancer name | ap-southeast-1 | The stack is free; the resources it creates are billed while it exists |
| Amazon VPC | Two VPCs from the workshop prerequisites; a Transit Gateway; a Site-to-Site VPN to the strongSwan instance | ap-southeast-1 | The Transit Gateway, VPN connection, and interface endpoint are hourly charges; the largest cost of the week |
| VPC Endpoints | One gateway endpoint for S3 in the cloud VPC; one interface endpoint for the on-premises path | ap-southeast-1 | The gateway endpoint is free; the interface endpoint is billed per hour and per GB |
| Amazon S3 | One test bucket reached over both endpoint paths; an endpoint policy restricting access to it | ap-southeast-1 | Storage and requests within the free tier |
| Cost Explorer | The full internship period grouped by service, then by the week 7 allocation tags | Global | Reading in the console is free |

### Expected Deliverables and Outcomes

#### The Architecture as One Template

Rebuilding week 8 from a template is the test of whether the architecture is actually understood: every subnet association, security group reference, health check path, and subnet group that was clicked in the console must now be written down explicitly. Anything that was configured without being noticed in week 8 will surface here as a stack that does not create.

The result to record is a template that creates the working application and deletes it cleanly, plus a short note on which values became parameters and why. The expected conclusion is that parameters hold what differs per deployment — instance type, capacity, Region-specific AMI — while the structure stays in the template body.

#### The Workshop, Verified From Clean

The workshop covers reaching Amazon S3 privately: a gateway endpoint for compute inside the VPC, and an interface endpoint for traffic arriving from the simulated on-premises network over the VPN. The plan is to run every step again from a clean account, because instructions that work only on an account already half-configured are the usual failure of a written guide.

Be able to state the difference the workshop exists to teach: a gateway endpoint is a route table entry and costs nothing, while an interface endpoint is an elastic network interface with a DNS name, is billed hourly, and is the only one of the two reachable from outside the VPC. The endpoint policy section then shows that the endpoint itself can restrict which buckets are reachable through it, independent of the bucket policy.

#### Cost Review of the Whole Period

Read Cost Explorer over the full internship, grouped first by service and then by the allocation tags activated in week 7. The expectation from the weekly notes is that the hourly resources dominate: the NAT gateway and multi-AZ database in week 8, the Route 53 Resolver endpoints in week 5, the DMS replication instance in week 10, and the Transit Gateway and interface endpoint in this week.

The deliverable is a short list of the five largest cost drivers with the reason each one was billed, and a statement of the rule the period produced: per-hour resources must be deleted the same day the lab ends, because they are billed whether or not anything is using them.

#### Security Review of What Remains

Review the account rather than any single lab: IAM users and their access keys, roles left attached to nothing, buckets with public access, security groups open to 0.0.0.0/0, unencrypted volumes and snapshots, and whether the root account has MFA. The output is a list of what was closed and what was deliberately kept, with the reason.

#### Documentation, Self-evaluation, and Handover

Finish the worklog, the workshop, and the self-evaluation page, then present the architecture and the workshop to the team. The self-evaluation separates three things honestly: the services configured and tested, the services read about but not practised, and the topics to study next — containers, CI/CD, and the serverless application model being the obvious gaps left by a 13-week schedule.

### Risks Anticipated and Checks Prepared

| Risk | Why it is expected | Check planned |
| --- | --- | --- |
| The rebuilt stack fails partway through creation | A dependency or property that the console filled in implicitly | Read the failed event, fix the one resource, and re-create rather than editing the live stack |
| The VPN tunnel does not come up in the workshop | The strongSwan instance configuration or the Transit Gateway attachment | Check the tunnel status before testing S3 access, since every later step depends on it |
| S3 access from on-premises resolves to the public endpoint | Private DNS on the interface endpoint, or the resolver path from the on-premises side | Resolve the bucket name from both sides and compare the address returned |
| The week's cost rises faster than any previous week | The Transit Gateway, VPN, and interface endpoint are all hourly | Delete them the same day the workshop steps are verified, not at week end |
| Cost grouped by tag shows a large untagged share | Allocation tags apply only from their week 7 activation date | Report the untagged share as a known gap rather than trying to reconstruct it |

### Planned Cleanup

- [ ] Delete every CloudFormation stack and confirm no resource is orphaned
- [ ] Delete the interface endpoint, the gateway endpoint, and the test bucket
- [ ] Delete the VPN connection, the Transit Gateway attachments, and the Transit Gateway
- [ ] Delete both workshop VPCs and the strongSwan instance
- [ ] Remove unused IAM users, access keys, and roles found in the security review
- [ ] Keep the cost budget active and confirm the final month's forecast is near zero
- [ ] Confirm in Cost Explorer that no hourly resource remains billable

### Supplementary Material

* [CloudFormation — Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html): reference for parameters, resources, and outputs.
* [VPC — Gateway Endpoints for S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html): reference for the route-table-based path.
* [AWS PrivateLink — Interface Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html): reference for private DNS and pricing.
* [VPC Endpoint Policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html): reference for restricting access through an endpoint.
* [IAM — Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html): reference for the account review.
