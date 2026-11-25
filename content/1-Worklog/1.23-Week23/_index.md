---
title: "Week 23 Worklog"
date: 2027-02-22
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

### Week 23 Objectives

Studied the Container Services chapter: deploying a container with Amazon Lightsail Containers at one end of the complexity range and running a workload on Amazon EKS at the other. The week placed the ECS work of week 20 between two alternatives and made the choice between them explicit.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Deployed with Lightsail Containers: <br>&emsp; + Created a container service and chose a capacity size <br>&emsp; + Deployed the week 20 image with a public endpoint <br>&emsp; + Set environment variables and read the deployment versions <br>&emsp; + Read what the service provides without configuration | 22/02/2027 | 22/02/2027 | [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/) |
| 2 | Created an EKS cluster: <br>&emsp; + Read the control plane and data plane split <br>&emsp; + Created the cluster and a managed node group <br>&emsp; + Configured kubectl access and read the authentication path <br>&emsp; + Inspected the system pods and the cluster nodes | 23/02/2027 | 23/02/2027 | [Get Started with Amazon EKS](https://000126.awsfcaj.com/) |
| 3 | Deployed a workload on Kubernetes: <br>&emsp; + Wrote a Deployment and a Service manifest <br>&emsp; + Applied them and read the resulting pods and endpoints <br>&emsp; + Exposed the application through a load balancer service <br>&emsp; + Scaled the deployment and watched pods schedule | 24/02/2027 | 24/02/2027 | [Get Started with Amazon EKS](https://000126.awsfcaj.com/) |
| 4 | Connected Kubernetes to AWS identity: <br>&emsp; + Read how a service account maps to an IAM role <br>&emsp; + Granted a pod permission to read an S3 bucket <br>&emsp; + Confirmed a pod without the service account was denied <br>&emsp; + Read the cluster autoscaling options | 25/02/2027 | 25/02/2027 | [Get Started with Amazon EKS](https://000126.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared Lightsail Containers, ECS, and EKS on control, effort, and cost <br>&emsp; + Recorded which situation justifies each <br>&emsp; + Deleted the Kubernetes services, node group, and cluster <br>&emsp; + Confirmed the load balancers created by Kubernetes were removed | 26/02/2027 | 26/02/2027 | [Container Services](https://cloudjourney.awsfcaj.com/5-container/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Lightsail Containers | One container service at the smallest capacity; public endpoint with health check | ap-southeast-1 | Flat monthly price by capacity size; deleted at week end |
| Amazon EKS | One cluster with a managed node group of two t3.medium instances | ap-southeast-1 | Hourly charge for the control plane plus the node instances; the main cost of the week |
| Kubernetes workloads | One Deployment, one ClusterIP Service, one LoadBalancer Service | ap-southeast-1 | The LoadBalancer service creates a billed load balancer |
| IAM roles for service accounts | OIDC provider associated; one role trusted by a service account | Global | No charge |
| Amazon S3 | One bucket used to verify pod-level permissions | ap-southeast-1 | Within the free tier |

### Learning and Practical Outcomes

#### Lightsail Containers as the Simple End

Learned that a Lightsail container service hides the cluster entirely: capacity is chosen as a size, the endpoint and certificate are provided, and a deployment is a version of the service rather than a set of resources. Can explain why the pricing model follows from this, being a flat monthly amount per size rather than a per-second resource charge.

Can state what is given up: there is no control over placement, no cluster to share with other workloads, and no way to express the networking and scaling detail that ECS and EKS allow. For a single small container this is a benefit rather than a limitation.

#### EKS Architecture and Access

Learned the split between the control plane, which AWS manages and bills hourly, and the data plane of nodes, which runs the workloads and is billed as instances. Can explain why an EKS cluster has a cost floor regardless of workload, which is the main reason it is not the default choice for a small application.

Configured kubectl access and learned that authentication goes through AWS identity while authorization is decided inside the cluster, so access requires both an AWS identity and a mapping within Kubernetes. Being able to separate these two is what made the first access failure diagnosable.

#### Kubernetes Objects for a Workload

Wrote a Deployment and a Service manifest and learned the division of responsibility: the Deployment maintains a number of pod replicas, while the Service provides a stable address in front of them. Can relate this to week 20 directly, since an ECS service combines both roles in a single object.

Exposed the application with a LoadBalancer service and learned that this causes Kubernetes to create a real load balancer in the account, which is why deleting cluster resources in the wrong order leaves a billed load balancer behind.

#### Pod-level AWS Permissions

Learned that IAM roles for service accounts give a pod its own AWS identity through the cluster's OIDC provider, rather than every pod inheriting the node's role. Granted one pod read access to a bucket and confirmed a pod without the service account was denied.

Can explain why this matters on a shared cluster: without it, any pod on the node can use the node role's permissions, so the node's role becomes the permission ceiling for every workload scheduled on it.

#### Choosing Between the Three

Recorded the comparison: Lightsail Containers for a single small container where simplicity and predictable cost dominate, ECS for AWS-native container workloads where the platform should stay out of the way, and EKS where Kubernetes itself is required, whether for portability, an existing toolchain, or ecosystem components. Learned that the EKS cost floor and operational surface are only justified when something specifically needs Kubernetes.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| kubectl returned an authorization error after cluster creation | The AWS identity was authenticated but not mapped inside the cluster | Added the identity to the cluster access configuration |
| Pods stayed in a pending state | The node group had insufficient capacity for the requested resources | Reduced the pod resource requests and confirmed scheduling |
| The LoadBalancer service stayed pending with no address | The subnets were missing the tags the controller requires | Added the required subnet tags, after which the load balancer was provisioned |
| A pod could not read the bucket despite the role existing | The pod did not use the service account annotated with the role | Set the service account on the pod specification |
| A load balancer continued to be billed after the cluster was deleted | The cluster was deleted before the LoadBalancer service | Deleted the orphaned load balancer and recorded the correct deletion order |

### Resource Cleanup

- [x] Deleted the Kubernetes LoadBalancer service before the cluster
- [x] Deleted the Deployment and remaining Kubernetes services
- [x] Deleted the managed node group, then the EKS cluster
- [x] Deleted the IAM role and the OIDC provider association
- [x] Deleted the Lightsail container service
- [x] Confirmed no load balancers remained in the account

### Supplementary Material

* [EKS — Cluster Architecture](https://docs.aws.amazon.com/eks/latest/userguide/clusters.html): reference for the control plane and node split.
* [EKS — Cluster Access](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html): reference for authentication against authorization.
* [EKS — IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html): reference for pod-level identity.
* [Lightsail — Container Services](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services.html): reference for capacity sizes and deployments.
