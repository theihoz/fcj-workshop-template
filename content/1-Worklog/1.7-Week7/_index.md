---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

Studied resource organization and command-line operation: running AWS CLI from inside an EC2 instance, grouping resources with tags and Resource Groups, and controlling EC2 access by tag through IAM. The week shifted from creating individual resources to managing a set of resources by attribute.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Ran AWS CLI from an EC2 instance: <br>&emsp; + Installed the CLI on an Ubuntu instance and on a Windows instance <br>&emsp; + Compared an access key profile against an instance profile <br>&emsp; + Attached an IAM role and confirmed the identity with sts get-caller-identity <br>&emsp; + Read how the instance metadata service supplies credentials | 02/11/2026 | 02/11/2026 | [Using AWS CLI on Amazon EC2](https://000011.awsfcaj.com/) |
| 2 | Practised CLI output and filtering: <br>&emsp; + Used the query option to select fields from a response <br>&emsp; + Compared the json, table, and text output formats <br>&emsp; + Filtered instances by tag with the filters option <br>&emsp; + Wrote a short script listing instances and their state | 03/11/2026 | 03/11/2026 | [Using AWS CLI on Amazon EC2](https://000011.awsfcaj.com/) |
| 3 | Applied a tagging scheme: <br>&emsp; + Defined tag keys for environment, owner, and project <br>&emsp; + Tagged existing EC2, EBS, and S3 resources <br>&emsp; + Created a tag-based Resource Group and listed its members <br>&emsp; + Activated cost allocation tags in the Billing console | 04/11/2026 | 04/11/2026 | [Managing Resources with Tags and Resource Groups](https://000027.awsfcaj.com/) |
| 4 | Controlled access by tag: <br>&emsp; + Read the aws:ResourceTag condition key <br>&emsp; + Wrote a policy allowing stop and start only on a matching tag <br>&emsp; + Tested the policy with a permitted and a denied instance <br>&emsp; + Read how aws:RequestTag constrains tags at creation time | 05/11/2026 | 05/11/2026 | [Managing EC2 Access with Tags through IAM](https://000028.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Documented the tagging scheme as a reusable convention <br>&emsp; + Verified every resource from weeks 1 to 7 carried the tags <br>&emsp; + Deleted test instances, policies, and resource groups <br>&emsp; + Checked cost grouped by the new allocation tags | 06/11/2026 | 06/11/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon EC2 | One Ubuntu and one Windows t3.micro instance for CLI practice | ap-southeast-1 | Terminated at the end of the week; the Windows instance carries a licence cost |
| AWS IAM | An instance profile role with read-only EC2 access; a tag-conditioned policy for stop and start | Global | No charge for roles or policies |
| Resource Groups | One tag-based group keyed on Project and Environment | ap-southeast-1 | No charge for the service |
| Tagging | Keys Environment, Owner, and Project applied across EC2, EBS, and S3 | ap-southeast-1 | No charge; cost allocation tags activated in Billing |
| AWS Billing | Three cost allocation tags activated for cost grouping | Global | Tag data appears in reports only from the activation date forward |

### Learning and Practical Outcomes

#### AWS CLI on an EC2 Instance

Learned the difference between authenticating with a long-lived access key stored in a profile and authenticating through an instance profile, where the instance metadata service supplies short-lived credentials that rotate automatically. Can explain why the instance profile is preferred: no key is written to disk, and revoking the role revokes access immediately.

Confirmed the active identity with sts get-caller-identity before running any command that changes state, and learned that this is the fastest way to tell whether the CLI is acting as the expected role. Learned that a credentials file on the instance takes precedence over the instance profile, which is a common reason a role change appears to have no effect.

#### CLI Output and Filtering

Can use the query option to select specific fields from a response and the filters option to narrow results server-side, and understand that filters reduce what the API returns while query reduces what is displayed. Compared the json, table, and text output formats and learned that text output is the form suited to shell scripting.

Wrote a short script listing instances with their state and tags. Learned to read the API field names from the documentation rather than guessing, since the CLI mirrors the API response structure exactly.

#### Tags and Resource Groups

A tag is a key and value attached to a resource, and a consistent tag scheme is what makes a set of resources addressable as a group. Defined keys for environment, owner, and project, and learned that consistency in the key name matters more than the value, because a misspelled key silently excludes a resource from every group and report.

Created a tag-based Resource Group and listed its members, then activated the same keys as cost allocation tags. Learned that cost allocation tags apply only from the activation date forward and do not retroactively label earlier spend, so the scheme must be set up before the cost it is meant to explain.

#### Tag-based Access Control with IAM

Learned the aws:ResourceTag condition key, which evaluates the tag on the resource being acted upon, and aws:RequestTag, which evaluates tags supplied in the request at creation time. Wrote a policy permitting stop and start only on instances carrying a matching Project tag, then tested it against both a permitted and a denied instance.

Can explain the gap this control leaves: if a user may also change tags, they can grant themselves access by retagging, so the policy must also restrict the tagging action itself. Reading the policy against that question is now part of how the lab was checked.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| CLI commands on the instance still used an old identity after the role was attached | A credentials file on the instance took precedence over the instance profile | Removed the local credentials file, then confirmed the identity again |
| The CLI returned no instances despite instances existing | The command ran against a different default Region | Set the Region explicitly and re-ran the command |
| A resource did not appear in the Resource Group | The tag key was spelled differently on that resource | Corrected the tag key, after which the group listed it |
| The tag-conditioned policy denied an action that should have been allowed | The policy condition was case-sensitive and the tag value differed in case | Aligned the tag value with the policy, and recorded case sensitivity as part of the convention |
| Cost grouped by tag showed earlier spend as untagged | Cost allocation tags apply only from their activation date | Accepted the gap and noted that the scheme must precede the spend it explains |

### Resource Cleanup

- [x] Terminated the Ubuntu and Windows CLI practice instances
- [x] Deleted the tag-conditioned IAM policy and the test user attached to it
- [x] Deleted the Resource Group while keeping the tags on live resources
- [x] Kept the three cost allocation tags active for future weeks
- [x] Confirmed no orphaned EBS volumes remained from the terminated instances

### Supplementary Material

* [EC2 — Instance Profiles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html): reference for role-based credentials on an instance.
* [AWS CLI — Controlling Output](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-output-format.html): reference for query and output formats.
* [Tagging Best Practices](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html): reference for tag key conventions.
* [IAM — Tag-based Authorization](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html): reference for aws:ResourceTag and aws:RequestTag.
