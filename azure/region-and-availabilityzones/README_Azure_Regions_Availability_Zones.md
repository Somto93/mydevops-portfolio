# Microsoft Azure Regions and Availability Zones

> **Azure learning track — parallel to the AWS Regions and AZs lesson**  
> This README teaches the corresponding Azure concepts and adds a safe, practical Azure Portal / CLI walkthrough. The tutor's lecture covered AWS, not these Azure procedures.

## Learning objectives

- Explain how Azure Regions affect deployment location and performance.
- Distinguish Azure Availability Zones from Regions.
- Understand zonal, zone-redundant, and multi-region deployments.
- Select a Region using Azure Portal and Azure CLI.
- Compare Azure's model with AWS and assess reliability and cost considerations.

## 1. What is an Azure Region?

An **Azure Region** is a geographic area containing one or more data centers linked through low-latency networking. Most Azure resources, such as virtual machines and virtual networks, are created in a selected Region.

A Region can help you place applications closer to users, meet data residency requirements, and select the services and VM sizes you need.

**Example:** For users mainly in Western Europe, an Azure European Region may be preferable to a distant American Region, depending on business needs and supported services. A company with engineers in Australia and customers in Southeast Asia may choose an Asian Region for customer-facing workloads.

## 2. What is an Azure Availability Zone?

**Availability Zones** are physically separated groups of data centers within an Azure Region, designed with independent power, cooling, and networking.

Many — but not all — Azure Regions support Availability Zones. In supported Regions, Azure typically provides three zones. Confirm both Region and resource/SKU support before provisioning.

```text
Azure tenant
  └── Azure subscription
       └── Resource group (logical management container)
            └── Azure Region (for deployed resources)
                 ├── Availability Zone 1
                 ├── Availability Zone 2
                 └── Availability Zone 3
```

**Scope clarification:** A resource group is a logical management container; its own metadata location is not a physical enclosure for all resources. Resources in one resource group can be in different Regions.

## 3. Zonal versus zone-redundant resources

| Deployment type | Meaning | Example |
| --- | --- | --- |
| **Zonal** | A resource is placed in a particular Availability Zone | A VM deployed to Zone 1 |
| **Zone-redundant** | The service distributes or replicates across zones | A supported zone-redundant Azure service or storage configuration |
| **Regional / nonzonal** | No explicit zone placement for that resource | A regional resource without zone selection |
| **Multi-region** | Workload components are deployed in multiple Azure Regions | A disaster recovery setup across two Regions |

**Important:** Deploying one VM in Zone 1 does not automatically create a duplicate in Zone 2. To survive a zone outage with a VM-based application, you typically need multiple instances across zones, suitable load balancing, and data resilience.

## 4. Compare the tutor's AWS concepts to Azure

| Tutor's AWS concept | Microsoft Azure | Important nuance |
| --- | --- | --- |
| AWS Region | Azure Region | Both are geographic choices; supported services and capacity vary |
| AWS Availability Zone | Azure Availability Zone | Both are separated infrastructure locations within a Region |
| EC2 instance | Azure Virtual Machine | VM size and zone support must be checked |
| Multi-AZ EC2 architecture | Multiple Azure VMs across zones / VM Scale Sets | Application redundancy must be configured |
| Multi-region application | Multi-region Azure workload | May use Azure Front Door / Traffic Manager and suitable data replication |
| AWS account | Azure subscription (within Entra tenant) | Not a perfect one-to-one mapping |

## 5. Choosing a Region: real engineering criteria

1. **Latency:** Where do your application's users live?
2. **Residency and compliance:** Where may customer data be stored and processed?
3. **Service availability:** Are the required services, VM SKUs, and availability zones supported?
4. **Disaster recovery:** Do you need to survive zone failures, region failures, or both?
5. **Pricing and quotas:** Check VM costs, outbound data transfer, quotas, and subscriptions.
6. **Dependencies:** Consider where databases, private networks, and external services operate.

Do not assume the geographically nearest Region is automatically the cheapest or always the fastest.

## 6. Practical A — Explore Regions in Azure Portal (no resources created)

1. Open [Azure Portal](https://portal.azure.com/) and sign in.
2. Search for **Virtual machines** and choose **Create → Azure virtual machine**, but **do not submit the deployment**.
3. Select a subscription and review the **Region** dropdown.
4. Compare regions relevant to your users, for example **West Europe**, **North Europe**, **Australia East**, or **Southeast Asia**, where available to your subscription.
5. Review the **Availability options** and **Availability zone** fields. The choices depend on Region and VM size.
6. Cancel the creation wizard without deploying anything.

**Verification:** You should be able to explain why an application for European customers might be placed in a European Region, and identify whether zone selection is offered for your intended VM.

## 7. Practical B — Inspect Regions with Azure CLI (read-only)

Install Azure CLI if it is not already present: [Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

```bash
# Sign in interactively
az login

# Show subscriptions and select your intended subscription if needed
az account list --output table
az account set --subscription "<SUBSCRIPTION_ID_OR_NAME>"

# List accessible Azure regions
az account list-locations --output table

# Query examples by Azure region name
az account list-locations \
  --query "[?name=='westeurope' || name=='northeurope' || name=='australiaeast'].[name,displayName]" \
  --output table

# See your selected subscription
az account show --query "{subscription:name,id:id,tenantId:tenantId}" --output table
```

`az account list-locations` lists locations available to the subscription, not proof that every VM SKU is deployable in every zone. Validate zone/SKU availability separately.

### Optional: inspect VM SKU restrictions

```bash
# Read-only; may return substantial output
az vm list-skus --location westeurope --resource-type virtualMachines --all --output table
```

Consult Azure documentation for the specific VM SKU and Availability Zone support. No Azure resource deployment is necessary to complete the introductory exercise.

## 8. Architecture examples

### Single-zone deployment

```text
Users → Single Azure VM (Zone 1)
```

Simple, but the VM and zone are potential failure points.

### Highly available multi-zone deployment

```text
               ┌── VM A (Zone 1) ──┐
Users → Load Balancer              ├── Application services
               └── VM B (Zone 2) ──┘
```

A valid implementation also needs healthy backends, correct network design, replicated or recoverable data, and an appropriate load-balancing configuration.

### Multi-region deployment

```text
Users → Global routing layer
          ├── Primary Region: app + data
          └── Secondary Region: app + recovery data
```

Multi-region designs introduce complexity and additional cost. Consider recovery objectives, failover procedures, and replication lag.

## 9. Reliability considerations

- Availability Zones are not a substitute for backups.
- If you require zone-failure protection, use multiple application instances and zone-resilient dependent services.
- Multi-region deployments are a separate decision from multi-zone deployments.
- Verify how Azure Storage redundancy options such as LRS, ZRS, GRS, and GZRS apply to the particular storage account and Region.
- Azure Region pairs may assist some disaster recovery designs, but do not assume automatic failover for every service.

## 10. Cost and cleanup

**The Portal exploration and read-only CLI commands above do not create billable resources.**

If you later deploy VMs, public IPs, load balancers, disks, and cross-zone/region traffic, review the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) and set a budget. A stopped-but-allocated VM and attached resources can still incur charges depending on state and resource type.

If you make a disposable demo resource group in a later exercise, delete it only after confirming that it contains no resources you need:

```bash
# DESTRUCTIVE example for a disposable LAB resource group only
# az group delete --name "<YOUR_DEMO_RESOURCE_GROUP>" --yes --no-wait
```

## 11. Knowledge checks

1. What is the difference between an Azure Region and an Availability Zone?
2. How is an Azure resource group different from an Availability Zone?
3. Does deploying one VM to Zone 1 automatically replicate it to Zone 2?
4. Which Azure services or architecture choices could support an application spread across zones?
5. When would a multi-region design be justified?

## Official references

- [Azure Regions](https://learn.microsoft.com/en-us/azure/virtual-machines/regions)
- [What are Azure Availability Zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Azure Virtual Machines availability options](https://learn.microsoft.com/en-us/azure/virtual-machines/availability)
- [Azure Well-Architected: Regions and Availability Zones](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/regions-availability-zones)
- [Azure CLI reference](https://learn.microsoft.com/en-us/cli/azure/)

---

**Summary:** Azure Regions let you place applications near users; Availability Zones provide fault-isolation choices within supported Regions. Design application and data resilience explicitly rather than assuming it happens automatically.
