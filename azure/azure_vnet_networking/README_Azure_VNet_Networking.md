# Azure Virtual Network (VNet) — Managing Private Networks

> **Microsoft Azure practical companion to the AWS VPC lecture**  
> This is an independently developed Azure learning exercise, **not** content taught by the AWS tutor. It mirrors the networking concepts: a regional private network, subnets, private and public connectivity, and traffic controls.

## Learning objectives

- Explain how an Azure **Virtual Network (VNet)** provides a private IP address space in a Region.
- Create and inspect an Azure VNet containing frontend and backend subnets.
- Use **Network Security Groups (NSGs)** to control network traffic.
- Understand when public IP addresses, routing, and **Azure NAT Gateway** are needed.
- Clean up cloud resources safely after testing.

## 1. AWS-to-Azure concept mapping

| AWS | Azure | Key difference |
|---|---|---|
| Virtual Private Cloud (VPC) | **Virtual Network (VNet)** | Both are private, regional networks. |
| VPC CIDR | VNet address space | Both define private IP ranges. |
| Subnet in an Availability Zone | VNet subnet | Azure subnets are **regional** and may contain resources in multiple zones. |
| EC2 | Azure Virtual Machine | Similar compute role. |
| Security Group | Network Security Group (NSG) | NSGs have allow/deny rules and can apply to subnet or network interface. |
| Network ACL (NACL) | No exact one-to-one | NSG offers subnet filtering, but it is **stateful**, unlike AWS NACL. |
| Internet Gateway | Azure public IP / internet routing model | No customer-attached IGW service directly equivalent to AWS IGW. |
| NAT Gateway | Azure NAT Gateway | Provides explicit outbound internet connectivity for associated subnets. |
| VPC route table | Azure route table / User-Defined Routes (UDRs) | Azure also provides system routes. |

**Important:** Do not map the AWS public/private subnet labels mechanically to Azure. Azure internet exposure depends on resource public endpoints, routes, NSGs, and outbound settings. Azure also supports a **private subnet** setting that disables default outbound access; for modern deployments, use explicit outbound connectivity if needed.

## 2. Sample architecture

```mermaid
flowchart TB
    Internet((Internet)) --> PIP[Public IP or public load balancer]
    subgraph AZ["Azure Region — illustrative"]
      subgraph VNET["VNet vnet-devops-lab — 10.20.0.0/16"]
        FE["snet-frontend — 10.20.1.0/24\nWeb VM or app frontend"]
        BE["snet-backend — 10.20.2.0/24\nPrivate database VM"]
        FE -->|Private IP traffic| BE
      end
    end
    PIP --> FE
    NSG1["Frontend NSG"] -.rules.-> FE
    NSG2["Backend NSG"] -.rules.-> BE
```

> This is a **design illustration**. Creating only the VNet, subnets and NSGs below does **not** deploy VMs, public IPs, load balancers or databases.

## 3. Plan the IP addresses

| Resource | Example value |
|---|---|
| Resource group | `rg-devops-network-lab` |
| Region | `australiaeast` (change as needed) |
| VNet | `vnet-devops-lab` |
| VNet address space | `10.20.0.0/16` |
| Frontend subnet | `snet-frontend` — `10.20.1.0/24` |
| Backend subnet | `snet-backend` — `10.20.2.0/24` |
| NSGs | `nsg-frontend`, `nsg-backend` |

Avoid overlapping address spaces with networks you may later connect through VPN or VNet peering.

## 4. Azure Portal walkthrough

1. Open [Azure Portal](https://portal.azure.com/) and select the intended subscription.
2. Search **Resource groups → Create**. Name the group `rg-devops-network-lab`, choose a Region, then **Review + create**.
3. Search **Virtual networks → Create**. Select the resource group, name the VNet `vnet-devops-lab`, and choose the same Region.
4. On **IP addresses**, set the VNet address space to `10.20.0.0/16`.
5. Create or edit subnets to obtain `snet-frontend` (`10.20.1.0/24`) and `snet-backend` (`10.20.2.0/24`). Remove any overlapping sample subnets if necessary.
6. Review security and outbound connectivity choices, then **Review + create**. For this introductory exercise, do not add Bastion, NAT Gateway, Azure Firewall or VMs; they may incur costs.
7. Open **Network security groups → Create** twice to make `nsg-frontend` and `nsg-backend` in the same Region and resource group.
8. Open each NSG and inspect **Inbound security rules**, **Outbound security rules**, and default rules.
9. In each NSG's **Subnets** association pane, associate `nsg-frontend` with the frontend subnet and `nsg-backend` with the backend subnet.
10. Confirm under the VNet **Subnets** page that both subnets exist and the expected NSGs are linked.

**Do not allow inbound `0.0.0.0/0` access to SSH (22), RDP (3389), or database ports.** When a web workload is deployed later, restrict HTTP/HTTPS ingress to the intended entry point. Use private IPs for back-end communication.

### Security note about default NSG rules

Azure NSGs are **stateful** and have default allow and deny rules. You can override these rules with higher-priority custom rules. Associating an NSG with a subnet does not inherently produce a fully locked-down subnet; always review effective rules for a real deployment.

## 5. Azure CLI walkthrough (optional)

The commands create **only** a resource group, one VNet with two subnets, and two NSGs. Run in Azure Cloud Shell or a locally authenticated Azure CLI.

```bash
az login
az account show --query '{name:name,id:id}' --output table

RG=rg-devops-network-lab
LOCATION=australiaeast
VNET=vnet-devops-lab

az group create --name "$RG" --location "$LOCATION"

az network vnet create \
  --resource-group "$RG" \
  --name "$VNET" \
  --location "$LOCATION" \
  --address-prefixes 10.20.0.0/16 \
  --subnet-name snet-frontend \
  --subnet-prefixes 10.20.1.0/24

az network vnet subnet create \
  --resource-group "$RG" \
  --vnet-name "$VNET" \
  --name snet-backend \
  --address-prefixes 10.20.2.0/24

az network nsg create --resource-group "$RG" \
  --name nsg-frontend --location "$LOCATION"
az network nsg create --resource-group "$RG" \
  --name nsg-backend --location "$LOCATION"

az network vnet subnet update \
  --resource-group "$RG" --vnet-name "$VNET" \
  --name snet-frontend --network-security-group nsg-frontend

az network vnet subnet update \
  --resource-group "$RG" --vnet-name "$VNET" \
  --name snet-backend --network-security-group nsg-backend
```

### Verify

```bash
az network vnet show -g "$RG" -n "$VNET" \
  --query '{name:name,location:location,addressSpace:addressSpace.addressPrefixes}' -o json

az network vnet subnet list -g "$RG" --vnet-name "$VNET" \
  --query '[].{name:name,prefix:addressPrefix,nsg:networkSecurityGroup.id}' -o table

az network nsg list -g "$RG" \
  --query '[].{name:name,location:location}' -o table
```

These commands do not show internet reachability because **no VM or public endpoint has been deployed**.

## 6. Public-facing frontend and private backend: design principles

For a later hands-on application deployment:

- **Frontend:** Place a web VM or service behind an appropriate internet-facing public endpoint (public IP/load balancer/Application Gateway); permit only the required web ports.
- **Backend:** Give the database VM **no public IP**. Restrict its NSG inbound rules to the frontend network or application security group and the required database port.
- **Private communication:** Use private IP addresses or private DNS between application and database.
- **Outbound internet:** If private subnets need package updates or external API calls, configure an **explicit** egress method such as **Azure NAT Gateway**, according to the security design.
- **Routing:** Azure supplies system routes; use UDRs only if you require custom next hops (for example through a network virtual appliance or Azure Firewall).

**Cost caution:** Azure NAT Gateway, Public IP, Bastion, VMs, and Firewall can accrue charges even for test environments. This lesson does not create them.

## 7. Subnet differences: AWS versus Azure

- **AWS:** A subnet belongs to exactly **one Availability Zone**; choose multiple subnets for a multi-AZ application.
- **Azure:** A VNet subnet is a regional logical construct; a zonal VM in that subnet can be placed in a supported zone. Do not equate one subnet with one zone.
- **AWS:** Public subnet means its route table points internet-bound traffic toward an IGW.
- **Azure:** Public exposure is controlled at the resource/network edge and through NSGs and routing; there is no identical customer-managed IGW construct.

## 8. Troubleshooting and verification

| Issue | What to check |
|---|---|
| Azure CLI commands target wrong subscription | Run `az account show`, then `az account set --subscription "SUBSCRIPTION_ID"`. |
| Subnet creation fails | Check that the ranges are inside the VNet range and do not overlap. |
| Unable to associate NSG | Ensure NSG and VNet are in the same Region and compatible subscription. |
| Private VM has no internet access | Check subnet private setting and explicit egress/NAT configuration; do not assume default outbound access. |
| Frontend cannot talk to backend | Confirm routes, private IP/DNS, NSG priority rules and guest OS firewall. |

## 9. Cleanup

**Only after confirming this resource group contains no resources you want to keep:**

```bash
az group delete --name rg-devops-network-lab --yes
```

Deleting the resource group removes all resources within it. Review its contents before running the command.

## 10. Knowledge checks

1. What is the Azure counterpart of an AWS VPC? **Virtual Network (VNet).**
2. Can Azure subnets span availability zones? **They are regional**, unlike AWS AZ-bound subnets.
3. What Azure resource is commonly used to control subnet ingress and egress? **NSG.**
4. Is Azure NSG stateless like AWS NACL? **No, it is stateful.**
5. How can a private backend initiate outbound internet connections without a public IP on each VM? **An explicit outbound solution such as Azure NAT Gateway.**

## Official Microsoft documentation

- [Azure virtual network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Virtual networks and virtual machines](https://learn.microsoft.com/en-us/azure/virtual-network/network-overview)
- [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Azure NAT Gateway overview](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Default outbound access and private subnets](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Azure CLI reference for VNets](https://learn.microsoft.com/en-us/cli/azure/network/vnet)

---

**Teaching distinction:** The AWS tutor did not demonstrate these Azure steps. This companion README adds a practical Azure exercise grounded in analogous networking concepts, while acknowledging architectural differences.
