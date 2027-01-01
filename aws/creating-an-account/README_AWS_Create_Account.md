# AWS — Creating an Account and Understanding the Free Tier

> TechWorld with Nana — AWS module | Lesson: Creating an AWS Account  
> Lecture-based notes plus separately labeled updates verified on **1 January 2027**.

## Learning objectives

- Register an AWS account for the course exercises.
- Recognize what the AWS Free Tier includes and what might be charged.
- Identify the tutor's intended services: **Amazon EC2** and **Amazon S3**.
- Understand when to delete lab resources and how to check prices.

## 1. Tutor's lesson: create an AWS account

The tutor explains that AWS registration requires entering valid account details, including contact/address details and a payment method for verification. AWS may request further identity verification. The account is needed for the practical AWS module.

The tutor particularly recommends the **advanced signup option**, because the simplified/default signup can restrict access to services needed later in the course.

### Practical signup walkthrough

1. Visit the official [AWS signup page](https://aws.amazon.com/) and choose **Create an AWS Account**.
2. Enter your email address and account name, then complete the prompted verification and account-security steps.
3. Supply your contact information and the billing/payment information requested. Use accurate details; requirements depend on your location.
4. **Choose the advanced signup path** when that choice is shown. Follow [AWS: Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html) if the interface differs.
5. Review the **Free** versus **Paid** plan selection and the permitted service list **before accepting**.
6. Complete any phone/identity verification, choose a support plan if requested, and finish account activation.
7. Sign in to the [AWS Management Console](https://console.aws.amazon.com/) and confirm you can access the dashboard.

**Do not put payment details, passwords, recovery codes, or tokens in your GitHub repository.**

## 2. Tutor's explanation of the Free Tier

The tutor describes the **traditional AWS Free Tier**, with some usage free for one year and some services offering ongoing free usage allowances. She emphasizes that eligibility depends on the **specific instance type, resource settings, and service**; having an account does not make everything free.

The upcoming labs focus on:

| Service | Why it is used | Cost reminder |
|---|---|---|
| **Amazon EC2** | Virtual server for application deployment and Docker | Choose eligible instance and settings; compute, volumes and networking can incur charges. |
| **Amazon S3** | Store files/objects | Storage, requests and transfer usage can be chargeable. |
| **Amazon EKS** (later module) | Kubernetes | Do not assume the managed Kubernetes cluster is free. |
| **Managed databases** | AWS offers these, but tutor plans to run databases on a VM initially | Self-managed databases still consume paid VM/storage/network resources. |

The tutor's advice is to check the pricing link for each service before provisioning it, and **delete unused resources as soon as the exercise ends**.

## 3. Current AWS Free Tier update (verified January 2027)

**This section updates the lecture, rather than representing the tutor's original signup screen.** AWS now documents a **Free account plan** and a **Paid account plan** for new signups:

- The **Free plan** allows eligible experimentation for **up to six months or until the allocated Free Tier credits are exhausted**, whichever occurs first. The plan restricts some services and capabilities.
- AWS currently advertises an initial **$100 credit**, with opportunities to earn further credits up to its stated promotional maximum. Verify eligibility and terms on the signup page.
- The **Paid plan** grants broader access, with usage beyond applicable credits/allowances billed under pay-as-you-go pricing.
- The exact services, credits, restrictions, and offer terms can change. In particular, **advanced signup** and **Free/Paid plan selection** are distinct decisions. Do not assume advanced signup guarantees free use of every course service.

Official references: [AWS Free Tier](https://aws.amazon.com/free/), [Choosing a plan](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html), [Supported services for simplified signup](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html).

**Course planning implication:** Before later exercises such as EKS, confirm whether your selected AWS plan permits the service. Upgrading to a Paid plan can introduce real charges.

## 4. Security baseline immediately after signup

The tutor's segment focuses on signup and billing; these are **additional recommended setup practices**.

1. Enable strong authentication and **MFA for the root user**; secure its recovery methods.
2. Avoid using the root user for routine labs. Use identity-center/federated access or an appropriately permissioned administrative identity.
3. Restrict permission grants and avoid public exposure of servers by default.
4. Keep secrets and account identifiers out of code, screenshots, and public repositories.
5. Do not create access keys for the root account.

Reference: [AWS IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

## 5. Inspect billing and usage

1. Open the **AWS Billing and Cost Management** console.
2. Examine **Bills**, **Cost Explorer** (when available), **Free Tier/credits**, and current usage.
3. Create a **budget and alert** suitable for your lab spending tolerance. Alerts provide warnings; they are not a universal hard spending cap.
4. Check the estimated charges before creating each EC2 instance, EBS volume, public IPv4 address, S3 bucket or Kubernetes cluster.
5. Review resource costs regularly and check **all regions** for resources left behind.

References: [AWS Pricing](https://aws.amazon.com/pricing/), [AWS Free Tier usage](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html), [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/).

## 6. Cleanup checklist for future exercises

- Terminate unused **EC2 instances** (stopping may leave billable EBS volumes or other attached resources).
- Delete unnecessary **EBS volumes**, snapshots, load balancers, public IP allocations and other networking resources as appropriate.
- Empty and delete **S3 buckets** you no longer need; review object versions where versioning was enabled.
- Delete **EKS clusters** and their associated resources after Kubernetes labs.
- Check the Billing console again; cost reporting can lag behind usage.

## 7. Troubleshooting

| Problem | First check |
|---|---|
| Signup blocked | Verify email/phone details, card verification and any regional requirements. |
| Cannot access a course service | Confirm account-plan restrictions and whether advanced features are activated. |
| Unexpected charges | Inspect Bills/Cost Explorer by service and region; look for storage, networking and unused resources. |
| Free Tier label absent | Confirm resource type, account-plan eligibility, region and current AWS offer. |
| Login issues | Use the correct root-user/identity sign-in method and recovery process. |

## Key takeaways

- AWS needs a real account and billing verification for most practical infrastructure use cases.
- The tutor recommends **advanced signup** for broad course service access.
- The lecture's original **12-month Free Tier** description should not be assumed to reflect the newer signup program.
- **EC2, S3 and future EKS resources require cost awareness** even when an account has promotional credits.
- **Delete lab resources** promptly to minimize unexpected charges.

## Official reading

- [AWS advanced account registration](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Free and Paid account plans](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)
