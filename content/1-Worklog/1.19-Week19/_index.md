---
title: "Week 19 Worklog"
date: 2027-01-25
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

### Week 19 Objectives

Studied network connectivity between isolated environments: linking VPCs with peering and centralising connections with AWS Transit Gateway. The week extended the single-VPC work of earlier weeks to a topology where several networks must reach each other under control.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Built a peering connection: <br>&emsp; + Planned non-overlapping address ranges for three VPCs <br>&emsp; + Created and accepted a peering connection <br>&emsp; + Added routes on both sides and adjusted security groups <br>&emsp; + Tested reachability between instances in each VPC | 25/01/2027 | 25/01/2027 | [Linking VPCs with VPC Peering](https://000019.awsfcaj.com/) |
| 2 | Explored peering limits: <br>&emsp; + Confirmed that peering is not transitive across three VPCs <br>&emsp; + Counted the connections a full mesh would require <br>&emsp; + Read DNS resolution options across a peering connection <br>&emsp; + Read what peering cannot carry | 26/01/2027 | 26/01/2027 | [Linking VPCs with VPC Peering](https://000019.awsfcaj.com/) |
| 3 | Built a transit gateway: <br>&emsp; + Created a transit gateway and attached each VPC <br>&emsp; + Read the default route table and the propagation settings <br>&emsp; + Added routes in the VPC route tables towards the gateway <br>&emsp; + Tested reachability among all three VPCs | 27/01/2027 | 27/01/2027 | [Centrally Manage Connections with AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 4 | Segmented with route tables: <br>&emsp; + Created separate transit gateway route tables for two segments <br>&emsp; + Associated attachments and controlled propagation per segment <br>&emsp; + Confirmed one segment could reach a shared VPC but not the other segment <br>&emsp; + Read how a shared services pattern is built this way | 28/01/2027 | 28/01/2027 | [Centrally Manage Connections with AWS Transit Gateway](https://000020.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Compared peering and transit gateway on scale, control, and cost <br>&emsp; + Documented the address plan as a prerequisite for any topology <br>&emsp; + Deleted attachments, the gateway, and the peering connections <br>&emsp; + Confirmed attachment charges stopped | 29/01/2027 | 29/01/2027 | [Optimizing the System](https://cloudjourney.awsfcaj.com/3-optimize/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon VPC | Three VPCs with non-overlapping ranges, each with one subnet and one test instance | ap-southeast-1 | Instance hours only |
| VPC peering | Two peering connections with routes on both sides | ap-southeast-1 | No hourly charge; same-Region data transfer applies |
| AWS Transit Gateway | One gateway with three VPC attachments | ap-southeast-1 | Billed per attachment hour plus data processed; the main cost of the week |
| Transit gateway route tables | Two tables segmenting the attachments, with controlled propagation | ap-southeast-1 | No separate charge |
| Security groups | Rules referencing peer ranges, since group references do not cross a transit gateway | ap-southeast-1 | No charge |

### Learning and Practical Outcomes

#### Address Planning as a Prerequisite

Learned that overlapping address ranges make connectivity impossible regardless of the method chosen, because routing cannot distinguish two identical ranges. Can explain why the address plan is the first decision in a multi-VPC design rather than something resolved later, since changing a VPC range after deployment requires rebuilding it.

#### Peering and its Limits

Built a peering connection, added routes on both sides, and learned that routes are required in each VPC separately, which is the usual reason a peering connection shows as active while traffic still fails.

Confirmed that peering is not transitive: with three VPCs, traffic cannot pass through a middle VPC, so each pair needs its own connection. Counted the connections a full mesh requires and can explain why peering stops being practical as the number of VPCs grows, which is the problem a transit gateway solves.

Learned what peering does not carry and that DNS resolution across a peering connection must be enabled explicitly, otherwise private names resolve only within their own VPC.

#### Transit Gateway as a Hub

Attached three VPCs to one gateway and learned the two-level routing model: the VPC route table sends traffic to the gateway, and the gateway's own route table decides where it goes next. Can explain why both levels must be correct, since a missing route at either level produces the same symptom.

Learned the difference between association, which decides which route table an attachment uses for outbound decisions, and propagation, which decides whether an attachment's routes appear in a table. Being able to separate these two is what made the segmentation exercise work.

#### Segmentation and the Shared Services Pattern

Created two route tables and controlled propagation so that two segments could each reach a shared VPC but not each other. Learned that this is how isolation is expressed on a shared hub, and that it replaces the need for separate hubs per environment.

Compared the two approaches directly: peering is free of hourly charge and simple for a small fixed number of VPCs, while a transit gateway costs per attachment and per gigabyte but scales linearly and makes segmentation a configuration rather than a topology change. Learned that security group references do not work across a transit gateway, so rules fall back to address ranges, which is a real loss of the convenience used in week 8.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The peering connection was active but traffic did not pass | Routes had been added on one side only | Added the return route in the second VPC route table |
| An instance in the third VPC was unreachable through the middle VPC | Peering is not transitive | Created a direct peering connection, then replaced the mesh with a transit gateway |
| Private DNS names did not resolve across the peering connection | DNS resolution for the peering connection was not enabled | Enabled the option on both sides of the connection |
| Traffic reached the transit gateway but went no further | The gateway route table had no route for the destination | Enabled propagation for the destination attachment |
| A security group rule referencing another group stopped working | Group references do not cross a transit gateway | Replaced the reference with the peer address range |

### Resource Cleanup

- [x] Deleted the three transit gateway VPC attachments
- [x] Deleted the custom transit gateway route tables and the gateway
- [x] Deleted both peering connections and the routes referencing them
- [x] Terminated the three test instances and deleted the three VPCs
- [x] Confirmed attachment hour charges stopped in Cost Explorer
- [x] Recorded the address plan for reuse in later designs

### Supplementary Material

* [VPC Peering — Limitations](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html): reference for non-transitivity and overlapping ranges.
* [VPC Peering — DNS Resolution](https://docs.aws.amazon.com/vpc/latest/peering/modify-peering-connections.html): reference for enabling private name resolution.
* [Transit Gateway — Route Tables](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html): reference for association and propagation.
* [Transit Gateway — Design Best Practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html): reference for segmentation patterns.
