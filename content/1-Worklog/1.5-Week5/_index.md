---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

Completed the remaining topics of the Explore AWS Services chapter: name resolution with Amazon Route 53 in a hybrid model, static website hosting on Amazon S3, and the browser-based development environment AWS Cloud9. The week extended the VPC, EC2, and S3 work from weeks 1 to 3 by adding DNS resolution and a public access path for content.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Studied Route 53 and prepared the environment: <br>&emsp; + Distinguished public and private hosted zones <br>&emsp; + Read the A, CNAME, and alias record types <br>&emsp; + Created a private hosted zone attached to the VPC <br>&emsp; + Built a second VPC to simulate the on-premises side | 19/10/2026 | 19/10/2026 | [Hybrid DNS with Amazon Route 53](https://000010.awsfcaj.com/) |
| 2 | Configured and tested hybrid resolution: <br>&emsp; + Created Resolver inbound and outbound endpoints <br>&emsp; + Set conditional forwarding rules by domain name <br>&emsp; + Resolved names from both directions with dig and nslookup <br>&emsp; + Read the query logging configuration | 20/10/2026 | 20/10/2026 | [Hybrid DNS with Amazon Route 53](https://000010.awsfcaj.com/) |
| 3 | Hosted a static website on S3: <br>&emsp; + Enabled static website hosting with index and error documents <br>&emsp; + Granted public read access through a bucket policy <br>&emsp; + Tested the website endpoint in a browser <br>&emsp; + Compared the website endpoint with the REST endpoint | 21/10/2026 | 21/10/2026 | [Hosting a Static Website with Amazon S3](https://000057.awsfcaj.com/) |
| 4 | Worked in the Cloud9 environment: <br>&emsp; + Created an environment and inspected the backing EC2 instance <br>&emsp; + Used the terminal, editor, and preview features <br>&emsp; + Ran AWS CLI commands inside the environment <br>&emsp; + Checked the automatic stop setting for idle instances | 22/10/2026 | 22/10/2026 | [Cloud IDE with AWS Cloud9](https://000049.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Recorded the configuration and checks for each lab <br>&emsp; + Explained the three services as one content delivery flow <br>&emsp; + Deleted resources following the guides <br>&emsp; + Inspected remaining hosted zones, buckets, and instances | 23/10/2026 | 23/10/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Route 53 | One private hosted zone associated with the main VPC; A and CNAME records for internal names | Global | Hosted zone and queries are billed; deleted after the lab |
| Route 53 Resolver | Inbound and outbound endpoints across two subnets; conditional forwarding rule by domain | ap-southeast-1 | Billed per endpoint network interface per hour; the main cost item of the week |
| Amazon VPC | Second VPC simulating on-premises; peering connection and security group rules opening UDP/TCP 53 | ap-southeast-1 | No charge for peering traffic within one Region |
| Amazon S3 | Static website hosting enabled; index.html and error.html; public read bucket policy | ap-southeast-1 | Storage and request volume stayed within the free tier |
| AWS Cloud9 | Environment on a t3.micro instance; automatic stop after 30 minutes idle | ap-southeast-1 | The backing EC2 instance and EBS volume are billed; stopped when not in use |

### Learning and Practical Outcomes

#### Amazon Route 53 and Hybrid DNS

Learned the difference between a public hosted zone, which answers queries from the internet, and a private hosted zone, which answers only for the VPCs associated with it. Can read an A record pointing at an address, a CNAME pointing at another name, and an alias record pointing at an AWS resource, and explain why an alias is used at the zone apex where a CNAME is not permitted.

Created a private hosted zone, associated it with the VPC, and confirmed resolution from an EC2 instance inside that VPC. Learned that a name in a private zone does not resolve from outside the associated VPCs, and that this is expected behaviour rather than a misconfiguration.

Configured Route 53 Resolver endpoints for two-way resolution: an outbound endpoint forwarding queries for the simulated on-premises domain, and an inbound endpoint receiving queries for the AWS-side domain. The forwarding rule selects its destination by domain name, and the security group attached to the endpoint must allow DNS traffic on port 53 over both UDP and TCP.

Can now trace a resolution path in order: which resolver received the query, which rule matched, where it was forwarded, and which zone held the record. That ordering is what made the failed lookups in this lab diagnosable.

#### Static Website Hosting on Amazon S3

Static website hosting turns a bucket into a server for fixed files, with an index document for directory paths and an error document for failed requests. The feature serves HTTP only and provides no HTTPS by itself, which is the reason CloudFront was placed in front of the bucket in week 2.

Enabled hosting, uploaded content, and granted public read through a bucket policy. Learned that Block Public Access must be adjusted before a public bucket policy takes effect, and that object ACLs and the bucket policy are two separate mechanisms, either of which can deny a request on its own.

Can distinguish the website endpoint, which applies the index and error documents, from the REST endpoint, which returns an XML listing or error instead. Reading the endpoint form in the URL is enough to tell which path a request took.

#### AWS Cloud9

A Cloud9 environment is an IDE in the browser backed by an EC2 instance, so the instance type, EBS volume, and running time all carry cost. Checked the automatic stop setting so that an idle environment stops billing instead of running unattended.

Used the terminal, editor, and preview features, and ran AWS CLI commands inside the environment. The environment supplies its own short-lived credentials through AWS managed temporary credentials, which is why CLI commands worked without an access key being configured, while the permissions of the calling identity still bounded what those commands could do.

#### Connecting the Week's Services

Can describe one flow end to end: content stored in an S3 bucket with hosting enabled, a Route 53 record pointing a readable name at that content, and a Cloud9 environment used to edit and publish it. Know which service owns which part of the path, and which component to inspect first when a name resolves but the page does not load.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| A name in the private hosted zone did not resolve from the EC2 instance | The hosted zone was not associated with the VPC the instance ran in | Added the VPC association on the hosted zone, then retried the lookup |
| dig against the simulated on-premises domain timed out | The outbound endpoint security group did not allow port 53 | Added UDP and TCP 53 rules, after which the forwarding rule took effect |
| The S3 website endpoint returned AccessDenied in the browser | Block Public Access was still enabled, so the bucket policy had no effect | Disabled the relevant Block Public Access setting, then reloaded |
| The S3 URL returned an XML error instead of index.html | The REST endpoint was used rather than the website endpoint | Switched to the website endpoint form, which applies the index document |
| The Cloud9 environment was slow to open after a break | The backing EC2 instance had stopped automatically and had to start again | Waited for the instance to reach the running state instead of recreating the environment |

### Resource Cleanup

- [x] Deleted the Route 53 Resolver inbound and outbound endpoints
- [x] Deleted the forwarding rules and their VPC associations
- [x] Deleted the private hosted zone and its records
- [x] Deleted the VPC peering connection and the simulated on-premises VPC
- [x] Emptied and deleted the static website bucket
- [x] Deleted the Cloud9 environment and confirmed the EC2 instance and EBS volume were removed
- [x] Checked the Billing console for remaining chargeable resources

### Supplementary Material

* [Route 53 — Working with Hosted Zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html): reference for public and private zones.
* [Route 53 Resolver — Managing Rules](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing.html): reference for inbound and outbound endpoints.
* [Amazon S3 — Website Endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html): reference for the difference between website and REST endpoints.
* [AWS Cloud9 — Environment Settings](https://docs.aws.amazon.com/cloud9/latest/user-guide/settings-env.html): reference for the automatic stop setting.
