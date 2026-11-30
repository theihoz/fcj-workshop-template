---
title: "Week 1 Worklog"
date: 2026-09-23
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

Become familiar with the First Cloud Journey internship, the AWS service categories, and resource management through the AWS Management Console and the AWS CLI. The practical goal is to launch an EC2 instance, connect to it over SSH, and name the components a basic server is made of.

The internship began on a Wednesday, so this first week covers three sessions rather than five.

* Meet the team, read the rules, and settle on a way to record practice.
* Place the main AWS services into the compute, storage, networking, and database categories.
* Create an account, navigate the Console, and configure the AWS CLI locally.
* Launch an EC2 instance, connect over SSH, and attach an EBS volume.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Orientation and the service landscape: <br>&emsp; + Met the FCAJ members and read the internship rules <br>&emsp; + Settled on a format for recording configurations and checks <br>&emsp; + Read cloud computing and the compute, storage, networking, and database categories <br>&emsp; + Identified the role of EC2, S3, VPC, and RDS in one simple application | 23/09/2026 | 23/09/2026 | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 2 | Account, Console, and CLI: <br>&emsp; + Created an AWS account and secured the root user <br>&emsp; + Navigated the Console, the Region selector, and the resource pages <br>&emsp; + Installed the AWS CLI and configured credentials, Region, and output format <br>&emsp; + Confirmed the active identity with sts get-caller-identity | 24/09/2026 | 24/09/2026 | [Create an AWS Account](https://000001.awsfcaj.com/) |
| 3 | Introductory EC2 practice: <br>&emsp; + Read instances, AMIs, instance types, key pairs, and security groups <br>&emsp; + Launched an instance following the guide and connected over SSH <br>&emsp; + Created and attached an EBS volume to the instance <br>&emsp; + Compared the instance details in the Console against the CLI output | 25/09/2026 | 25/09/2026 | [Getting Started with Amazon EC2](https://000004.awsfcaj.com/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS account | Root user secured with MFA; one IAM user created for daily work | Global | No charge |
| AWS CLI | Local profile with credentials, default Region ap-southeast-1, and json output | Local | No charge |
| Amazon EC2 | One t3.micro instance from an Amazon Linux AMI; one key pair; security group allowing SSH from one address | ap-southeast-1 | Within the free tier; terminated at the end of the week |
| Amazon EBS | The 8 GiB root volume plus one additional volume attached and mounted | ap-southeast-1 | Within the free tier; both volumes deleted with the instance |

### Learning and Practical Outcomes

#### The Internship and a Way of Working

Became familiar with the team and the internship rules. Settled on the working method the rest of the worklog follows: choose a workshop from Cloud Journey, read its prerequisites before touching the console, record the configuration as it is made, and record what was checked rather than only the final result.

That last point turned out to matter immediately. The settings that caused a problem later in the week were the ones made without being written down.

#### AWS Service Categories

Can place the services met this week: EC2 provides virtual servers, S3 stores files as objects, VPC organises the network, and RDS provides relational databases. For a simple need — run an application, store a file, keep structured data — can name a suitable category.

Learned that a Region is where resources are deployed, and that the Region selector must be checked when a resource cannot be found in the Console or when a CLI command returns nothing. This is enough to follow an introductory lab and read a simple architecture diagram.

#### Account, Console, and the CLI

Created an account and secured the root user, then created an IAM user for daily work rather than operating as root. Practised finding services, opening a resource page, selecting a Region, and reading a configuration panel. Learned to check the resource state after creating it instead of trusting the completion message.

Installed and configured the AWS CLI and understand what the three pieces of configuration do: the credentials identify who is calling, the default Region decides where the call lands, and the profile lets more than one of those coexist. Confirming the identity with sts get-caller-identity before running anything that changes state became a habit from this week.

Used basic commands to read account information, Regions, instances, and key pairs, and compared instance IDs, states, and addresses against the Console. Current practice is individual commands with the guide open.

#### Introductory EC2 Practice

Can distinguish the four things chosen at launch: the AMI as the operating system template, the instance type as the size, the key pair as the SSH credential, and the security group as the network filter. Know that EBS provides storage attached to the instance and that an Elastic IP is a public IPv4 address allocated separately.

Launched an instance, connected over SSH, and attached an EBS volume. Learned that attaching a volume in the Console does not make it usable: it must also be formatted and mounted by the operating system. When a connection fails, know to check the address, the user name, the key pair, and the SSH rule in the security group.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The SSH connection timed out | The security group had no inbound rule for SSH from the current address | Added an SSH rule scoped to that address rather than to 0.0.0.0/0 |
| SSH rejected the private key file | The key file permissions were too open | Restricted the file permissions, then connected again |
| The attached volume did not appear as a usable disk | The volume was attached but not formatted or mounted | Formatted and mounted it, then confirmed with the disk listing |
| A CLI command returned an empty list despite resources existing | The command ran against a different default Region | Set the Region explicitly and re-ran the command |

### Resource Cleanup

- [x] Terminated the EC2 instance and confirmed both volumes were deleted
- [x] Deleted the key pair created for the lab
- [x] Confirmed no Elastic IP was left allocated
- [x] Kept the IAM user and the local CLI profile for the following weeks

### Supplementary Material

* [AWS CLI — Initial Configuration](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html): reference for profiles, Regions, and authentication methods.
* [Amazon EC2 — Instance Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html): reference for choosing an instance size.
* [Amazon EBS — Making a Volume Available](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html): reference for formatting and mounting an attached volume.
