# Introduction to AWS — Lesson 1 (Part 1)

> **Source:** TechWorld with Nana — tutor's *Introduction to AWS* lesson. This README records the concepts taught in the supplied lecture segment. Practical account creation and deployments have **not** yet been demonstrated.

## Learning objectives

- Explain what Amazon Web Services (AWS) is.
- Recognize the handful of AWS services most relevant to deploying a software application.
- Understand the relationship among an AWS account, Regions, and Availability Zones (AZs).
- Recognize that different services and resources have different geographical scopes.

## 1. What is AWS?

**AWS (Amazon Web Services)** is a cloud platform made up of many separate services grouped into categories such as compute, storage, networking, databases, machine learning, Internet of Things, game development, and containers.

**Tutor's key message:** You do *not* have to learn every AWS service. Learn the services you need for the applications and infrastructure you work with, then add others when new use cases arise.

## 2. AWS services introduced in the lecture

| Service/category | What the tutor says it is used for | Planned role in the course |
|---|---|---|
| **Amazon EC2** (compute) | Rent virtual servers | Run applications, Docker, and containers |
| **Amazon S3** (storage) | Store files and other object data | Cloud object storage |
| **Amazon VPC** (networking) | Configure private networks and connectivity for cloud resources | Networking around virtual servers |
| **AWS IAM** (identity) | Manage users, groups, and permissions | Control who can access AWS resources |
| **Managed database services** (e.g., Amazon RDS) | AWS-managed relational databases | Introduced for comparison; tutor expects to use self-managed PostgreSQL/MySQL for early projects |
| **Container services** | Container image registries and Kubernetes | Discussed as upcoming topics |

**Names for later reference:** Amazon Elastic Container Registry (ECR) is AWS's container image registry; Amazon Elastic Kubernetes Service (EKS) is managed Kubernetes. The tutor alludes to these categories but does not configure them in this segment.

**Distinction:** S3 is *object storage*, not a drop-in replacement for a database volume. Persistent disks for an EC2-hosted database are generally handled using block storage such as Amazon EBS, with backup and availability planning.

## 3. AWS infrastructure scope

The tutor introduces three levels to think about:

```text
AWS account (account/global context)
├── Region A
│   ├── Availability Zone A
│   ├── Availability Zone B
│   └── Availability Zone C
└── Region B
    ├── Availability Zone A
    └── Availability Zone B
```

### Account / global context

The AWS account is the top-level account boundary and billing context. IAM users, groups, and policies are account-level identities/configuration; individual permissions may nevertheless **limit access by Region or resource**. Billing covers activity across an account's Regions.

### Region

A **Region** is a geographical area where AWS offers services. Many resources, including a **VPC**, are Regional. A typical S3 general-purpose bucket is created in a selected Region, although its bucket name may be subject to wider naming constraints.

### Availability Zone (AZ)

An **Availability Zone** contains one or more physically distinct data centers with independent supporting infrastructure. EC2 instances are associated with an AZ through the subnet in which they launch. Deploying across multiple AZs can improve availability.

**Important nuance:** AZs are *not necessarily single buildings*, and resources such as Amazon RDS can be deployed in high-availability configurations spanning more than one AZ. Thus the three-level explanation is a useful starting model, not an absolute classification of every AWS service.

## 4. Example architecture discussed conceptually

```text
Developer application
        |
     Docker image
        |
    EC2 virtual server  --- inside a VPC
        |
  App / Docker containers
        |
   Persistent data (choose storage appropriate to workload)

IAM controls who can configure these AWS resources.
S3 can store objects such as uploaded files or backups.
```

No AWS infrastructure was provisioned during this lecture section.

## 5. Study checkpoint

1. Why don't DevOps engineers need to know every AWS service?
2. How is an EC2 instance different from an S3 bucket?
3. What is the difference between a Region and an Availability Zone?
4. Why is IAM important even when you're only deploying a single virtual server?
5. Why does choosing a Region matter when creating infrastructure?

## 6. Key takeaways

- AWS is a **collection of cloud services**, not one monolithic tool.
- Focus first on **compute, networking, storage, identity, and containers**.
- Understand the **account → Region → AZ** mental model.
- Choose deployment scope deliberately; avoid assuming every AWS resource has the same scope.

## 7. Official documentation

- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
- [Amazon EC2 Regions and Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [Amazon S3 overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

---

**Next part:** Continue the tutor's AWS introduction before documenting any account setup or hands-on infrastructure steps.
