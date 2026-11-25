---
title: "Week 22 Worklog"
date: 2027-02-15
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

### Week 22 Objectives

Closed the Performance section with file storage: extending on-premises capacity through AWS Storage Gateway in file mode, and providing a Windows file share with Amazon FSx. The week covered the storage shapes that block storage and object storage do not serve.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Deployed the file gateway: <br>&emsp; + Compared the gateway types and chose file mode <br>&emsp; + Deployed the gateway appliance and allocated its cache disk <br>&emsp; + Activated the gateway and associated it with the account <br>&emsp; + Read the role it needs to write to S3 | 15/02/2027 | 15/02/2027 | [Unlimited Storage with File Storage Gateway](https://000024.awsfcaj.com/) |
| 2 | Used the file share: <br>&emsp; + Created an NFS file share backed by an S3 bucket <br>&emsp; + Mounted the share from a client and wrote files <br>&emsp; + Confirmed each file appeared as an S3 object <br>&emsp; + Read how cache size affects read performance | 16/02/2027 | 16/02/2027 | [Unlimited Storage with File Storage Gateway](https://000024.awsfcaj.com/) |
| 3 | Explored lifecycle and limits: <br>&emsp; + Applied an S3 lifecycle rule to objects written through the share <br>&emsp; + Read what happens when a transitioned object is read back <br>&emsp; + Refreshed the cache after changing the bucket directly <br>&emsp; + Read the consistency caveats of writing to the bucket outside the gateway | 17/02/2027 | 17/02/2027 | [Unlimited Storage with File Storage Gateway](https://000024.awsfcaj.com/) |
| 4 | Built a Windows file share with FSx: <br>&emsp; + Created a file system and chose the deployment type <br>&emsp; + Joined it to a directory and read the authentication path <br>&emsp; + Mapped the share from a Windows instance and tested permissions <br>&emsp; + Read backup, throughput capacity, and multi-AZ options | 18/02/2027 | 18/02/2027 | [Universal Repository for Windows using FSx](https://000025.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Built a decision table across S3, EBS, EFS, FSx, and the gateway <br>&emsp; + Recorded which workload fits each option and why <br>&emsp; + Deleted the file system, gateway, shares, and bucket contents <br>&emsp; + Confirmed the gateway appliance and cache disk were released | 19/02/2027 | 19/02/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS Storage Gateway | File gateway with a cache disk; one NFS file share backed by a bucket | ap-southeast-1 | Billed per gateway plus data written to S3 |
| Amazon S3 | Bucket behind the file share, with a lifecycle rule transitioning older objects | ap-southeast-1 | Storage by class; retrieval from archive classes is billed separately |
| Amazon FSx for Windows File Server | Single-AZ deployment; directory joined; throughput capacity at the smallest option | ap-southeast-1 | Billed per GB of storage and per unit of throughput capacity; the main cost of the week |
| Amazon EC2 | One Linux client for the NFS mount and one Windows client for the SMB mapping | ap-southeast-1 | Instance hours; terminated at week end |

### Learning and Practical Outcomes

#### File Gateway and the Object Mapping

Learned that a file gateway presents a file interface locally while storing each file as an object in S3, so the same data is reachable as a file by the client and as an object by other AWS services. Can explain why this is the hybrid case it serves: an application that must speak NFS or SMB can keep doing so while its data lands in object storage.

Learned that the cache disk holds recently used data locally, so read performance depends on whether the request is served from cache or fetched from S3. Can explain why cache sizing is the main performance decision for this gateway type.

#### Lifecycle Interaction and Cache Consistency

Applied a lifecycle rule and learned the consequence for the file interface: an object transitioned to an archive class is no longer immediately readable, so a file that appears in the directory listing can fail or take a long time to open. Can state the rule this implies: lifecycle policies on a gateway bucket must match how the files are actually accessed.

Wrote to the bucket directly and learned that the gateway does not see the change until the cache is refreshed, so the file interface and the bucket can disagree. Can explain why writing through a single path is the correct practice, with direct bucket writes treated as an exception requiring a refresh.

#### FSx for Windows File Server

Learned that FSx provides a managed SMB file system with Windows semantics, including NTFS permissions and directory-based authentication, which is what distinguishes it from EFS and from an S3-backed share. Joined it to a directory and tested permissions from a Windows client.

Read the deployment options and learned that throughput capacity is provisioned rather than scaled automatically, so it is a sizing decision with a cost consequence, and that multi-AZ provides a standby in a second zone in the manner of the week 8 database.

#### Choosing Between Storage Services

Built a decision table and can place each service by access pattern rather than by capacity: S3 for objects accessed by applications, EBS for a single instance's block device, EFS for a shared POSIX file system across Linux instances, FSx for Windows file semantics, and the file gateway for on-premises clients needing object storage behind a file interface.

Can state the cost ordering learned from the week's charges: object storage is the cheapest per gigabyte, file systems cost more for the shared semantics they provide, and provisioned throughput adds cost independent of how much data is stored.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| Gateway activation failed | The appliance could not reach the activation endpoint from its network | Corrected the outbound network path, then activated successfully |
| Files written to the share did not appear as objects | The gateway role lacked write permission to the bucket | Corrected the role policy, after which objects appeared |
| A file listed in the directory failed to open | The object had transitioned to an archive storage class | Restored the object and narrowed the lifecycle rule |
| Objects added directly to the bucket were not visible on the share | The gateway cache had not been refreshed | Ran a cache refresh and recorded direct writes as an exception |
| Permissions on the FSx share did not behave as expected | The file system had not been joined to the directory correctly | Rejoined the file system and re-tested with a directory user |

### Resource Cleanup

- [x] Deleted the NFS file share and the file gateway
- [x] Released the cache disk and removed the gateway appliance
- [x] Deleted the FSx file system without retaining a final backup
- [x] Terminated the Linux and Windows client instances
- [x] Emptied and deleted the bucket behind the file share
- [x] Confirmed no provisioned throughput charges remained

### Supplementary Material

* [Storage Gateway — File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html): reference for the file-to-object mapping.
* [Storage Gateway — Refreshing the Cache](https://docs.aws.amazon.com/filegateway/latest/files3/refresh-cache.html): reference for direct bucket writes.
* [FSx for Windows — Deployment Options](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html): reference for single-AZ and multi-AZ.
* [Choosing an AWS Storage Service](https://docs.aws.amazon.com/decision-guides/latest/storage-on-aws-how-to-choose/choosing-aws-storage-service.html): reference for access-pattern selection.
