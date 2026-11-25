---
title: "Week 25 Worklog"
date: 2027-03-08
weight: 25
chapter: false
pre: " <b> 1.25. </b> "
---

### Week 25 Objectives

Worked through the Data and Analytics chapter: building a data lake on S3, cataloguing it with AWS Glue, querying it with Amazon Athena, and presenting the results in Amazon QuickSight. The week turned the storage used in earlier weeks into something queryable without moving the data into a database.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Laid out the data lake: <br>&emsp; + Created raw, processed, and curated prefixes in one bucket <br>&emsp; + Loaded a sample dataset into the raw zone <br>&emsp; + Chose a partition layout by date <br>&emsp; + Read the zone model and why raw data is kept unchanged | 08/03/2027 | 08/03/2027 | [Building a Data Lake on AWS](https://000035.awsfcaj.com/) |
| 2 | Catalogued and transformed: <br>&emsp; + Ran a Glue crawler and read the inferred table schema <br>&emsp; + Corrected a wrongly inferred column type <br>&emsp; + Wrote a Glue job converting CSV to Parquet in the processed zone <br>&emsp; + Compared file size and scan volume before and after | 09/03/2027 | 09/03/2027 | [Building a Data Lake with Your Data](https://000070.awsfcaj.com/) |
| 3 | Queried with Athena: <br>&emsp; + Set the query result location and ran the first queries <br>&emsp; + Compared a query against CSV with the same query against Parquet <br>&emsp; + Added partitions and confirmed partition pruning in the scan statistics <br>&emsp; + Created a view for the curated zone | 10/03/2027 | 10/03/2027 | [Data Analytics Services on AWS](https://000072.awsfcaj.com/) |
| 4 | Built a dashboard: <br>&emsp; + Connected QuickSight to Athena and imported a dataset <br>&emsp; + Built charts answering three stated questions <br>&emsp; + Compared direct query against the in-memory store <br>&emsp; + Read dataset permissions and row-level security | 11/03/2027 | 11/03/2027 | [Get Started with Amazon QuickSight](https://000073.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Recorded the cost difference between the CSV and Parquet queries <br>&emsp; + Documented the layout as a reusable convention <br>&emsp; + Deleted the QuickSight dataset, Glue jobs, and crawlers <br>&emsp; + Emptied the query result location and the lake bucket | 12/03/2027 | 12/03/2027 | [Data and Analytics](https://cloudjourney.awsfcaj.com/6-dataandanalytic/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon S3 | One bucket with raw, processed, and curated prefixes; date partitioning; Parquet in processed | ap-southeast-1 | Storage by class; Parquet reduced stored volume substantially |
| AWS Glue | One crawler with a schedule disabled after the first run; one ETL job converting to Parquet | ap-southeast-1 | Crawler and job billed per data processing unit hour |
| Amazon Athena | Workgroup with a result location and a per-query data scan limit | ap-southeast-1 | Billed per terabyte scanned; the scan limit prevents a runaway query |
| Amazon QuickSight | One author user; one dataset on Athena; one dashboard with three charts | ap-southeast-1 | Billed per user per month; cancelled at week end |
| AWS Glue Data Catalog | One database with tables for the raw and processed zones | ap-southeast-1 | Free below the stored object threshold |

### Learning and Practical Outcomes

#### Data Lake Layout and Zones

Learned the zone model: raw holds data exactly as received so it can be reprocessed, processed holds the converted and cleaned form, and curated holds what consumers query. Can explain why raw is never modified, since a transformation error is recoverable only if the original remains.

Chose a date partition layout and learned that the layout is what makes queries cheap: a query filtering on the partition column reads only the matching prefixes, while the same query against an unpartitioned layout reads everything.

#### Cataloguing and the Cost of File Format

Ran a crawler and learned that the catalogue is metadata over files, so the table is a description of data in place rather than a copy of it, which is the central difference from loading into a database. Corrected a wrongly inferred column type and learned that inference is a starting point requiring review, since a numeric column read as text silently breaks aggregation.

Converted CSV to Parquet and measured the result: the columnar format stores each column separately with compression, so a query reading a few columns scans a fraction of the data. Can state the consequence in cost terms directly, since Athena bills per byte scanned, so the format choice changes the price of every future query.

#### Querying with Athena

Set the result location and learned that every query writes its output back to S3, so that location accumulates files and needs a lifecycle rule. Compared the same query against CSV and Parquet and read the scan statistics, confirming the difference rather than assuming it.

Added partitions and confirmed pruning in the statistics, learning that a partition only helps when the query filters on the partition column, so the layout must match the expected queries. Created a view and understand it as a stored query rather than stored data.

#### Visualisation and Access Control

Connected QuickSight to Athena and built charts for three stated questions, learning to decide the question before the chart so the visual answers something rather than displaying everything available.

Compared direct query, which reads through Athena on every refresh, against the in-memory store, which loads a copy for faster interaction at the cost of freshness. Read row-level security and can explain why it belongs at the dataset rather than in the chart, since restricting a visual leaves the underlying data reachable.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The crawler created one table per file rather than one per dataset | The files sat directly under the bucket root rather than in a common prefix | Reorganised the files under a single prefix and re-ran the crawler |
| Aggregation on a numeric column failed | The crawler had inferred the column as a string | Corrected the column type in the catalogue table |
| The first Athena query was refused | No query result location was configured for the workgroup | Set the result location, then re-ran the query |
| A partitioned query still scanned the whole dataset | The query filtered on a column that was not the partition key | Rewrote the query to filter on the partition column |
| QuickSight could not read the dataset | QuickSight lacked permission on the bucket and the result location | Granted access to both in the QuickSight security settings |

### Resource Cleanup

- [x] Deleted the QuickSight dashboard, dataset, and author subscription
- [x] Deleted the Glue job, crawler, and catalogue database
- [x] Emptied the Athena query result location
- [x] Emptied and deleted the data lake bucket
- [x] Recorded the measured scan volume difference between CSV and Parquet
- [x] Confirmed no Glue job runs remained scheduled

### Supplementary Material

* [Data Lake on AWS — Zones](https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/data-lake-zones.html): reference for the raw, processed, and curated model.
* [Athena — Columnar Formats](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html): reference for Parquet and scan reduction.
* [Athena — Partitioning](https://docs.aws.amazon.com/athena/latest/ug/partitions.html): reference for partition pruning.
* [QuickSight — Row-Level Security](https://docs.aws.amazon.com/quicksight/latest/user/restrict-access-to-a-data-set-using-row-level-security.html): reference for dataset-level restriction.
