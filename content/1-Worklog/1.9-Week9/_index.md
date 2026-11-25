---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

Started the Migrate to AWS chapter with server migration using AWS VM Import/Export: exporting a virtual machine image, staging it in Amazon S3, importing it as an AMI, and launching an instance from the result. The week introduced migration as a process with prerequisites and validation steps rather than a single action.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Studied migration strategy and prerequisites: <br>&emsp; + Read the rehost, replatform, and refactor approaches <br>&emsp; + Listed the supported image formats and operating systems <br>&emsp; + Read the restrictions that block an import <br>&emsp; + Planned which workload suits VM Import/Export | 16/11/2026 | 16/11/2026 | [Migrate Virtual Servers with VM Import/Export](https://000014.awsfcaj.com/) |
| 2 | Prepared the source and permissions: <br>&emsp; + Exported the source machine to a supported disk image <br>&emsp; + Created an S3 bucket and uploaded the image <br>&emsp; + Created the vmimport service role and its trust policy <br>&emsp; + Granted the role read access to the bucket and write access for snapshots | 17/11/2026 | 17/11/2026 | [Migrate Virtual Servers with VM Import/Export](https://000014.awsfcaj.com/) |
| 3 | Ran the import: <br>&emsp; + Started the import task with the CLI and a container JSON file <br>&emsp; + Tracked the task through its conversion stages <br>&emsp; + Read the resulting snapshot and AMI identifiers <br>&emsp; + Inspected the AMI block device mapping | 18/11/2026 | 18/11/2026 | [Migrate Virtual Servers with VM Import/Export](https://000014.awsfcaj.com/) |
| 4 | Validated the migrated server: <br>&emsp; + Launched an instance from the imported AMI <br>&emsp; + Connected and verified the operating system, services, and data <br>&emsp; + Compared the drivers and network configuration against the source <br>&emsp; + Recorded what required manual correction after import | 19/11/2026 | 19/11/2026 | [Migrate Virtual Servers with VM Import/Export](https://000014.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Wrote the migration as an ordered runbook with checks <br>&emsp; + Listed what the method cannot migrate <br>&emsp; + Deleted the AMI, snapshots, and staging bucket <br>&emsp; + Confirmed no snapshot remained billable | 20/11/2026 | 20/11/2026 | [Migrate to AWS](https://cloudjourney.awsfcaj.com/2-migrate/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon S3 | One staging bucket holding the exported disk image; default encryption enabled | ap-southeast-1 | Storage billed by image size; bucket emptied after import |
| AWS IAM | The vmimport role with a trust policy for the VM Import service and a bucket read policy | Global | No charge |
| VM Import/Export | One import-image task from a VMDK file; conversion monitored through to completion | ap-southeast-1 | The task itself is free; the snapshots it creates are billed |
| Amazon EC2 | One EBS snapshot and AMI produced by the import; one t3.medium validation instance | ap-southeast-1 | Snapshots are billed until deleted; the instance was terminated after validation |

### Learning and Practical Outcomes

#### Migration Strategies

Learned to distinguish rehosting, which moves a machine as it is, from replatforming, which changes a component such as the database engine, and refactoring, which rewrites the application for cloud services. Can explain that VM Import/Export serves the rehosting case and does not reduce the work that replatforming or refactoring would require later.

Understand the trade-off this makes: rehosting is the fastest route and preserves the existing configuration, but it also carries forward the operating system version, installed agents, and any configuration drift the source machine accumulated.

#### Prerequisites and the Service Role

Learned that the import depends on a specific service role named vmimport, with a trust policy naming the VM Import service as principal and a permissions policy granting read access to the staging bucket and permission to create snapshots. Can explain why the role is the usual point of failure: the task runs as the service, not as the calling user, so the caller's own permissions are not enough.

Read the supported formats and the restrictions that block an import, and learned to check these before exporting rather than after, because an unsupported source is discovered only when the task fails partway through conversion.

#### Running and Tracking the Import

Started the task with the CLI using a container JSON file describing the image location and format, then tracked it through its stages. Learned that the task runs asynchronously over a long period, that progress must be polled by task identifier, and that a failure message names the stage it failed in, which is what makes the cause findable.

Inspected the resulting snapshot and AMI and read the block device mapping to confirm the disk was attached as expected. Learned that the import produces a snapshot first and registers the AMI from it, which is why both must be deleted at cleanup.

#### Validating a Migrated Server

Launched an instance from the imported AMI and verified the operating system, running services, and data. Learned that an import that completes successfully is not the same as a working server: network configuration pinned to the source environment, missing drivers, and hardcoded addresses are the usual corrections needed afterwards.

Can state what the method does not carry over: external dependencies the machine relied on, the identity it used on the source network, and anything held outside the imported disk. Recording these as part of the runbook is what turns a successful lab into a repeatable procedure.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The import task failed immediately with a permissions error | The vmimport role trust policy did not name the VM Import service as principal | Corrected the trust policy, then started a new task |
| The import failed partway through conversion | The exported image used an unsupported disk format | Re-exported the source in a supported format and retried |
| The task appeared stuck with no progress change | Conversion runs asynchronously and progress updates are infrequent | Polled the task by identifier at intervals instead of restarting it |
| The instance launched from the AMI had no network connectivity | The source network configuration was pinned to the original environment | Corrected the interface configuration after first boot |
| Snapshot charges continued after the AMI was deregistered | Deregistering an AMI does not delete the underlying snapshot | Deleted the snapshot explicitly and confirmed in the console |

### Resource Cleanup

- [x] Terminated the validation instance launched from the imported AMI
- [x] Deregistered the imported AMI
- [x] Deleted the snapshots the import task created
- [x] Emptied and deleted the staging S3 bucket
- [x] Kept the vmimport role for reuse and recorded its policy contents
- [x] Confirmed no snapshot or AMI remained in the console

### Supplementary Material

* [VM Import/Export — Required Permissions](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html): reference for the vmimport role and trust policy.
* [VM Import/Export — Importing an Image](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html): reference for the container JSON and task tracking.
* [AWS Migration Strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html): reference for rehost, replatform, and refactor.
* [EC2 — Deleting Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-snapshot.html): reference for why deregistering an AMI leaves the snapshot.
