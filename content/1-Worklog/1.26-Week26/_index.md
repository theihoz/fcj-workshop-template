---
title: "Week 26 Worklog"
date: 2027-03-15
weight: 26
chapter: false
pre: " <b> 1.26. </b> "
---

### Week 26 Objectives

Closed the six-month programme with machine learning on Amazon SageMaker and a consolidated monitoring view using Amazon CloudWatch with Grafana, then reviewed the whole period and settled the workshop topic for the final report.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Prepared data and the environment: <br>&emsp; + Created a SageMaker domain and a Studio user profile <br>&emsp; + Loaded the week 25 curated dataset from S3 <br>&emsp; + Split the data into training and validation sets <br>&emsp; + Read how notebook instances are billed and stopped them when idle | 15/03/2027 | 15/03/2027 | [Get Started with Amazon SageMaker](https://000200.awsfcaj.com/) |
| 2 | Trained and evaluated a model: <br>&emsp; + Ran a training job with a built-in algorithm <br>&emsp; + Read the training metrics and the job log <br>&emsp; + Evaluated the model against the validation set <br>&emsp; + Adjusted hyperparameters and compared the runs | 16/03/2027 | 16/03/2027 | [Get Started with Amazon SageMaker](https://000200.awsfcaj.com/) |
| 3 | Deployed and tested inference: <br>&emsp; + Deployed the model to a real-time endpoint <br>&emsp; + Called the endpoint and read the response <br>&emsp; + Compared a real-time endpoint against batch transform on cost <br>&emsp; + Deleted the endpoint and confirmed charges stopped | 17/03/2027 | 17/03/2027 | [Get Started with Amazon SageMaker](https://000200.awsfcaj.com/) |
| 4 | Built a consolidated monitoring view: <br>&emsp; + Connected Grafana to CloudWatch as a data source <br>&emsp; + Built a dashboard covering compute, database, and application metrics <br>&emsp; + Compared it against the native CloudWatch dashboard from week 4 <br>&emsp; + Read how alert routing differs between the two | 18/03/2027 | 18/03/2027 | [System Monitoring with CloudWatch and Grafana](https://000029.awsfcaj.com/) |
| 5 | Reviewed the six months: <br>&emsp; + Listed the services practised and the ones only read about <br>&emsp; + Summarised the cost drivers encountered across the period <br>&emsp; + Chose the workshop topic for the final report <br>&emsp; + Verified every account resource was cleaned up | 19/03/2027 | 19/03/2027 | [AI/ML Services on AWS](https://cloudjourney.awsfcaj.com/7-aimlservice/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon SageMaker | One domain and Studio user profile; notebook stopped when idle | ap-southeast-1 | Notebook and training instances billed per second while running |
| SageMaker training | Two training jobs with a built-in algorithm on a small instance type | ap-southeast-1 | Billed for job duration only; no idle cost |
| SageMaker endpoint | One real-time endpoint, deleted the same day | ap-southeast-1 | Billed continuously while it exists; the largest risk of the week |
| Amazon Managed Grafana | One workspace with CloudWatch as a data source | ap-southeast-1 | Billed per active user per month; deleted at week end |
| Amazon S3 | Training data, model artefacts, and output under one prefix | ap-southeast-1 | Storage billed; emptied at week end |

### Learning and Practical Outcomes

#### The SageMaker Workflow

Learned the stages and that each carries its own compute: data preparation in a notebook, a training job on separate instances, and inference on an endpoint or through a batch job. Can explain why the separation matters for cost, since each stage is billed independently and only the endpoint runs continuously.

Learned that the notebook instance is the most common source of unexpected charges, because it is easy to leave running after the work is done. Stopping it when idle became part of the daily routine.

#### Training and Evaluation

Ran a training job with a built-in algorithm and read the metrics and logs, learning that the job writes model artefacts to S3 and that those artefacts, not the notebook, are what a deployment uses.

Evaluated against a held-out validation set and can explain why the split matters: a model measured on the data it trained on reports an accuracy it will not reproduce on new data. Adjusted hyperparameters and compared runs, learning that the comparison requires the runs to be recorded rather than remembered.

#### Inference Options and Their Cost Shapes

Deployed a real-time endpoint, called it, then compared it against batch transform. Can state the distinction concretely: a real-time endpoint is billed while it exists and is needed when a response must be immediate, while batch transform runs for the duration of a job and suits predictions that can be computed in advance.

Deleted the endpoint the same day and confirmed charges stopped, which is the practice this week's cost profile most needed.

#### Grafana Compared with CloudWatch Dashboards

Connected Grafana to CloudWatch and built a dashboard across compute, database, and application metrics. Can explain what it adds over the native dashboard built in week 4: multiple data sources in one view and richer visualisation, at the cost of a separate workspace to run and pay for.

Read how alerting differs and concluded that CloudWatch alarms remain the right place for actions tied to AWS services, since they integrate directly with Auto Scaling and deployment rollback as seen in weeks 8 and 21, while Grafana serves the combined human-facing view.

#### Six-month Review

Recorded the arc of the programme: foundations and a highly available architecture in months 1 and 2, migration and operations automation in month 3, security and identity in month 4, reliability and performance with containers in month 5, and modernisation, data, and machine learning in month 6. The same application was built three ways, on instances in week 8, on containers in week 20, and serverless in week 24, which is what made the trade-offs comparable rather than theoretical.

Summarised the recurring cost drivers encountered: NAT gateways, load balancers, Resolver endpoints, replication instances, EKS control planes, and inference endpoints are all billed by existence rather than by use, and these accounted for nearly every unexpected charge across the six months. The cleanup checklist that grew out of weeks 6 and 8 is the practical outcome.

Listed what was practised against what was only read: the four Modernize series other than Serverless, OpenShift, and the advanced DynamoDB and Glue topics were read but not built, and are recorded as open items rather than claimed experience.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The training job failed to start | The execution role lacked read access to the training data prefix | Corrected the role policy and restarted the job |
| Validation accuracy was far below training accuracy | The model was evaluated after overfitting to the training split | Adjusted hyperparameters and re-trained with the same split for comparison |
| Charges continued after the notebook was closed | Closing the browser does not stop the notebook instance | Stopped the instance explicitly and added it to the daily checklist |
| The Grafana dashboard showed no data | The workspace had no permission to read CloudWatch metrics | Attached the data source permissions to the workspace role |
| An endpoint remained after the lab was finished | Deleting the model does not delete the endpoint | Deleted the endpoint and endpoint configuration separately |

### Resource Cleanup

- [x] Deleted the SageMaker endpoint and endpoint configuration
- [x] Stopped and deleted the notebook instance and the Studio domain
- [x] Deleted the Grafana workspace and its data source
- [x] Emptied the training data, artefact, and output prefixes
- [x] Reviewed Cost Explorer for the whole six months and confirmed no active charges
- [x] Ran the full cleanup checklist across every Region used during the programme

### Supplementary Material

* [SageMaker — Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-training.html): reference for job inputs and model artefacts.
* [SageMaker — Inference Options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html): reference for real-time, batch, and asynchronous inference.
* [Amazon Managed Grafana — CloudWatch Data Source](https://docs.aws.amazon.com/grafana/latest/userguide/using-amazon-cloudwatch-in-AMG.html): reference for connecting metrics.
* [AWS Pricing — Resources Billed While Idle](https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/welcome.html): reference for existence-based charges.
