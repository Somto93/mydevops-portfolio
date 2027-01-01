# Microsoft Azure Networking: Understanding CIDR Blocks in VNets

> **Azure companion to TechWorld with Nana's AWS CIDR lesson**  
> **Topic:** IPv4 CIDR fundamentals, Azure Virtual Network address spaces, subnet prefixes, and practical address planning.

The AWS tutor demonstrates how CIDR ranges are calculated and split inside an AWS VPC. This README applies **the same mathematics** to **Microsoft Azure Virtual Networks (VNets)**. Azure steps below are **additional practice**, not actions performed by the tutor.

## Table of contents

1. [CIDR fundamentals](#1-cidr-fundamentals)
2. [Calculating network size](#2-calculating-network-size)
3. [Using CIDR in an Azure VNet](#3-using-cidr-in-an-azure-vnet)
4. [Azure-specific IP reservations](#4-azure-specific-ip-reservations)
5. [Worked example: divide a VNet into subnets](#5-worked-example-divide-a-vnet-into-subnets)
6. [Azure Portal practical](#6-azure-portal-practical)
7. [Azure CLI practical](#7-azure-cli-practical)
8. [Real-world subnet design considerations](#8-real-world-subnet-design-considerations)
9. [Troubleshooting and clean-up](#9-troubleshooting-and-clean-up)
10. [Useful IP calculators](#10-useful-ip-calculators)
11. [References](#11-references)

## 1. CIDR fundamentals

**CIDR** means **Classless Inter-Domain Routing**. A block such as `10.10.0.0/16` identifies a network address and a prefix length. IPv4 addresses are **32 bits** long. The prefix fixes the number of network bits; the remaining bits vary within the address block.

```text
10.10.0.0/16
   │       └── 16 network bits; 16 variable bits
   └────────── private IPv4 address range

Range: 10.10.0.0 → 10.10.255.255
```

For `/24`, 24 bits remain fixed and eight can vary. That yields 256 total IPv4 addresses.

```text
10.10.1.0/24
First: 10.10.1.0
Last:  10.10.1.255
```

## 2. Calculating network size

```text
Total IPv4 addresses = 2^(32 - prefix)
```

| Prefix | Total addresses | Normally usable in an Azure subnet* |
|---|---:|---:|
| `/29` | 8 | 3 |
| `/28` | 16 | 11 |
| `/27` | 32 | 27 |
| `/24` | 256 | 251 |
| `/20` | 4,096 | 4,091 |
| `/16` | 65,536 | 65,531 |
| `/32` | 1 | Not an Azure subnet size |

\*Azure generally reserves five IPv4 addresses **per subnet**, so this simplified column is `total − 5` for supported sizes. Some Azure services require additional free addresses, dedicated subnet names or larger prefixes.

## 3. Using CIDR in an Azure VNet

A **VNet** is Azure's logically isolated virtual network. Its **address space** contains one or more CIDR ranges. Each **subnet** is assigned a non-overlapping range inside that VNet address space.

```text
VNet: 10.10.0.0/16
  ├─ frontend-subnet: 10.10.1.0/24
  ├─ backend-subnet:  10.10.2.0/24
  └─ data-subnet:     10.10.3.0/24
```

This is the Azure parallel to allocating subnet CIDRs from an AWS VPC. A VNet is a **regional** resource, while Azure subnets are **not individually tied to one Availability Zone**. Zonal VMs can connect to VNet subnets in the same region.

CIDR ranges help define the IP allocation; they **do not, by themselves, create a firewall**. Use **Network Security Groups (NSGs)**, routing and service configuration to control traffic.

## 4. Azure-specific IP reservations

Azure normally reserves five IPv4 addresses in every subnet:

For `10.10.1.0/24`:

| Address | Azure reservation / interpretation |
|---|---|
| `10.10.1.0` | Network address |
| `10.10.1.1` | Default gateway |
| `10.10.1.2` | Azure-reserved |
| `10.10.1.3` | Azure-reserved |
| `10.10.1.255` | Last address reserved |
| `10.10.1.4`–`10.10.1.254` | Normally assignable addresses (251) |

The **smallest supported Azure IPv4 subnet is `/29`**, which has eight total addresses and three normally usable addresses. Several managed services require larger or specially named subnets; always check the service requirements before planning small ranges.

## 5. Worked example: divide a VNet into subnets

Start with `10.0.0.0/16`, containing **65,536 total** IPv4 addresses. Split it evenly into four `/18` ranges:

```text
10.0.0.0/16
├── 10.0.0.0/18       10.0.0.0–10.0.63.255
├── 10.0.64.0/18      10.0.64.0–10.0.127.255
├── 10.0.128.0/18     10.0.128.0–10.0.191.255
└── 10.0.192.0/18     10.0.192.0–10.0.255.255
```

Each `/18` contains **16,384 total** addresses, or **16,379 normally assignable Azure addresses** if used as an Azure subnet. The four ranges neither overlap nor extend outside the original `/16`.

In real projects, subnets need not be equal: size them based on expected VMs, private endpoints, AKS networking mode, growth and managed-service needs.

## 6. Azure Portal practical

**Option A — Free planning exercise (no deployment):**

1. Open [Azure Portal](https://portal.azure.com/).
2. Search for **Virtual networks** and open the create workflow.
3. In the **IP addresses** tab, plan an address space of `10.10.0.0/16`.
4. Plan two subnet prefixes: `10.10.1.0/24` (frontend) and `10.10.2.0/24` (backend).
5. Review the prefixes and confirm each is within the VNet and non-overlapping.
6. **Cancel** the create workflow if you only want to study the configuration.

**Option B — Deploy for hands-on practice:**

1. Create a dedicated Resource Group in a chosen Azure region.
2. Create the VNet with address space `10.10.0.0/16`.
3. Add `frontend-subnet` as `10.10.1.0/24`.
4. Add `backend-subnet` as `10.10.2.0/24`.
5. Review **Settings → Subnets** to verify the address ranges.
6. Delete the practice Resource Group when finished and verify no resources remain.

Check the cost estimate for all resources you create. The VNet itself is generally free, but connected resources, gateways, IP services and traffic-related features can incur costs.

## 7. Azure CLI practical

Use [Azure Cloud Shell](https://shell.azure.com/) or an installed Azure CLI. Sign in and select the intended subscription:

```bash
az login
az account show --query '{name:name,id:id}' --output table
```

### Read-only inspection

```bash
az network vnet list \
  --query '[].{Name:name,ResourceGroup:resourceGroup,AddressSpace:addressSpace.addressPrefixes}' \
  --output json
```

### Optional deploy (creates cloud resources)

> Use your own permitted subscription and region; the following is an example, not a command executed by the tutor.

```bash
RG=rg-cidr-lab
LOCATION=westeurope
VNET=vnet-cidr-lab

az group create --name "$RG" --location "$LOCATION"

az network vnet create \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --name "$VNET" \
  --address-prefixes 10.10.0.0/16 \
  --subnet-name frontend-subnet \
  --subnet-prefixes 10.10.1.0/24

az network vnet subnet create \
  --resource-group "$RG" \
  --vnet-name "$VNET" \
  --name backend-subnet \
  --address-prefixes 10.10.2.0/24

az network vnet subnet list \
  --resource-group "$RG" \
  --vnet-name "$VNET" \
  --query '[].{Name:name,Prefix:addressPrefix}' \
  --output table
```

### Clean up

```bash
az group delete --name rg-cidr-lab --yes
```

Only run the delete command if the Resource Group contains **only** the lab resources you intend to remove.

## 8. Real-world subnet design considerations

- **Prevent overlaps** with on-premises networks, peered VNets, AWS VPCs and VPN connections.
- Prefer **private RFC 1918 address ranges** for internal application networking.
- Account for **five reserved IPv4 addresses** in every Azure subnet.
- Reserve additional capacity for scale-out rather than using all addresses immediately.
- Confirm specialized subnet requirements (for example Azure Firewall or VPN Gateway) before allocating prefixes.
- Use NSGs, route tables and workload controls for security rather than treating a CIDR prefix as a security boundary.
- Understand that `0.0.0.0/0` means **all IPv4 addresses** when used as a rule's source/destination range; handle such rules carefully.

## 9. Troubleshooting and clean-up

| Error or symptom | What to check |
|---|---|
| Subnet address range overlaps another | Select a non-overlapping prefix within the VNet address space. |
| Subnet CIDR is outside VNet | Confirm the subnet range is wholly inside an associated VNet CIDR. |
| Not enough IP addresses | Increase subnet capacity where possible or redesign before provisioning workloads. |
| Attempted `/30` or `/32` subnet | Azure's smallest supported IPv4 subnet prefix is `/29`. |
| Resources cannot communicate | Check NSGs, routes, peering, DNS and application listeners—not just CIDR ranges. |
| Overlap with AWS or office network | Redesign address blocks before hybrid connectivity. |

## 10. Useful IP calculators

All three links were provided with the CIDR lesson and are useful in Azure just as in AWS:

- **IP Calculator:** https://mxtoolbox.com/subnetcalculator.aspx
- **IP Calculator with binary values:** http://jodies.de/ipcalc
- **Calculate sub-CIDR blocks:** http://www.davidc.net/sites/default/subnets/subnets.html

Calculator results show **total mathematical addresses**. Remember to subtract Azure reservations when planning usable subnet capacity.

## 11. References

- [Microsoft Learn — IP address planning for Azure virtual networks](https://learn.microsoft.com/en-us/azure/networking/design-guide/ip-planning)
- [Microsoft Learn — Create, change or delete a virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network)
- [Microsoft Learn — Add, change or delete a subnet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet)
- [Azure CLI — az network vnet](https://learn.microsoft.com/en-us/cli/azure/network/vnet)
- [Azure CLI — az network vnet subnet](https://learn.microsoft.com/en-us/cli/azure/network/vnet/subnet)

---

**Key takeaway:** CIDR arithmetic is the same on AWS and Azure. What changes is the cloud platform's subnet limits, reserved IP addresses, network deployment model and network security tooling.
