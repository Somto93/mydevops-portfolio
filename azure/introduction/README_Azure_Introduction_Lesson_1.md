# Introduction to Microsoft Azure — Lesson 1 (AWS-equivalent)

> **Learning objective:** Recreate the concepts taught in TechWorld with Nana's *Introduction to AWS* (Part 1) using **Microsoft Azure**. This is a **parallel Azure lesson**, not content claimed to have been taught by the AWS tutor.

## Learning objectives

- Understand Azure as a platform of cloud services rather than a single tool.
- Identify the Azure equivalents of core AWS compute, storage, networking, identity, and container services.
- Explain Azure's organizational hierarchy and geographical placement model.
- Explore the Azure Portal without deploying chargeable infrastructure.

## 1. What is Azure?

**Microsoft Azure** is a cloud platform with services for virtual machines, networks, storage, databases, identity, containers, and more.

The same principle applies as in the AWS lesson: **focus on the services your work requires**. For a DevOps or cloud engineering workflow that hosts an application in containers, begin with compute, networking, storage, identity and access control, and container management.

## 2. Map AWS services to Azure

| AWS concept | Azure service(s) | Important difference |
|---|---|---|
| Amazon EC2 | **Azure Virtual Machines** | Both provide configurable VMs for app hosting |
| Amazon S3 | **Azure Blob Storage** | Both provide object storage; Azure uses storage accounts and containers |
| Amazon VPC | **Azure Virtual Network (VNet)** | VNets define network address space/subnets; **Network Security Groups (NSGs)** filter traffic |
| AWS IAM | **Microsoft Entra ID + Azure RBAC** | Entra ID manages identities; Azure RBAC assigns resource-management permissions at scopes |
| Amazon ECR | **Azure Container Registry (ACR)** | Stores OCI/Docker container images |
| Amazon EKS | **Azure Kubernetes Service (AKS)** | Managed Kubernetes clusters |
| Amazon RDS | **Azure Database for PostgreSQL / Azure Database for MySQL** | Managed database services; you can also self-host on an Azure VM |
| Amazon EBS (block storage) | **Azure Managed Disks** | Appropriate for VM-attached persistent disks |

These are *functional analogues*, not identical services.

## 3. Azure organization and deployment hierarchy

AWS introduces **account → Region → Availability Zone**. Azure separates **resource management hierarchy** from **geography**.

### A. Management hierarchy

```text
Microsoft Entra tenant (identity directory)
└── Root management group / optional child management groups
    └── Azure subscription (billing + resource boundary)
        └── Resource group (logical management container)
            ├── Virtual machine
            ├── Virtual network
            ├── Network security group
            └── Storage account
```

- **Microsoft Entra tenant:** Identity directory; users and service principals may authenticate to Azure.
- **Management group:** Organizes subscriptions and centralizes governance/policy at scale.
- **Subscription:** Boundary for billing, quotas and resource administration.
- **Resource group:** Logical container for managing related Azure resources throughout their lifecycle.
- **Resource:** A VM, VNet, storage account, NSG, and so on.

**Azure RBAC** can assign roles at the management-group, subscription, resource-group, or individual-resource level. Permissions typically inherit down from broader scopes.

### B. Geographic hierarchy

```text
Azure geography
└── Azure Region
    ├── Availability Zone 1 (where supported)
    ├── Availability Zone 2 (where supported)
    └── Availability Zone 3 (where supported)
```

A **Region** is a deployment location. Regions that support **Availability Zones** offer physically separate locations within that Region for supported zonal or zone-redundant services. Not every service supports every zone in every Region.

**Don't confuse geography with governance:** An Azure resource group has a metadata location, but the resources in it can be deployed in different Regions where supported.

## 4. How this relates to Azure platform engineering

Imagine deploying a Node.js application:

```text
Microsoft Entra ID + Azure RBAC
             |
 Azure subscription / resource group
             |
       Azure Virtual Network
             |
        Azure VM + NSG
             |
        Docker container
             |
 Managed Disk for VM data (when applicable)

Azure Container Registry stores your Docker image.
Azure Blob Storage can hold uploaded files and backups.
Azure Monitor can later collect metrics and logs.
```

This is a **conceptual architecture**, not a deployment performed in the AWS lesson.

## 5. Azure practical: explore services without creating resources

You can complete this introductory exercise without provisioning a VM or creating chargeable services.

1. Visit [Azure Portal](https://portal.azure.com/) and sign in to an Azure account with subscription access.
2. Search for **Subscriptions**. Open your subscription and observe its name and subscription ID (do not publish IDs or other account identifiers).
3. Search for **Resource groups**. Observe existing resource groups; no need to create one yet.
4. Search for **Virtual machines** and identify where a VM would be created.
5. Search for **Virtual networks**, then **Network security groups**. Notice that the network and network firewall rules are separate Azure resources.
6. Search for **Storage accounts**; Blob Storage is accessed within a storage account.
7. Search for **Microsoft Entra ID** and **Access control (IAM)** on a resource. Observe the difference between identity management and Azure role assignments.
8. Search for **Container registries** and **Kubernetes services**. These correspond broadly to ECR and EKS.
9. On resource-creation pages, inspect the **Region** selector but **do not click Create** during this introductory exercise.

### Optional Azure CLI exploration

If you have the Azure CLI installed, you can inspect your account context without creating billable resources:

```bash
az login
az account show --output table
az account list --output table
az group list --output table
az account list-locations --output table
```

**Privacy reminder:** Do not publish CLI output containing subscription identifiers or account information in your GitHub README.

## 6. Costs and cleanup

- Viewing services in the Portal and running the listing commands above does not by itself provision chargeable cloud infrastructure.
- Creating VMs, managed disks, registries, databases, and public IPs can create costs. For later exercises, check service prices and set budgets/alerts before deploying.
- No resource cleanup is necessary if you only complete the exploration in Section 5.

## 7. Knowledge check

1. What is the difference between a Microsoft Entra tenant and an Azure subscription?
2. Where would you assign a role so it applies to everything in a resource group?
3. What is the difference between a VNet and an NSG?
4. Which Azure services correspond to AWS EC2, S3, ECR and EKS?
5. What is the difference between a management group and an Availability Zone?

## 8. Key takeaways

- Azure is a **collection of services**; learn the essentials first.
- Start with **VMs, VNets, NSGs, Blob Storage, Entra ID, RBAC, ACR, and AKS**.
- Understand both **management scopes** and **geographical placement**.
- AWS account-to-Azure subscription comparisons are useful, but Azure also has **tenants, management groups and resource groups**.

## 9. Official documentation

- [Azure Resource Manager: organization and resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure RBAC scopes](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
- [Azure management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure regions and availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Azure Portal](https://portal.azure.com/)

---

**Next:** As the AWS tutor demonstrates account setup, virtual servers, IAM, networking, or storage, add a corresponding *hands-on* Azure lesson with the same learning objective.
