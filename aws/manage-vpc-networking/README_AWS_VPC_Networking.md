# AWS VPC Networking — Managing Private Networks

> **TechWorld with Nana — lecture notes**  
> Topic: Virtual Private Cloud (VPC), subnets, IP addressing, internet access and network security.  
> **Scope:** This README records the concepts and AWS Console walkthrough in the supplied lecture. The lecturer stops immediately before launching an EC2 instance; the EC2 launch is **not** presented as a completed exercise here.

## Learning objectives

- Explain why AWS uses VPCs to isolate cloud networks.
- Identify the difference between a regional VPC and an Availability Zone subnet.
- Describe public and private subnets, internal and public IP addresses, and internet gateways.
- Distinguish subnet-level Network ACLs from Security Groups attached to instance network interfaces.
- Locate the default VPC and related resources in the AWS Console.

## 1. What is a VPC?

**Amazon Virtual Private Cloud (VPC)** provides a logically isolated virtual network in an AWS Region. A VPC lets you decide IP address ranges, subnets, routes and connectivity/security controls. AWS customers can run separate virtual networks even when underlying physical infrastructure is shared.

The lecturer opens **Services → Networking & Content Delivery → VPC**, first in **Europe (Frankfurt)** and then in **Europe (Paris)**, and finds a *default VPC* in each. A new AWS account generally has a default VPC in supported Regions, but one can be deleted or unavailable; do not assume one always exists.

A VPC spans **one Region**, not multiple Regions. An organisation can create multiple VPCs within a Region and additional VPCs in other Regions.

## 2. VPC and subnet architecture

```mermaid
flowchart TB
    Internet((Internet)) --- IGW[Internet Gateway]
    subgraph Region["AWS Region — illustrative architecture"]
      subgraph VPC["VPC 10.0.0.0/16"]
        subgraph A["Availability Zone A"]
          Public["Public subnet 10.0.1.0/24\nWeb EC2"]
        end
        subgraph B["Availability Zone B"]
          Private["Private subnet 10.0.2.0/24\nDatabase EC2"]
        end
      end
    end
    IGW --- Public
    Public -->|Private network traffic| Private
```

> The CIDR blocks and placements above are **teaching examples**, not addresses observed in the tutor's account.

| Resource | Scope | Explanation |
|---|---|---|
| VPC | Region | Logical private network containing subnets. |
| Subnet | Single Availability Zone | Address range carved out of the VPC range. |
| EC2 instance | Launched into a subnet | Receives a private IP from that subnet and may have public addressing. |
| Route table | Associated with subnets | Selects where network traffic is sent. |

### Address ranges (CIDR)

For example, `10.0.0.0/16` is a VPC address range; `10.0.1.0/24` and `10.0.2.0/24` are smaller, non-overlapping subnet ranges inside it. Instances communicate internally using private IP addresses, subject to routes and network security policies.

## 3. Public versus private subnets

The tutor describes a common web-plus-database pattern:

- **Public subnet:** hosts a web server intended to serve internet traffic.
- **Private subnet:** hosts a database that should not accept direct internet connections.
- The web server connects to the database through the VPC's private addressing.

### Important routing clarification

The formal AWS distinction is based primarily on **routing**, not merely whether a firewall port is open:

- A **public subnet** has a route to an **Internet Gateway (IGW)**, commonly `0.0.0.0/0 → igw-...`.
- A **private subnet** does **not** have a direct route to an IGW. It may have a route through a **NAT gateway** for outbound-only internet access.
- An internet-facing EC2 instance ordinarily also needs a public IP (or a suitable public-facing intermediary) plus permissive security rules.
- Merely opening port `80` in a security group does **not** make a subnet public.

An isolated private subnet without NAT or another outbound route has no general internet connectivity.

## 4. Private and public IP addresses

**Private IP:** automatically chosen from a subnet's range (unless explicitly configured); used between resources on private/connected networks.

**Public IP:** permits internet-reachable addressing where the route and security design allow it. Not every EC2 instance should have one; databases commonly should not.

**Internet Gateway:** attached to a VPC and used by appropriate routes for internet communication. A gateway does not override security rules, automatically provide a public IP, or grant access by itself.

## 5. VPC security controls

| Feature | Network ACL (NACL) | Security Group |
|---|---|---|
| Scope | Associated with subnet | Associated with a resource network interface |
| Stateful? | **Stateless**: return traffic needs matching rules | **Stateful**: permitted connection responses are tracked |
| Rule action | Allow **and** deny | Allow rules; implicit deny of traffic not allowed |
| Evaluation | Ordered rules | Aggregate of all matching allow rules |
| Typical use | Subnet-level controls | Fine-grained access to EC2 workloads |

**Example:** For an internet-facing web workload, a security group may permit inbound TCP `80` and `443`, while a database security group permits its database port only from the web application's security group. Do **not** expose database ports broadly to `0.0.0.0/0`.

## 6. Follow the lecturer in the AWS Console (read-only)

These steps inspect the default network without provisioning paid infrastructure:

1. Sign in to the **[AWS Management Console](https://console.aws.amazon.com/)**.
2. Select **Europe (Frankfurt)** (`eu-central-1`) in the region menu.
3. Search for **VPC** and open the **VPC dashboard**.
4. Open **Your VPCs** and identify the default VPC, if present. Note its **VPC ID** and **IPv4 CIDR**.
5. Open **Subnets**, find those associated with the default VPC, and inspect each **Availability Zone**, subnet ID, and CIDR range.
6. Open **Route tables** to identify routes including any `0.0.0.0/0` destination to an Internet Gateway.
7. Open **Internet gateways** to identify gateways attached to the VPC.
8. Open **Network ACLs**, inspect subnet associations and inbound/outbound entries.
9. Open **Security groups**, inspect inbound and outbound rules. **Do not loosen firewall access** simply to test visibility.
10. Switch the Region to **Europe (Paris)** (`eu-west-3`) and repeat the inspection to see that VPCs are regional.

> AWS Console navigation can change over time. The tutor's actual screenshots and VPC values were not supplied in the transcript.

## 7. Optional AWS CLI verification (read-only)

If you've configured the AWS CLI and valid credentials, you can inspect a Region:

```bash
aws sts get-caller-identity
aws ec2 describe-vpcs --region eu-central-1 \
  --query 'Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,Default:IsDefault}' --output table
aws ec2 describe-subnets --region eu-central-1 \
  --query 'Subnets[].{Subnet:SubnetId,Vpc:VpcId,Zone:AvailabilityZone,Cidr:CidrBlock}' --output table
aws ec2 describe-route-tables --region eu-central-1 \
  --query 'RouteTables[].{RouteTable:RouteTableId,Vpc:VpcId}' --output table
```

These commands **describe** resources; they do not create or delete anything.

## 8. Knowledge checks

1. Why does AWS use logical VPC separation even when customers may share physical hosts?
2. Can one AWS subnet span two Availability Zones? **No.**
3. What determines whether an AWS subnet is public? **Its routing to an Internet Gateway**, along with other requirements for actual internet access.
4. Which is stateless: NACL or Security Group? **NACL.**
5. Does an EC2 instance always have a public IP address? **No.**

## 9. Troubleshooting concepts

| Symptom | Check |
|---|---|
| No default VPC | Region selected, whether it was deleted, and account restrictions. |
| EC2 has no public internet access | Public IP, routes to IGW, security group, NACL and host firewall. |
| Web app cannot reach private database | Private IP/DNS, database port, security groups, NACL, app listening interface. |
| Instance in private subnet cannot update packages | Outbound connectivity design (e.g. NAT gateway or appropriate VPC endpoints). |

## 10. Costs and next steps

Inspecting VPCs, subnets and rules in the Console is generally free. **EC2 instances, public IPv4 addresses, NAT gateways, and traffic can incur charges.** Do not create billable resources until the next exercise calls for them; delete test resources once finished.

The **next lecture segment** is expected to demonstrate **launching an EC2 instance inside the VPC**. That is not included as a completed task here.

## Official references

- [Amazon VPC overview](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Default VPC components](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc-components.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

---

**Lecture fidelity note:** This AWS document separates the tutor's explanation from technical clarifications where shorthand could mislead, especially public/private subnet classification and the security controls. The walkthrough does not claim that any AWS infrastructure was actually created in your account.
