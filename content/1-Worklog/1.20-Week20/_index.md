---
title: "Week 20 Worklog"
date: 2027-02-01
weight: 20
chapter: false
pre: " <b> 1.20. </b> "
---

### Week 20 Objectives

Opened the Performance section with containers: packaging an application with Docker, storing images in Amazon ECR, and running them as a service on Amazon ECS. The week replaced the instance-plus-user-data deployment model used since week 8 with an image-based one.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Learned the Docker basics: <br>&emsp; + Read the difference between an image, a layer, and a container <br>&emsp; + Wrote a Dockerfile for the week 8 application <br>&emsp; + Built the image and ran it locally with a port mapping <br>&emsp; + Reduced the image size by reordering layers and using a slim base | 01/02/2027 | 01/02/2027 | [Deploying Applications with Docker](https://000015.awsfcaj.com/) |
| 2 | Pushed to a registry: <br>&emsp; + Created an ECR repository and read its policies <br>&emsp; + Authenticated the Docker client with the CLI login helper <br>&emsp; + Tagged and pushed the image, then pulled it back to verify <br>&emsp; + Enabled image scanning and read the findings | 02/02/2027 | 02/02/2027 | [Deploying Applications with Docker](https://000015.awsfcaj.com/) |
| 3 | Built the ECS foundations: <br>&emsp; + Created a cluster and read the launch type options <br>&emsp; + Wrote a task definition with container, port, and resource settings <br>&emsp; + Separated the task role from the task execution role <br>&emsp; + Ran a standalone task and read its logs | 03/02/2027 | 03/02/2027 | [Deploying Applications to Amazon ECS](https://000016.awsfcaj.com/) |
| 4 | Ran a service behind a load balancer: <br>&emsp; + Created a service with a desired count across two subnets <br>&emsp; + Registered it with a load balancer target group <br>&emsp; + Deployed a new image version and watched the rolling update <br>&emsp; + Configured service auto scaling on a CPU target | 04/02/2027 | 04/02/2027 | [Deploying Applications to Amazon ECS](https://000016.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared the container deployment against the week 8 model <br>&emsp; + Documented the task definition as the unit of deployment <br>&emsp; + Deleted the service, cluster, and repository images <br>&emsp; + Confirmed no load balancer or task remained running | 05/02/2027 | 05/02/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Docker | Multi-stage Dockerfile; slim base image; local build and run | Local | No charge |
| Amazon ECR | One private repository with image scanning on push and a lifecycle policy | ap-southeast-1 | Billed per GB stored; lifecycle policy limits accumulation |
| Amazon ECS | One cluster on Fargate; one task definition; one service with desired count 2 | ap-southeast-1 | Fargate bills per vCPU and GB per second of task runtime |
| Application Load Balancer | Target group of type IP for the Fargate tasks | ap-southeast-1 | Billed hourly; deleted at week end |
| Application Auto Scaling | Target tracking policy on average CPU utilization | ap-southeast-1 | No separate charge |
| Amazon CloudWatch | Log group receiving container output through the awslogs driver | ap-southeast-1 | Log ingestion and storage are billed |

### Learning and Practical Outcomes

#### Images, Layers, and Containers

Learned that an image is a built artefact composed of layers, while a container is a running instance of one, so the image is what gets versioned and shipped. Can explain why layer order matters for build speed: a change invalidates its layer and everything after it, so dependency installation belongs above source copying.

Reduced image size with a slim base and a multi-stage build, and understand the reasoning beyond disk space: a smaller image pulls faster, which shortens the time to start a replacement task, and contains fewer packages, which reduces what a scan can find.

#### ECR and Image Provenance

Pushed and pulled an image and learned that registry authentication is a short-lived token obtained through the CLI, not a stored password. Enabled scanning on push and read the findings, learning that the base image is usually the source of reported vulnerabilities rather than the application code.

Added a lifecycle policy and can explain why it is needed: every build pushes a new image, so without expiry the repository grows indefinitely and its cost grows with it.

#### Task Definitions and the Two Roles

Learned that the task definition is the unit of deployment, declaring the image, resources, ports, environment, and logging, and that it is versioned, so a deployment is a change from one revision to another rather than an edit in place.

Separated the task execution role, used by the agent to pull the image and write logs, from the task role, used by the application code to call AWS services. Can explain why conflating them grants the application more than it needs, and why a pull failure points at the execution role while an application API failure points at the task role.

#### Services, Rolling Updates, and Scaling

Ran a service with a desired count across two subnets and registered it with a load balancer, learning that the service keeps the count satisfied in the way an Auto Scaling Group does for instances, but the replacement unit is a task rather than a server.

Deployed a new image revision and watched the rolling update, learning that the minimum healthy percentage and maximum percentage settings control how many tasks run during a deployment, and that these settings decide whether a deployment reduces capacity while it runs.

Configured target tracking on CPU and can state the comparison with week 8: the mechanism is the same shape, but task startup is faster than instance startup, so the system reacts to load sooner.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The image built locally but the container exited immediately | The command in the Dockerfile ran and returned rather than staying in the foreground | Changed the command to run the process in the foreground |
| Pushing to ECR failed with an authentication error | The Docker client had no valid registry token | Ran the CLI login helper to obtain a token before pushing |
| Tasks failed to start with an image pull error | The task execution role lacked permission to pull from ECR | Attached the execution role policy, after which tasks started |
| Tasks started but the load balancer reported them unhealthy | The target group was of instance type rather than IP type | Recreated the target group as IP type for the Fargate tasks |
| A deployment briefly reduced available capacity | The minimum healthy percentage allowed tasks to stop before replacements were ready | Raised the minimum healthy percentage for the service |

### Resource Cleanup

- [x] Set the service desired count to zero, then deleted the service
- [x] Deleted the ECS cluster and deregistered the task definition revisions
- [x] Deleted the load balancer and its target group
- [x] Deleted the images in the ECR repository, then the repository
- [x] Set retention on the container log group
- [x] Confirmed no Fargate tasks remained in a running state

### Supplementary Material

* [ECS — Task Definition Parameters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html): reference for the declared fields.
* [ECS — Task and Execution Roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html): reference for the separation between the two.
* [ECS — Deployment Configuration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html): reference for minimum healthy and maximum percentage.
* [ECR — Lifecycle Policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html): reference for expiring old images.
