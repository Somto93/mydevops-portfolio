# Microsoft Azure: Managing Users, Groups, Roles and Permissions

> **Azure hands-on companion to TechWorld with Nana's AWS IAM introduction.** This is an independently developed Azure lesson, **not content taught by the AWS tutor**.

## Learning objectives

- Explain Microsoft Entra ID and Azure role-based access control (Azure RBAC).
- Understand tenant, subscription, resource group and resource-level permission scopes.
- Create a test user and security group in Microsoft Entra ID (subject to your tenant's permissions and licensing).
- Assign an Azure role to a group at a resource-group scope.
- Sign in to Azure CLI interactively; understand how applications use managed identities.
- Follow least-privilege, MFA and cleanup practices.

## 1. AWS-to-Azure concept map

| AWS concept | Azure concept | Important difference |
|---|---|---|
| AWS account root user | No exact single counterpart | Azure separates tenant identity administration from subscription/billing administration |
| IAM users | Microsoft Entra users | Directory identities can sign in to Azure |
| IAM user groups | Microsoft Entra security groups | Group membership can simplify Azure RBAC assignments |
| IAM permissions policies | Azure RBAC role definitions and role assignments | Azure RBAC roles are bound to particular scopes |
| IAM roles assumed by workloads | Azure managed identities + RBAC | Workloads obtain tokens without storing long-lived credentials |
| AWS CLI credentials | `az login`, federated identity or managed identity | Azure CLI supports interactive and non-interactive sign-in |

**Two systems matter:** Microsoft Entra roles administer the **directory**; Azure RBAC roles administer **Azure resources**. An Entra **Global Administrator** is not automatically an **Owner** of every Azure subscription.

## 2. Azure hierarchy and access scopes

```text
Microsoft Entra tenant (directory)
  └── Management group (optional)
       └── Subscription
            └── Resource group
                 └── Resource (VM, storage account, etc.)
```

Azure RBAC assignments can be scoped at **management group**, **subscription**, **resource group**, or **resource**. Inheritance flows downward to child resources. Grant access at the **narrowest useful scope**.

### Built-in roles to know

| Role | Typical capability | Limitation |
|---|---|---|
| Reader | View Azure resources | No resource modification |
| Contributor | Manage resources | Cannot ordinarily assign Azure RBAC permissions |
| Owner | Manage resources and role assignments | Very broad; avoid for ordinary engineers |
| Role Based Access Control Administrator | Manage Azure role assignments | Scope-limited; purpose-built for permissions management |
| Virtual Machine Contributor | Manage Azure VMs | Narrower than subscription-wide Contributor |

## 3. Prerequisites

- An Azure tenant and an active subscription.
- Appropriate directory permissions to create users/groups (depending on tenant configuration).
- Permissions such as **Owner** or **Role Based Access Control Administrator** at the target scope to create RBAC assignments.
- Azure Portal access at [portal.azure.com](https://portal.azure.com).
- Optionally use [Azure Cloud Shell](https://shell.azure.com) or install [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

> A free/trial tenant may restrict user creation, group administration or role assignment. Use an account with the required permissions; don't grant yourself broad roles solely to bypass controls.

## 4. Practical A — Create an Entra test user

1. Open the **Azure Portal** and search for **Microsoft Entra ID**.
2. Open **Users → New user → Create new user** (wording may vary).
3. Provide a test username in your tenant's domain, e.g. `devops-trainee@YOUR_TENANT.onmicrosoft.com`.
4. Enter the display name `DevOps Trainee`, set appropriate account properties, and review the password/first-sign-in options.
5. Select **Review + create** or **Create**, depending on the interface.
6. Verify that the user appears in **Users**.
7. Do not share a temporary password in chat, screenshots or Git repositories. Configure appropriate MFA/Conditional Access policies if available.

### Why create a separate user?

A dedicated identity allows different engineers to sign in individually instead of sharing an administrator account. It also makes audit records and access reviews more meaningful.

## 5. Practical B — Create a security group and add the user

1. In **Microsoft Entra ID**, select **Groups → New group**.
2. Choose **Security** as the group type.
3. Set the name to `DevOps-Lab-Readers` and optionally add a description.
4. Add `DevOps Trainee` as a member.
5. Create the group and verify membership in **Groups → DevOps-Lab-Readers → Members**.

The group will receive permissions in the next exercise. Changing group membership can then grant or remove inherited access without editing each user's RBAC role assignment.

## 6. Practical C — Create a resource group

A resource group is a useful low-cost management boundary. Creating an empty resource group does not itself provision a billable VM or storage account.

**Azure Portal:** Open **Resource groups → Create**. Select your subscription, use `rg-iam-learning`, choose a suitable region, then **Review + create**.

**Azure CLI alternative:**

```bash
az login
az account list --output table
az account set --subscription "YOUR_SUBSCRIPTION_ID"
az group create --name rg-iam-learning --location australiaeast
```

Use a region appropriate to your account if you prefer something other than `australiaeast`.

## 7. Practical D — Assign Reader to the security group

1. In the Azure Portal, open **Resource groups → rg-iam-learning**.
2. Select **Access control (IAM)**.
3. Select **Add → Add role assignment**.
4. Choose **Reader** and proceed to **Members**.
5. Select **User, group, or service principal**, then choose `DevOps-Lab-Readers`.
6. Review and assign the role.
7. In **Access control (IAM) → Role assignments**, confirm the group has **Reader** at the resource group scope.

This assignment gives group members read access to that resource group and its resources; it does **not** give subscription-wide administration.

### Optional Azure CLI role assignment

Only run this if your account has role-assignment permissions. Replace the placeholders with actual IDs:

```bash
SUBSCRIPTION_ID="YOUR_SUBSCRIPTION_ID"
GROUP_OBJECT_ID="YOUR_ENTRA_GROUP_OBJECT_ID"
SCOPE="/subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-iam-learning"

az role assignment create \
  --assignee-object-id "$GROUP_OBJECT_ID" \
  --assignee-principal-type Group \
  --role Reader \
  --scope "$SCOPE"

az role assignment list \
  --scope "$SCOPE" \
  --output table
```

The portal method may be easier for your first exercise.

## 8. Azure CLI authentication versus AWS access keys

Use interactive sign-in for human users:

```bash
az login
az account show --output table
az group list --output table
```

Azure CLI obtains authentication tokens using the signed-in identity. **Don't commit tokens or Azure CLI credential files** to source control.

For Jenkins or Azure-hosted applications, prefer a **managed identity** or **workload identity federation** instead of embedding a client secret in a pipeline. A managed identity is assigned an Azure RBAC role at the resource scope it needs; for example, `AcrPush` on one Azure Container Registry for image publishing.

## 9. Practical E — Understand managed identity (conceptual)

Example architecture:

```text
Azure VM with system-assigned managed identity
           │ requests token
           ▼
      Microsoft Entra ID
           │ token authorizes actions via Azure RBAC
           ▼
   Azure Storage or Azure Container Registry
```

In a later compute exercise, you can enable a system-assigned managed identity on an Azure VM and assign it a narrow data-plane permission to an Azure resource. That requires provisioning extra resources and may incur charges, so this introduction explains the design without deploying a VM.

## 10. Verification and troubleshooting

| Issue | What to check |
|---|---|
| Can't create a user | Required Entra directory role, tenant policy and licensing |
| **Add role assignment** disabled | Missing RBAC role-assignment permission at the resource group scope |
| User sees **Access denied** | Correct tenant, subscription, group membership and RBAC scope; allow time for propagation |
| `az login` uses wrong tenant | `az account list`, select the intended subscription and tenant |
| Application lacks access | Managed identity enabled and correctly assigned the narrow required Azure role |

## 11. Cleanup

Remove the lab permissions and user/group only if you created them for this exercise and they aren't being used elsewhere:

1. Go to **rg-iam-learning → Access control (IAM)** and remove the test Reader assignment.
2. Delete `rg-iam-learning` if empty and no longer needed.
3. In Entra ID, remove the test group and test user if no longer required.

Optional CLI command to delete the **resource group only**:

```bash
az group delete --name rg-iam-learning --yes
```

**Caution:** Deleting a resource group also deletes any resources inside it; confirm its contents first.

## 12. AWS and Azure differences to remember

- AWS IAM has account-level identity objects and trust-based roles; Azure has a tenant directory plus subscriptions and scope-specific RBAC role assignments.
- Azure **Owner** at resource-group scope is not the same as an Entra **Global Administrator**.
- For workloads, both cloud providers support credential-free or short-lived access patterns; Azure managed identities are a primary option for supported Azure-hosted workloads.
- Use **groups** for shared human permissions and **narrow scopes** for assignments.

## Official references

- [Assign Azure roles with the Portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal)
- [Assign Azure roles with Azure CLI](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-cli)
- [Azure RBAC role assignment steps](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-steps)
- [Create a user in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/add-users)
- [Managed identities overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
