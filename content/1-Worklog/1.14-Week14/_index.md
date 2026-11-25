---
title: "Week 14 Worklog"
date: 2026-12-21
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Week 14 Objectives

Opened the Security section with multi-account identity: organising accounts with AWS Organizations and granting human access through IAM Identity Center rather than per-account IAM users. The week replaced the single-account access model used since week 1 with one where identity lives in one place.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Set up the organisation: <br>&emsp; + Created an organisation and read the management account's role <br>&emsp; + Created organisational units for workload and sandbox accounts <br>&emsp; + Invited or created a member account <br>&emsp; + Read how consolidated billing changes cost reporting | 21/12/2026 | 21/12/2026 | [Single Sign-On for the Organization](https://000012.awsfcaj.com/) |
| 2 | Enabled IAM Identity Center: <br>&emsp; + Enabled the service and chose the identity source <br>&emsp; + Created users and groups in the directory <br>&emsp; + Read the access portal URL and the sign-in flow <br>&emsp; + Enabled multi-factor authentication for the users | 22/12/2026 | 22/12/2026 | [Single Sign-On for the Organization](https://000012.awsfcaj.com/) |
| 3 | Assigned access: <br>&emsp; + Created permission sets from managed policies <br>&emsp; + Wrote an inline policy in a permission set for a narrower role <br>&emsp; + Assigned groups to accounts through permission sets <br>&emsp; + Signed in through the portal and switched between accounts | 23/12/2026 | 23/12/2026 | [Single Sign-On for the Organization](https://000012.awsfcaj.com/) |
| 4 | Applied organisation-level guardrails: <br>&emsp; + Read how a service control policy differs from an identity policy <br>&emsp; + Attached a policy denying a Region outside the approved list <br>&emsp; + Confirmed an administrator in a member account was still blocked <br>&emsp; + Read the CloudTrail record of the denied calls | 24/12/2026 | 24/12/2026 | [Single Sign-On for the Organization](https://000012.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared IAM users against Identity Center on rotation, audit, and offboarding <br>&emsp; + Documented the permission sets as a reusable access model <br>&emsp; + Removed test assignments and users <br>&emsp; + Kept the organisation and recorded what remains in place | 25/12/2026 | 25/12/2026 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Organizations | One organisation with all features enabled; two organisational units; one member account | Global | No charge for the service |
| IAM Identity Center | Identity Center directory as the source; three users and two groups; MFA required | ap-southeast-1 | No charge |
| Permission sets | One administrative, one read-only, and one narrow set with an inline policy | ap-southeast-1 | No charge |
| Service control policies | One policy denying actions outside the approved Region list | Global | No charge; requires all features enabled |
| AWS CloudTrail | Organisation trail reviewed for the denied calls | ap-southeast-1 | The first copy of management events is free; S3 storage is billed |

### Learning and Practical Outcomes

#### Organisations and Account Boundaries

Learned that the account is the strongest isolation boundary on AWS, so separating workloads by account separates their blast radius in a way that policies within one account cannot. Organisational units group accounts so a policy can apply to a set rather than to each account individually.

Read how consolidated billing changes cost reporting: usage aggregates across accounts for tiering and reserved capacity, while costs remain attributable per account. Can explain why this makes per-account separation cheaper than it first appears.

#### Identity Center Compared with IAM Users

Learned the difference that matters in practice: an IAM user is a long-lived identity local to one account with long-lived credentials, while Identity Center holds the identity once and issues short-lived credentials for whichever account and role the user selects. Can explain the consequences for offboarding, since disabling one directory user removes access everywhere rather than requiring a sweep of every account.

Created users and groups, required MFA, and signed in through the access portal to switch between accounts. Learned that permission sets are the link between a group and an account, so access is expressed as who, where, and what rather than as a policy attached to a person.

#### Permission Sets and Least Privilege

Built permission sets from managed policies for the broad cases and wrote an inline policy for a narrower role. Learned that a permission set is provisioned into each assigned account as a role, which is why a change to the set propagates to every account it is assigned to.

Can explain why group-based assignment is preferred over per-user assignment: the group states the intent, and adding a person to the group is a reviewable action, while individual assignments accumulate until no one can say who has access to what.

#### Service Control Policies as Guardrails

Learned that a service control policy sets the maximum available permissions for accounts in the organisation and never grants anything, so an action must be allowed by both the identity policy and the service control policy. Confirmed this by attaching a Region deny and watching an administrator in a member account still be blocked.

Read the CloudTrail record of the denied calls and can explain why this is the guardrail's value: the restriction holds even against an account administrator, which no policy inside the account can achieve.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The service control policy option was unavailable | The organisation was created with consolidated billing features only | Enabled all features for the organisation, then attached the policy |
| A user could sign in but saw no accounts in the portal | No permission set was assigned to the user's group | Assigned the group to the account through a permission set |
| An administrator in the member account was denied an action unexpectedly | The Region deny in the service control policy applied to them as well | Confirmed this was the intended behaviour and documented the approved Region list |
| A permission set change did not take effect in one account | The set had not been reprovisioned after the policy edit | Reprovisioned the permission set to the assigned accounts |
| MFA enrolment blocked a test user from signing in | MFA was required before the user had registered a device | Completed device registration during first sign-in |

### Resource Cleanup

- [x] Removed the test account assignments from the permission sets
- [x] Disabled the test users in the Identity Center directory
- [x] Kept the organisation, organisational units, and the Region guardrail in place
- [x] Documented the three permission sets and their intended audiences
- [x] Confirmed the organisation trail was still delivering to its bucket

### Supplementary Material

* [Organizations — All Features](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org_support-all-features.html): reference for what enabling all features unlocks.
* [IAM Identity Center — Permission Sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html): reference for how sets provision into accounts.
* [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html): reference for how maximum permissions are evaluated.
* [IAM — Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html): reference for how allow and deny combine.
