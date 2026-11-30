---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

Study Amazon S3 and Amazon CloudFront: storing files as objects, and delivering them to users from an edge location rather than from the bucket itself. The practical outcome is one working delivery path — content in a bucket, reached through a distribution — and an explanation of what each component contributes to it.

* Create a bucket and work with objects, keys, and prefixes.
* Create a CloudFront distribution with the bucket as its origin.
* Restrict the bucket so content is reachable only through the distribution.
* Read the caching behaviour: cache hit, cache miss, TTL, and invalidation.

### Weekly Tasks

| Session | Task | Start Date | Completion Date | Primary Material |
| --- | --- | --- | --- | --- |
| 1 | Worked with S3 storage: <br>&emsp; + Created a bucket and read the naming and Region constraints <br>&emsp; + Uploaded objects and read keys, prefixes, and metadata <br>&emsp; + Compared the storage classes and their retrieval characteristics <br>&emsp; + Enabled versioning and observed what an overwrite produces | 28/09/2026 | 28/09/2026 | [Getting Started with Amazon S3](https://000057.awsfcaj.com/) |
| 2 | Created a CloudFront distribution: <br>&emsp; + Read CDNs, edge locations, and the role of an origin <br>&emsp; + Created a distribution with the bucket as origin <br>&emsp; + Waited for deployment and requested content through the distribution domain <br>&emsp; + Compared the response against a direct request to the bucket | 29/09/2026 | 29/09/2026 | [CloudFront with an S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 3 | Restricted access to the origin: <br>&emsp; + Read how origin access control replaces a public bucket <br>&emsp; + Applied the bucket policy granting access to the distribution only <br>&emsp; + Confirmed the direct bucket URL was denied while the distribution still served <br>&emsp; + Read the difference between a 403 from S3 and one from CloudFront | 30/09/2026 | 30/09/2026 | [CloudFront with an S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 4 | Tested caching behaviour: <br>&emsp; + Read the response headers that reveal a cache hit or miss <br>&emsp; + Requested the same object twice and compared the two responses <br>&emsp; + Changed the object and observed the stale response until the TTL expired <br>&emsp; + Created an invalidation and confirmed the new content was served | 01/10/2026 | 01/10/2026 | [CloudFront with an S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 5 | Reviewed and cleaned up: <br>&emsp; + Drew the user → CloudFront → S3 path and labelled each component <br>&emsp; + Wrote down which failures belong to the bucket and which to the distribution <br>&emsp; + Disabled and deleted the distribution, then emptied and deleted the bucket <br>&emsp; + Confirmed no versioned objects remained billable | 02/10/2026 | 02/10/2026 | [Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |

### Configurations Performed

| Service | Key Settings | Region | Cost Note |
| --- | --- | --- | --- |
| Amazon S3 | One bucket with versioning enabled; HTML, CSS, and image objects under a prefix; Block Public Access left on | ap-southeast-1 | Storage and requests within the free tier |
| Amazon CloudFront | One distribution with the bucket as origin; origin access control; default cache policy | Global | Within the free tier at this request volume; one invalidation used |
| Bucket policy | Access granted to the distribution's service principal only, conditioned on the distribution ARN | ap-southeast-1 | No charge |

### Learning and Practical Outcomes

#### Amazon S3 Storage

A bucket holds objects, and an object is file data plus metadata identified by a key. Learned that the key is a flat string and that a prefix is a convention within it rather than a real directory, which is why listing by prefix is the way a bucket is browsed.

Compared the storage classes and learned that the choice is a trade between storage price and retrieval cost or delay, so it follows from how often an object is read rather than from its size. Enabled versioning and observed that an overwrite creates a new version while the previous one remains stored and billed — the detail that makes a versioned bucket cost more than its visible contents suggest.

#### Amazon CloudFront and the Origin

CloudFront serves content from edge locations close to the user and fetches from the origin only when it has nothing suitable cached. Created a distribution with the bucket as origin and compared the two request paths: the bucket URL reaches the storage directly, the distribution domain reaches the nearest edge location first.

Learned what the distribution adds beyond latency: it terminates HTTPS on its own domain, which S3 static hosting does not provide, and it is the layer where caching, access restriction, and custom error responses are configured.

#### Restricting the Origin

Applied origin access control so the bucket grants access to the distribution alone, leaving Block Public Access on. Confirmed the direct bucket URL was denied while the distribution kept serving. Learned why this ordering matters: making a bucket public is the easy way to get a distribution working and the hard thing to undo later.

Learned to read which layer denied a request. A 403 carrying the S3 XML body came from the bucket and means the policy is wrong; a 403 rendered by CloudFront means the request was refused before reaching the origin.

#### Caching and the Request Flow

A cache hit is a request answered from the edge location; a cache miss is one CloudFront must fetch from the origin. Read the response headers that report which happened and confirmed the first and second request to the same object differed.

Changed an object in the bucket and observed the edge continuing to serve the previous copy until the TTL expired, then created an invalidation and saw the new content served immediately. Learned the practical consequence: cache duration decides how long an update takes to become visible, and an invalidation is the manual override, not the normal mechanism. A versioned file name is the usual answer for content that changes often.

Can trace the whole path: a user requests the distribution domain, the edge location answers from cache or fetches from the bucket, and the bucket only answers requests signed by that distribution.

### Problems Encountered and Resolution

| Symptom | Cause | Resolution |
| --- | --- | --- |
| The distribution returned AccessDenied with an S3 error body | The bucket policy did not yet grant access to the distribution | Applied the origin access control policy, then retried |
| The distribution domain did not respond at first | The distribution was still deploying | Waited for the deployed state instead of changing the configuration |
| An updated object kept serving the old content | The cached copy had not reached its TTL | Created an invalidation, and recorded versioned file names as the better approach |
| The bucket could not be deleted | Versioning left previous object versions in place | Deleted the object versions, then deleted the bucket |

### Resource Cleanup

- [x] Disabled the distribution, waited for it to deploy, then deleted it
- [x] Deleted all object versions and delete markers in the bucket
- [x] Deleted the bucket and confirmed the name was released
- [x] Confirmed no invalidation or request charges remained outstanding

### Supplementary Material

* [Amazon S3 — Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html): reference for buckets, objects, and keys.
* [Amazon S3 — Using Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html): reference for what an overwrite leaves behind.
* [CloudFront — How It Works](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html): reference for origins, edge locations, and caching.
* [CloudFront — Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html): reference for restricting a bucket to one distribution.
