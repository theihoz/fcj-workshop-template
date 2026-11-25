---
title: "Week 21 Worklog"
date: 2027-02-08
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

### Week 21 Objectives

Studied continuous delivery with AWS CodePipeline, CodeBuild, and CodeDeploy: building the container image from source on commit, deploying it automatically, and controlling the release with approvals and rollback. The week automated the manual build and deploy steps performed by hand in week 20.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built the source and build stages: <br>&emsp; + Connected the repository as the pipeline source <br>&emsp; + Wrote a buildspec file with install, build, and post-build phases <br>&emsp; + Built the image in CodeBuild and pushed it to ECR <br>&emsp; + Read the build log and the service role permissions required | 08/02/2027 | 08/02/2027 | [Deploying Applications with AWS CodePipeline](https://000017.awsfcaj.com/) |
| 2 | Added the deploy stage: <br>&emsp; + Produced an image definitions artefact from the build <br>&emsp; + Deployed to the ECS service from the pipeline <br>&emsp; + Committed a change and watched the pipeline run end to end <br>&emsp; + Read how artefacts pass between stages through the bucket | 09/02/2027 | 09/02/2027 | [Deploying Applications with AWS CodePipeline](https://000017.awsfcaj.com/) |
| 3 | Added control to the release: <br>&emsp; + Added a manual approval action before deployment <br>&emsp; + Added a test action running checks against the built image <br>&emsp; + Caused a failing test and confirmed the pipeline stopped <br>&emsp; + Read the pipeline execution history | 10/02/2027 | 10/02/2027 | [Automating Application Deployment with CodePipeline](https://000023.awsfcaj.com/) |
| 4 | Studied deployment strategies: <br>&emsp; + Read rolling, blue-green, and canary deployment shapes <br>&emsp; + Configured a blue-green deployment with CodeDeploy on ECS <br>&emsp; + Shifted traffic to the new version and observed the listener change <br>&emsp; + Triggered an automatic rollback on an alarm | 11/02/2027 | 11/02/2027 | [Automating Application Deployment with CodePipeline](https://000023.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared the three deployment strategies on risk and cost <br>&emsp; + Documented the pipeline as code alongside the templates from week 13 <br>&emsp; + Deleted the pipeline, build project, and artefact bucket <br>&emsp; + Confirmed no duplicate target groups remained | 12/02/2027 | 12/02/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| AWS CodePipeline | One pipeline with source, build, test, approval, and deploy stages | ap-southeast-1 | Billed per active pipeline per month |
| AWS CodeBuild | One project with a buildspec building and pushing the container image | ap-southeast-1 | Billed per build minute by compute type |
| AWS CodeDeploy | Blue-green deployment group on the ECS service with a traffic shift and rollback alarm | ap-southeast-1 | No charge for ECS deployments |
| Amazon S3 | Artefact bucket for the pipeline, with versioning enabled | ap-southeast-1 | Storage billed; emptied at week end |
| Application Load Balancer | Two target groups and a test listener for the blue-green shift | ap-southeast-1 | Billed hourly; deleted at week end |
| Amazon CloudWatch | Alarm on target group errors used as the rollback trigger | ap-southeast-1 | Standard alarm pricing |

### Learning and Practical Outcomes

#### Pipeline Stages and Artefacts

Learned that a pipeline is a sequence of stages, each containing actions, and that output artefacts pass between stages through an S3 bucket rather than directly. Can explain why this matters in practice: a stage failing on a missing file is usually an artefact declaration problem rather than a build problem.

Wrote a buildspec with distinct phases and learned that the build environment is ephemeral, so anything needed must be installed or cached explicitly. Read the service role requirements and learned that CodeBuild needs its own permissions to push to ECR, separate from the pipeline's permissions, which is a recurring pattern across these services.

#### Automating What Was Manual

Replaced the manual build, tag, push, and service update from week 20 with a pipeline triggered by a commit. Can state what changed beyond convenience: the deployed version is now traceable to a commit, and the steps cannot be performed in the wrong order or skipped, which were both possible by hand.

Learned that the image definitions artefact is what links build output to the deploy action, so the deploy stage knows which image tag to run rather than assuming the latest.

#### Approvals and Failing Fast

Added a manual approval before deployment and a test action after build, then caused a failing test and confirmed the pipeline stopped before deploying. Can explain the ordering principle: checks belong as early as the information allows, because a failure caught before deployment costs a pipeline run while one caught after costs a rollback.

Read the execution history and learned that each run records which commit and which artefacts it carried, which is what makes a question such as what is running in production answerable.

#### Deployment Strategies and Rollback

Compared the three shapes: rolling replaces instances or tasks gradually with no duplicate environment, blue-green runs the new version alongside the old and shifts traffic, and canary shifts a small share first and then the remainder. Can state the trade-off directly: blue-green and canary cost double capacity during the shift but make rollback immediate, while rolling is cheaper but rolls back by deploying again.

Configured blue-green on ECS, watched the listener move traffic between target groups, and triggered an automatic rollback from an alarm. Learned that the alarm is what makes rollback automatic, so a deployment without a health signal cannot roll itself back regardless of the strategy chosen.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The build stage failed when pushing to ECR | The CodeBuild service role had no ECR push permission | Added the push permissions to the build project role |
| The deploy stage failed with a missing artefact | The buildspec did not declare the image definitions file as an output artefact | Added the artefacts section to the buildspec |
| The pipeline did not trigger on a commit | The source action was configured for manual release only | Enabled change detection on the source action |
| The blue-green deployment never completed | The replacement task set never became healthy on the test listener | Corrected the test listener port and health check path |
| An automatic rollback did not trigger on a bad deployment | No alarm was associated with the deployment group | Associated the target group error alarm with the deployment group |

### Resource Cleanup

- [x] Deleted the pipeline and the CodeBuild project
- [x] Deleted the CodeDeploy application and deployment group
- [x] Deleted the second target group and the test listener
- [x] Emptied and deleted the artefact bucket, including old versions
- [x] Deleted the rollback alarm
- [x] Confirmed the ECS service and load balancer from week 20 were already removed

### Supplementary Material

* [CodePipeline — Stages and Actions](https://docs.aws.amazon.com/codepipeline/latest/userguide/concepts.html): reference for artefact flow between stages.
* [CodeBuild — Buildspec Reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html): reference for phases and artefacts.
* [CodeDeploy — Blue-Green on ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html): reference for traffic shifting and task sets.
* [CodeDeploy — Automatic Rollback](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployments-rollback-and-redeploy.html): reference for alarm-based rollback.
