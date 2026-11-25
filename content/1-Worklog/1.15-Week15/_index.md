---
title: "Week 15 Worklog"
date: 2026-12-28
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

### Week 15 Objectives

Studied delegated permission control: limiting what a user may grant with IAM permission boundaries, and restricting role passing and assumption with policy conditions. The week moved from granting permissions to constraining how permissions may be granted by others.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Studied the permission boundary concept: <br>&emsp; + Read how an identity policy and a boundary intersect <br>&emsp; + Wrote a boundary policy limiting services and Region <br>&emsp; + Attached it to a test user and confirmed actions outside it were denied <br>&emsp; + Compared a boundary against a service control policy | 28/12/2026 | 28/12/2026 | [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 2 | Delegated user creation safely: <br>&emsp; + Granted a delegated administrator permission to create users and roles <br>&emsp; + Required that every identity they create carries the boundary <br>&emsp; + Tested creating an identity without the boundary and confirmed the denial <br>&emsp; + Confirmed the created identity could not exceed the boundary | 29/12/2026 | 29/12/2026 | [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 3 | Studied role passing: <br>&emsp; + Read why PassRole exists and what it protects against <br>&emsp; + Wrote a policy allowing PassRole only for specific roles <br>&emsp; + Attempted to pass a higher-privileged role and confirmed the denial <br>&emsp; + Read the iam:PassedToService condition key | 30/12/2026 | 30/12/2026 | [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/) |
| 4 | Constrained role assumption: <br>&emsp; + Read the trust policy as the other half of role access <br>&emsp; + Added conditions requiring MFA and a source identity <br>&emsp; + Added an external identifier condition for a third-party pattern <br>&emsp; + Read CloudTrail records for the assume role calls | 31/12/2026 | 31/12/2026 | [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Drew the privilege escalation paths the week's controls close <br>&emsp; + Used the policy simulator to confirm the intended denials <br>&emsp; + Deleted test users, roles, and boundary policies <br>&emsp; + Documented the delegation pattern for reuse | 01/01/2027 | 01/01/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS IAM | One boundary policy limiting services and Region; one delegated administrator policy requiring it | Global | No charge |
| IAM roles | Two roles of differing privilege for the PassRole test; trust policies with MFA and source identity conditions | Global | No charge |
| IAM policy simulator | Used to verify each intended allow and deny before testing live | Global | No charge |
| AWS CloudTrail | Assume role and denied calls reviewed in the event history | ap-southeast-1 | Event history for the last 90 days is free |

### Learning and Practical Outcomes

#### How a Permission Boundary Works

Learned that a permission boundary does not grant anything: the effective permissions of an identity are the intersection of its identity policies and its boundary, so an action must be allowed by both. Can explain why attaching an administrative policy to a user with a narrow boundary still leaves them narrow.

Compared the boundary with a service control policy and placed each correctly: the service control policy applies to an entire account from the organisation above it, while the boundary applies to one identity within an account. Both set a ceiling and neither grants, which is why they are read together when diagnosing an unexpected denial.

#### Safe Delegation of Identity Creation

Granted a delegated administrator the ability to create users and roles, with the condition that every identity they create must carry the boundary. Learned that this condition is what makes the delegation safe: without it, a user who may create identities can create one with more privilege than themselves and assume it.

Tested the control from both sides, confirming that creating an identity without the boundary was denied and that an identity created with it could not exceed it. Can state the general shape of the problem this solves: any permission to modify permissions is a potential escalation path unless it is constrained.

#### PassRole and What It Protects

Learned why PassRole is a separate permission: launching a service with a role attached hands that role's permissions to the service, so without PassRole control, a user who may launch an instance could attach an administrative role and use the instance to act as administrator.

Wrote a policy allowing PassRole only for named roles and confirmed that passing a higher-privileged role was denied. Read the iam:PassedToService condition key and understand it restricts which service a role may be passed to, so a role intended for one service cannot be handed to another.

#### Trust Policies and Assumption Conditions

Learned that role access has two halves: the identity's permission to call assume role, and the role's trust policy naming who may assume it. Can explain why both must be checked when an assume role call fails, since a permissive trust policy with no caller permission fails just as a permitted caller with a narrow trust policy does.

Added conditions requiring MFA and a source identity, and read how an external identifier is used in the third-party access pattern. Read the CloudTrail records and learned that the source identity is what makes a role session attributable to an individual rather than only to the role.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| A user with an administrative policy was denied most actions | The permission boundary intersected the policy and narrowed it | Confirmed this was the intended effect and adjusted the boundary deliberately |
| The delegated administrator could not create any user | The policy required the boundary but the user did not have permission to attach it | Added permission to attach that specific boundary policy |
| Launching an instance with a role failed with an access error | The user had no PassRole permission for that role | Added PassRole scoped to the approved role only |
| An assume role call failed despite the caller having permission | The role's trust policy did not name the caller as a principal | Added the principal to the trust policy |
| The MFA condition blocked a session that had used MFA to sign in | The session was obtained before MFA and did not carry the context key | Re-authenticated so the session carried the MFA condition key |

### Resource Cleanup

- [x] Deleted the test users created under the boundary
- [x] Deleted the two roles used for the PassRole comparison
- [x] Deleted the boundary and delegated administrator policies
- [x] Removed the external identifier test role and its trust policy
- [x] Recorded the delegation pattern and the policy snippets in the repository

### Supplementary Material

* [IAM — Permission Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html): reference for how boundaries intersect with policies.
* [IAM — Granting PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html): reference for what PassRole protects.
* [IAM — Role Trust Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html): reference for the two halves of role access.
* [IAM — Global Condition Keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html): reference for MFA, source identity, and external identifier conditions.
