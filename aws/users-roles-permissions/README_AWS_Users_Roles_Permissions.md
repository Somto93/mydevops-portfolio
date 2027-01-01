# AWS IAM: Managing Users, Groups, Roles and Permissions

> **TechWorld with Nana — AWS lesson notes (Part 1).** This guide records the tutor's demonstration. **Current security guidance** is identified separately where it differs from the original walkthrough.

## Learning objectives

- Explain why AWS Identity and Access Management (IAM) is required.
- Distinguish the AWS account root user, IAM users, groups, roles and policies.
- Follow the tutor's steps for creating an IAM administrator with console access.
- Understand CLI access keys and secure credential handling.
- Recognize why workloads such as EC2, ECS, EKS and Jenkins need scoped permissions.

## 1. Why IAM?

AWS IAM determines **who can access AWS and what actions they can perform on which resources**. For example, a DevOps engineer may need EC2 administration, while an automated image publisher may require only permission to push images to Amazon ECR.

The tutor distinguishes:

| Resource | Purpose | Example |
|---|---|---|
| IAM user | Long-lived identity with console password and/or programmatic credentials | `admin` for the tutorial |
| IAM group | Collection of IAM users inheriting common policies | `DevOps-Team` |
| IAM role | Identity with permissions that a trusted principal can assume temporarily | EC2 workload accessing an S3 bucket |
| IAM policy | JSON document expressing permissions | `AdministratorAccess`, read-only permissions |

**Important nuance:** Roles are not exclusively for AWS services. AWS users, other accounts, and federated identities can assume roles when the trust policy permits it.

## 2. Root versus administrator

An AWS account has a root identity with extensive account-level control. The tutor advises **not using root for routine administration** and creates a separate administrator IAM user instead.

- **Root:** reserved for exceptional account tasks; protect with MFA.
- **IAM administrator:** can administer most AWS resources when assigned `AdministratorAccess`, but is not identical to root and some tasks remain root-only.
- **Least privilege:** routine team members and automation should receive only the permissions they actually need.

> **Current AWS recommendation:** For human access, AWS now recommends **IAM Identity Center and temporary/federated credentials** rather than creating long-lived IAM users and access keys. Follow the IAM-user steps below to understand the tutor's historical demonstration; prefer IAM Identity Center for a new production environment.

## 3. Tutor's practical — Create `admin` IAM user

1. Sign in to the **AWS Management Console** using the account owner/root identity for initial setup.
2. Open **IAM** and choose **Users → Create user**.
3. Set **User name** to `admin`.
4. Enable **AWS Management Console access**. Depending on the current interface, additional choices may appear for IAM Identity Center or an IAM user.
5. Choose an automatically generated temporary password and require password change at next sign-in, if available.
6. In permissions, choose **Attach policies directly**.
7. Select the AWS-managed **`AdministratorAccess`** policy.
8. Optionally add tags (the tutor skips these) and review the user configuration.
9. Create the user and save its console sign-in URL and temporary credentials **securely**. Never commit or upload credential CSV files to GitHub.
10. Sign out of the root session; open the IAM-user sign-in URL, enter the AWS account ID/alias, username `admin` and temporary password.
11. Change the password when prompted and enable MFA for the user.

**Security warning:** `AdministratorAccess` grants very broad access. It is suitable here only as an intentionally privileged lab identity; use narrower permissions for ordinary users and services.

## 4. Console access and programmatic access

| Access type | How authentication works | Typical use |
|---|---|---|
| Console | Interactive sign-in (password, preferably MFA/federation) | AWS UI administration |
| Programmatic | AWS CLI/SDK with temporary credentials or access keys | Terminal tasks and automation |

The tutor creates console access first, then creates an access-key pair as a **separate** step.

### Tutor's access-key demonstration

1. In IAM, open **Users → admin → Security credentials**.
2. Under **Access keys**, choose **Create access key**.
3. Select the **Command Line Interface (CLI)** use case and acknowledge the warning if prompted.
4. Optionally set a description tag; choose **Create access key**.
5. Record the **access key ID** and **secret access key** in a secure secret manager. The secret is generally displayed only once.
6. When the AWS CLI topic begins, use the credentials for CLI configuration if that remains necessary for the lab.

**Do not place keys in source code, Jenkinsfiles, Dockerfiles, READMEs or screenshots.** If exposed, deactivate and rotate the key immediately. New AWS setups should prefer `aws configure sso` with IAM Identity Center or temporary role credentials where practical.

## 5. IAM groups and least privilege

The tutor describes the advantages of managing permissions through groups: if ten DevOps engineers require the same EC2 permissions, assign the appropriate policy to a group rather than repeating it on ten users.

Example conceptual model:

```text
AWS account
├── IAM group: DevOps-Team
│   ├── IAM user: engineer-a
│   └── IAM user: engineer-b
│   └── Attached permissions: selected EC2/VPC actions
└── IAM user: admin
    └── AdministratorAccess (tutor's lab example)
```

In the demonstration, the tutor assigns `AdministratorAccess` **directly** to `admin` because it is a single user. She notes that groups are preferable for shared team permissions.

## 6. IAM roles for AWS services and automation

Roles have both:

1. A **trust policy** defining *who may assume the role*.
2. One or more **permissions policies** defining *what the assumed role may do*.

Example: a service operating an EC2 workload can assume a role whose permissions allow a limited S3 action. ECS and EKS integrations may involve several distinct roles (service, task, execution, cluster or node roles), each with different responsibilities. Do **not** assume one generic role is appropriate for every workload.

For Jenkins, prefer roles and short-lived credentials or federation wherever possible over embedding permanent AWS user access keys. Specific integration is covered in later practical lessons.

## 7. Check your learning

- Why does the tutor create `admin` instead of routinely using root?
- What is the distinction between an IAM user and an IAM role?
- Why might a team use a group?
- Why is `AdministratorAccess` unsuitable for a Jenkins image-push-only identity?
- Why must a secret access key never be added to a repository?

## 8. Troubleshooting

| Symptom | Likely explanation | What to check |
|---|---|---|
| IAM-user sign-in fails | Wrong account ID/alias, username or password | Use the account-specific IAM sign-in URL |
| Access denied creating users | Missing IAM permissions | Check attached policies and permissions boundaries |
| CLI returns `AccessDenied` | Authentication succeeded but actions are unauthorized | Inspect role/user policies and target resource scope |
| CLI returns invalid credentials | Inactive, expired or mistyped credential | Check the selected profile and key status; do not print secret values |
| Unexpected access to broad resources | Overly broad `AdministratorAccess` | Replace with least-privilege policies for non-admin workloads |

## 9. Security checklist

- [ ] Root user secured with MFA and not used routinely.
- [ ] Human access prefers IAM Identity Center and temporary credentials.
- [ ] Privileged identities protected with MFA.
- [ ] AWS permissions are minimal for the user's job.
- [ ] Secrets and exported credentials are stored outside Git.
- [ ] Unneeded access keys and test identities are deleted or disabled.
- [ ] Permission changes are reviewed and auditable.

## Tutor scope versus additional guidance

**The tutor demonstrated:** IAM concepts; root versus admin; users/groups/roles/policies; creating `admin` with `AdministratorAccess`; console login and password reset; creating a CLI access-key pair.

**Additional current guidance in this README:** IAM Identity Center, temporary credentials, MFA, trust policies and least-privilege security recommendations. The tutor has not yet walked through configuring CLI commands or creating workload roles in the provided transcript.

## Official references

- [AWS IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)
- [Create an IAM user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)
- [AWS administrator sign-in security](https://docs.aws.amazon.com/signin/latest/userguide/best-practices-admin.html)
- [IAM Identity Center quick start](https://docs.aws.amazon.com/singlesignon/latest/userguide/quick-start-default-idc.html)
- [AWS IAM MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html)
