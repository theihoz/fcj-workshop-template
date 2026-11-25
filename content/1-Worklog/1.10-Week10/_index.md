---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

Completed the Migrate to AWS chapter with database migration using AWS Database Migration Service and the Schema Conversion Tool: converting a schema between engines, running a full load followed by change data capture, and validating the migrated data. The week introduced migration where the target engine differs from the source, which is the replatforming case studied in week 9.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Prepared source and target: <br>&emsp; + Deployed the source database and loaded sample data <br>&emsp; + Created the target RDS instance on a different engine <br>&emsp; + Opened network paths and security group rules between both <br>&emsp; + Enabled the logging the source requires for change capture | 23/11/2026 | 23/11/2026 | [Database Migration with DMS and SCT](https://000043.awsfcaj.com/) |
| 2 | Converted the schema: <br>&emsp; + Connected SCT to the source and the target <br>&emsp; + Generated the assessment report and read its complexity ratings <br>&emsp; + Reviewed objects that could not convert automatically <br>&emsp; + Applied the converted schema to the target | 24/11/2026 | 24/11/2026 | [Database Migration with DMS and SCT](https://000043.awsfcaj.com/) |
| 3 | Built the DMS components: <br>&emsp; + Created a replication instance in the right subnet group <br>&emsp; + Created source and target endpoints and tested both connections <br>&emsp; + Wrote table mappings with selection and transformation rules <br>&emsp; + Read the migration type options | 25/11/2026 | 25/11/2026 | [Database Migration with DMS and SCT](https://000043.awsfcaj.com/) |
| 4 | Ran and validated the migration: <br>&emsp; + Started a full load with ongoing replication <br>&emsp; + Watched table statistics through load and CDC phases <br>&emsp; + Wrote to the source and confirmed the change reached the target <br>&emsp; + Enabled data validation and read the mismatch report | 26/11/2026 | 26/11/2026 | [Database Migration with DMS and SCT](https://000043.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Wrote the cutover sequence and its rollback point <br>&emsp; + Summarized what SCT could not convert and why <br>&emsp; + Deleted tasks, endpoints, the replication instance, and both databases <br>&emsp; + Confirmed no replication instance remained billable | 27/11/2026 | 27/11/2026 | [Migrate to AWS](https://cloudjourney.awsfcaj.com/2-migrate/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Source database | Sample schema and data; logging enabled for change data capture | ap-southeast-1 | Instance hours; deleted at week end |
| Amazon RDS (target) | Target instance on a different engine; DB subnet group reachable from the replication instance | ap-southeast-1 | Instance hours and storage; deleted at week end |
| AWS SCT | Connections to source and target; assessment report generated; converted schema applied | Local | The tool is free; no AWS charge |
| AWS DMS | One replication instance; source and target endpoints; one full load plus CDC task with validation | ap-southeast-1 | The replication instance is billed hourly while it exists; the main cost of the week |

### Learning and Practical Outcomes

#### Heterogeneous Migration and the Role of SCT

Learned the division of labour between the two tools: SCT converts schema and code objects when the engines differ, and DMS moves the data. Can explain that a same-engine migration needs DMS only, while a change of engine needs both, because data types, functions, and stored procedures do not transfer unchanged.

Read the assessment report and learned that it rates conversion complexity per object, separating what converts automatically from what needs manual work. Learned that stored procedures and engine-specific functions are the usual manual cases, so the report is what makes a migration estimable before any data moves.

#### DMS Components and Their Order

Learned the component order: a replication instance provides the compute, endpoints describe source and target with credentials and network reachability, and a task joins them with table mappings. Can explain why testing each endpoint connection before creating the task is worth the step: a task that starts against an unreachable endpoint fails after setup rather than during it.

Wrote table mappings using selection rules to choose schemas and tables and transformation rules to rename or exclude objects. Learned that mappings are where a migration is narrowed, and that migrating everything by default carries over objects the target does not need.

#### Full Load and Change Data Capture

Distinguished the migration types: full load copies existing data once, full load with ongoing replication follows the copy with continuous change capture, and CDC-only applies changes to a target already loaded. Learned that ongoing replication is what makes a low-downtime cutover possible, because the target stays current while the source still serves traffic.

Watched table statistics move through the load and CDC phases, then wrote to the source and confirmed the change appeared on the target. Learned that change capture depends on source-side logging being enabled beforehand, and that enabling it after the task starts does not recover the changes already missed.

#### Validation and Cutover

Enabled data validation and read its report, learning that validation compares rows after migration rather than trusting the task status, and that a task reporting success can still carry mismatches from unsupported data types.

Wrote the cutover sequence as an ordered list with a rollback point: stop writes to the source, let replication drain, validate, repoint the application, then keep the source available until the target is confirmed. Can explain why the rollback point must be named before cutover rather than improvised during it.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The source endpoint connection test failed | The replication instance subnet had no route to the source database | Corrected the route and security group, then re-tested the endpoint |
| The task completed the full load but captured no ongoing changes | Source-side logging for change capture was not enabled before the task started | Enabled logging, then re-ran the task from a fresh full load |
| Several tables loaded with zero rows | The selection rule pattern did not match the schema name | Corrected the table mapping pattern and restarted the task |
| Stored procedures were missing on the target | SCT flagged them as manual conversion and they were not applied | Converted them by hand following the assessment report |
| Validation reported mismatches on numeric columns | The target engine used a different precision for the mapped type | Adjusted the column type in the converted schema and reloaded those tables |

### Resource Cleanup

- [x] Stopped and deleted the migration task
- [x] Deleted the source and target endpoints
- [x] Deleted the replication instance and confirmed billing stopped
- [x] Deleted the target RDS instance and the source database
- [x] Removed the local SCT project and its saved credentials
- [x] Confirmed no DMS subnet group or replication instance remained

### Supplementary Material

* [AWS DMS — Migration Types](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html): reference for full load, CDC, and combined tasks.
* [AWS DMS — Table Mapping](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TableMapping.html): reference for selection and transformation rules.
* [AWS DMS — Data Validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html): reference for how rows are compared.
* [AWS SCT — Assessment Reports](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_AssessmentReport.html): reference for conversion complexity ratings.
