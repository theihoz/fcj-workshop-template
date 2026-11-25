---
title: "Week 18 Worklog"
date: 2027-01-18
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Week 18 Objectives

Opened the Reliability section with AWS Backup: building a backup plan across services, running restores, and reading recovery objectives against what the plan actually delivers. The week tested the recovery path that weeks 8 and 13 identified as missing.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built the first backup plan: <br>&emsp; + Created a backup vault and read its access policy <br>&emsp; + Created a plan with a schedule, backup window, and lifecycle <br>&emsp; + Assigned resources by tag rather than by identifier <br>&emsp; + Ran an on-demand backup and read the job detail | 18/01/2027 | 18/01/2027 | [System Backup Plan with AWS Backup](https://000013.awsfcaj.com/) |
| 2 | Covered multiple services: <br>&emsp; + Added EBS volumes, an RDS instance, and an EFS file system to the plan <br>&emsp; + Read which services support continuous backup <br>&emsp; + Read how the service role grants backup and restore permissions <br>&emsp; + Confirmed each resource type produced a recovery point | 19/01/2027 | 19/01/2027 | [System Backup Plan with AWS Backup](https://000013.awsfcaj.com/) |
| 3 | Tested restores: <br>&emsp; + Restored an EBS volume and attached it to an instance <br>&emsp; + Restored the database to a new instance and verified the data <br>&emsp; + Performed a point-in-time restore and read the recovery window <br>&emsp; + Measured how long each restore took | 20/01/2027 | 20/01/2027 | [System Backup Plan with AWS Backup](https://000013.awsfcaj.com/) |
| 4 | Hardened and reported: <br>&emsp; + Copied a recovery point to a vault in another Region <br>&emsp; + Enabled vault lock in governance mode and read its effect <br>&emsp; + Read the backup audit report for unprotected resources <br>&emsp; + Added a notification on failed backup jobs | 21/01/2027 | 21/01/2027 | [System Backup Plan with AWS Backup](https://000013.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Wrote the measured recovery time against the stated objective <br>&emsp; + Listed resources the plan did not cover <br>&emsp; + Deleted recovery points and restored resources <br>&emsp; + Kept the plan documented for the proposal | 22/01/2027 | 22/01/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Backup | One plan with a daily schedule, 7 day retention, and tag-based assignment | ap-southeast-1 | Billed by stored backup volume and by restore volume |
| Backup vault | Primary vault plus a copy destination vault in a second Region | ap-southeast-1 and ap-northeast-1 | Cross-Region copy adds transfer and duplicate storage cost |
| Vault lock | Governance mode enabled on the primary vault | ap-southeast-1 | No charge for the lock itself |
| Amazon RDS | One instance backed up, restored to a new instance, then deleted | ap-southeast-1 | The restored instance was billed until deleted |
| Amazon EFS | One file system included in the plan and restored to a new path | ap-southeast-1 | Storage billed per GB; removed at week end |

### Learning and Practical Outcomes

#### Backup Plans and Tag-based Assignment

Learned that a plan combines a schedule, a backup window, a retention lifecycle, and a resource assignment, and that assigning by tag rather than by identifier is what keeps coverage correct as resources are replaced. Can explain why this matters after the Auto Scaling work in week 8: an instance created by a group has no identifier known in advance, so only tag-based assignment covers it.

Read the vault access policy and learned that the vault is the security boundary around recovery points, which is why a separate vault with its own policy is the standard way to keep backups from being deleted by whoever can delete the source.

#### Cross-service Coverage and the Service Role

Added volumes, a database, and a file system to one plan, learning that AWS Backup centralises what would otherwise be per-service snapshot schedules. Read which services support continuous backup and point-in-time restore, and understand that snapshot-based backup gives discrete recovery points while continuous backup gives a window.

Read the service role and learned it needs both backup and restore permissions, which are separate, so a plan that backs up successfully can still fail to restore if the role was scoped to backup alone.

#### Restore Testing and Recovery Objectives

Restored a volume, a database, and a point-in-time copy, and measured how long each took. Learned the distinction the measurements make concrete: the recovery point objective is how much data loss is acceptable, set by backup frequency, while the recovery time objective is how long recovery may take, which only a restore test can establish.

Can state the week's main conclusion: a backup that has never been restored is an assumption rather than a capability, and the restore duration measured here is the number that belongs in a recovery plan, not the backup schedule.

#### Vault Lock, Cross-Region Copy, and Audit

Copied a recovery point to a second Region and can explain what this protects against that a local backup does not, namely the loss or compromise of the primary Region or vault.

Enabled vault lock in governance mode and read its effect: retention cannot be shortened and recovery points cannot be deleted early by users without the specific permission, while compliance mode removes that exception entirely and cannot be reversed. Read the audit report listing unprotected resources, which is what makes a gap in coverage visible rather than assumed.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| A resource was not backed up despite the plan running | The resource did not carry the tag used in the assignment | Added the tag, after which the next run covered it |
| A restore job failed with a permissions error | The service role had backup permissions but not restore permissions | Added the restore policy to the service role |
| Point-in-time restore was unavailable for one resource | That resource type supports snapshot backup only | Used the nearest snapshot recovery point instead |
| Deleting a recovery point was refused | Vault lock in governance mode enforced the retention period | Confirmed this was the intended protection and waited for expiry |
| Cross-Region copy cost more than expected | The copy duplicates storage and adds transfer charges | Limited cross-Region copies to the database recovery points only |

### Resource Cleanup

- [x] Deleted the instances and volumes created by restore tests
- [x] Deleted the restored database instance
- [x] Removed the restored EFS data and the test file system
- [x] Deleted recovery points that were outside the lock retention period
- [x] Recorded the measured restore durations for the recovery plan
- [x] Kept the backup plan documented without leaving resources assigned

### Supplementary Material

* [AWS Backup — Backup Plans](https://docs.aws.amazon.com/aws-backup/latest/devguide/about-backup-plans.html): reference for schedules, lifecycle, and assignment.
* [AWS Backup — Service Role](https://docs.aws.amazon.com/aws-backup/latest/devguide/iam-service-roles.html): reference for backup and restore permissions.
* [AWS Backup — Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html): reference for governance and compliance modes.
* [AWS Backup — Point-in-Time Recovery](https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery.html): reference for continuous backup support.
