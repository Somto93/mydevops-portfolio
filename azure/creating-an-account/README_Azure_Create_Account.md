# Microsoft Azure — Creating an Account, Subscription and Cost Controls

> Parallel practical to TechWorld with Nana's **Creating an AWS Account** lesson.  
> Azure-specific guidance verified on **1 January 2027**; not presented as material taught by the AWS tutor.

## Learning objectives

- Create/sign into a Microsoft account and set up an Azure subscription.
- Understand the relationship between **Microsoft Entra tenant**, **Azure subscription**, **resource group**, and **resources**.
- Learn Azure's current free offer and cost exposure.
- Set up account security, budgeting, and a disposable lab resource group.

## 1. AWS lesson mapped to Azure

| Tutor's AWS topic | Azure counterpart | Important difference |
|---|---|---|
| AWS account registration | Microsoft identity + Azure subscription | Identity/tenant and billing subscription are separate concepts in Azure. |
| AWS Free Tier | Azure free account / trial and free-service allowances | Different credit periods, service eligibility and billing rules. |
| EC2 | Azure Virtual Machines | VM SKU, disks, IPs and bandwidth have distinct costs. |
| S3 | Azure Blob Storage | Object storage is provided through a storage account/container. |
| AWS IAM | Microsoft Entra ID + Azure RBAC | Sign-in identities and Azure resource permissions are separate layers. |
| AWS billing controls | Microsoft Cost Management + Budgets | Budgets issue notifications; generally do not stop deployment or spending. |
| Removing lab infrastructure | Delete Azure resource group | Group deletion removes contained resources but requires checking for assets elsewhere. |

## 2. How Azure is organized

```text
Microsoft identity / Entra tenant
└── Azure subscription (billing and resource access boundary)
    └── Resource group (logical lifecycle container)
        ├── Virtual machine
        ├── Managed disk
        ├── Virtual network
        └── Storage account
```

A tenant can be associated with multiple subscriptions, and subscriptions contain resource groups and resources. They are **not** identical to an AWS account.

## 3. Create an Azure account and subscription

1. Go to the official [Azure free-account page](https://azure.microsoft.com/free/) or [Azure account purchase options](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account).
2. Select **Start free** if eligible, or review the **pay-as-you-go** option. Do not assume you qualify for a new-customer offer if you previously received one.
3. Sign in with an existing Microsoft account or create one. Complete the required authentication.
4. Provide accurate identity, contact and payment-verification details as prompted. Microsoft may ask for a payment card; signup options vary by market.
5. Read the offer summary, credit expiration, permitted services and what happens at credit exhaustion before accepting terms.
6. Complete signup, open the [Azure Portal](https://portal.azure.com/), and search for **Subscriptions**.
7. Confirm your subscription exists and is active; note its **display name** and **offer type**. Avoid committing subscription IDs or billing details into public sample repositories.

If a free offer is unavailable, Azure may present other subscriptions or verification flows. Follow the actual portal information for your account.

## 4. Azure free offer: what to expect

Microsoft's published new-customer offer includes **$200 in credit for the first 30 days** for eligible Azure free accounts, plus specified free monthly quantities for selected services (including some 12-month and always-free allowances). Eligibility and service limits vary.

When the credit period or balance ends, an eligible free account may require conversion to **pay-as-you-go** to keep using services. Under pay-as-you-go, usage outside free allowances is billable. Existing deployed resources may continue to generate charges after an upgrade.

Always check: [Azure free account](https://azure.microsoft.com/free/), [Azure account pricing/signup details](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account), and [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/).

### Cost risks in the upcoming labs

- **Azure VM:** compute usage and instance size.
- **Managed disks:** can cost money independently of VM running status.
- **Public IPv4, networking and traffic:** can incur charges depending on configuration.
- **Azure Blob Storage:** bytes stored, data operations and transfers.
- **AKS later:** cluster-related VM nodes, disks, load balancers, networking and possibly tier charges; do not assume the entire setup is free.

## 5. Secure the new account

1. Enable **multifactor authentication** for your sign-in identity.
2. Verify you are operating in the correct Microsoft Entra tenant and Azure subscription.
3. Use **Azure RBAC** for resource authorization; apply least privilege and avoid long-lived secrets.
4. For automation, prefer **managed identities** or workload federation over embedded passwords and client secrets wherever supported.
5. Avoid publishing tenant IDs, resource IDs, subscription IDs, access keys or connection strings in public learning repositories.

Official background: [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) and [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/entra/identity/).

## 6. Create an Azure budget (Portal)

1. In the [Azure Portal](https://portal.azure.com/), open **Subscriptions** and select your subscription.
2. Select **Cost Management → Budgets** (exact navigation may vary), then **Add**.
3. Set a name such as `devops-labs-monthly`, a monthly reset period, an appropriate amount and expiration.
4. Add email notifications at thresholds such as **50%, 80% and 100%**, and consider forecast alerts if supported.
5. Save and monitor **Cost Analysis** and any remaining free credit.

**Important:** A budget is generally **an alerting tool, not a hard cap or automatic kill switch**. Cost data may take time to appear. Reference: [Create Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets).

## 7. First hands-on exercise: make a disposable resource group

A resource group is a useful organizational unit for Azure labs. Creating an empty resource group normally does not incur a separate charge, though resources placed inside it can.

### Azure Portal method

1. Search for **Resource groups** in the Azure Portal.
2. Click **Create**.
3. Select your new subscription.
4. Enter resource group name: `rg-devops-training`.
5. Select an appropriate region for the resource-group **metadata** (this does not force every contained resource into that region).
6. Select **Review + create → Create**.
7. Confirm the resource group appears in the list.

### Azure CLI alternative (optional)

Install or open [Azure Cloud Shell](https://shell.azure.com/) and run:

```bash
az login
az account list --output table
az account set --subscription "YOUR_SUBSCRIPTION_NAME_OR_ID"
az group create --name rg-devops-training --location australiaeast
az group show --name rg-devops-training --output table
```

`australiaeast` is an example location, not a recommendation to deploy all services there. Choose based on latency, availability and cost. Cloud Shell itself may require storage or other resources depending on session setup.

### Cleanup

When the lab resource group is no longer needed, verify all its contents first, then delete it from the portal, or use:

```bash
az group delete --name rg-devops-training --yes
```

**Warning:** This deletes the group and contained resources. Confirm the group is dedicated to disposable learning resources before executing.

## 8. Troubleshooting

| Problem | What to check |
|---|---|
| No subscription visible | Correct signed-in account/tenant and whether signup completed. |
| Signup verification fails | Local eligibility, payment verification and Microsoft signup messages. |
| Cannot create VM | Subscription restrictions, quotas, regional SKU availability and RBAC. |
| Costs exceed expectation | Disk, IP, network, storage and orphaned resources; use Cost Analysis. |
| Budget alert didn't stop resources | Budgets warn rather than hard-stop usage; remove resources manually. |
| Resource group deletion fails | Resource locks, dependency issues, active deployments, or RBAC. |

## 9. Learning checkpoints

- [ ] Signed into Azure Portal with MFA.
- [ ] Confirmed active subscription and offer type.
- [ ] Checked credit/free eligibility and expiration.
- [ ] Configured budget notifications.
- [ ] Created `rg-devops-training`.
- [ ] Identified how to delete the lab resource group safely.
- [ ] Understood that an Azure subscription is not exactly equivalent to an AWS account.

## Official reading

- [Create an Azure free account](https://azure.microsoft.com/free/)
- [Azure account plans and prices](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account)
- [Azure Portal](https://portal.azure.com/)
- [Microsoft Cost Management budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Azure resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)
