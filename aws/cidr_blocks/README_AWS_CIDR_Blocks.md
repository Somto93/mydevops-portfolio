# AWS VPC Networking: Understanding CIDR Blocks

> **TechWorld with Nana — AWS lesson notes**  
> **Topic:** CIDR notation, IPv4 address ranges, subnetting, and assigning CIDRs to AWS VPCs and subnets.

## Table of contents

1. [What the tutor explains](#1-what-the-tutor-explains)
2. [What is a CIDR block?](#2-what-is-a-cidr-block)
3. [Why the prefix goes up to 32](#3-why-the-prefix-goes-up-to-32)
4. [Calculate the size of a CIDR block](#4-calculate-the-size-of-a-cidr-block)
5. [Split a VPC into subnets](#5-split-a-vpc-into-subnets)
6. [CIDR in the AWS console](#6-cidr-in-the-aws-console)
7. [AWS-specific address reservations and limits](#7-aws-specific-address-reservations-and-limits)
8. [Practice exercise: design a VPC](#8-practice-exercise-design-a-vpc)
9. [Common errors and checks](#9-common-errors-and-checks)
10. [Useful IP calculators](#10-useful-ip-calculators)
11. [Official references](#11-official-references)

## 1. What the tutor explains

The tutor points out that AWS repeatedly displays CIDR notation when configuring **VPCs**, **subnets**, and **Security Group rules**. An expression such as `10.0.0.0/16` describes a **range of IPv4 addresses**. The slash number controls how many bits of the address are fixed. The tutor uses online calculators to display address ranges in decimal and binary and to divide a large VPC CIDR into smaller subnet CIDRs.

This lesson is about **understanding and planning addresses**; the tutor has not yet demonstrated provisioning a custom VPC with these calculated ranges.

## 2. What is a CIDR block?

**CIDR** stands for **Classless Inter-Domain Routing**. An IPv4 CIDR is written as:

```text
10.0.0.0/16
│        └── prefix length: 16 network bits
└─────────── IPv4 network address
```

A `/16` block anchored at `10.0.0.0` includes addresses from `10.0.0.0` through `10.0.255.255`. A `/24` block starting at `10.0.1.0` includes `10.0.1.0` through `10.0.1.255`.

> A CIDR block denotes **total addresses**, not automatically the number of addresses you can assign to EC2 instances.

## 3. Why the prefix goes up to 32

An IPv4 address has **32 binary bits**: four octets × eight bits.

For `10.0.0.0/24`:

```text
Decimal:  10       .0        .0        .0
Binary:   00001010 .00000000 .00000000 .00000000
          └──────── 24 fixed bits ─────┘└8 variable bits┘
Range:    10.0.0.0 → 10.0.0.255
```

- `/32` fixes all 32 bits and represents **one address**.
- `/24` fixes 24 bits, leaving 8 variable bits and **256 addresses**.
- `/16` fixes 16 bits, leaving 16 variable bits and **65,536 addresses**.
- A **smaller** prefix number represents a **larger** block.

## 4. Calculate the size of a CIDR block

For IPv4:

```text
Total addresses = 2^(32 - prefix length)
```

| CIDR prefix | Total addresses | Example network range |
|---|---:|---|
| `/32` | 1 | `10.0.0.7` only |
| `/28` | 16 | `10.0.0.0`–`10.0.0.15` |
| `/24` | 256 | `10.0.1.0`–`10.0.1.255` |
| `/20` | 4,096 | `10.0.0.0`–`10.0.15.255` |
| `/16` | 65,536 | `10.0.0.0`–`10.0.255.255` |
| `/8` | 16,777,216 | `10.0.0.0`–`10.255.255.255` |

**Calculation example:** `2^(32 − 24) = 2^8 = 256` addresses.

Note: Some CIDR prefixes in the theoretical table (such as `/8` and `/32`) are **not valid sizes for an AWS VPC or IPv4 subnet**; these are mathematical illustrations.

## 5. Split a VPC into subnets

The tutor demonstrates using a visual subnet calculator to divide the original CIDR into halves, then quarters.

Start with a VPC network:

```text
VPC: 10.0.0.0/16  (65,536 total addresses)
```

Split it into **four equal subnet ranges** by increasing the prefix from `/16` to `/18`:

```text
10.0.0.0/16
├── 10.0.0.0/18       → 10.0.0.0–10.0.63.255
├── 10.0.64.0/18      → 10.0.64.0–10.0.127.255
├── 10.0.128.0/18     → 10.0.128.0–10.0.191.255
└── 10.0.192.0/18     → 10.0.192.0–10.0.255.255
```

Each `/18` contains `2^(32−18) = 16,384` total addresses. All four ranges are contained within the `/16` and **do not overlap**.

For a smaller application, you may prefer subnet ranges such as `10.0.1.0/24` and `10.0.2.0/24`, leaving room in the VPC for future subnets.

**Remember:** A VPC spans an AWS Region; each subnet is placed in **one Availability Zone**.

## 6. CIDR in the AWS console

Following the tutor's discussion, you can inspect the address ranges without changing resources:

1. Sign in to the **AWS Management Console**.
2. Select your desired **Region**.
3. Open **VPC** → **Your VPCs**.
4. Select a VPC and inspect its **IPv4 CIDRs**.
5. Under **Subnets**, view the **IPv4 CIDR** and Availability Zone assigned to each subnet.
6. Open **Security Groups** to observe CIDR-based source/destination rules such as `10.0.0.0/16` or `0.0.0.0/0`.

`0.0.0.0/0` means **all IPv4 addresses** and is very different from an internal range such as `10.0.0.0/16`. Avoid broadly exposing administrative ports to the internet.

### Optional read-only AWS CLI checks

If AWS CLI is already configured:

```bash
aws ec2 describe-vpcs --region eu-central-1 \
  --query 'Vpcs[].{VpcId:VpcId,CIDR:CidrBlock}' --output table

aws ec2 describe-subnets --region eu-central-1 \
  --query 'Subnets[].{Subnet:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone}' \
  --output table
```

These **read-only** commands do not create infrastructure. Your account must have the relevant IAM permissions.

## 7. AWS-specific address reservations and limits

The tutor explains **total block sizes**. AWS adds platform-specific details:

- IPv4 VPC CIDRs and IPv4 subnet CIDRs support prefix sizes **`/16` through `/28`**, subject to other AWS restrictions.
- In a normal AWS IPv4 subnet, the **first four** and **last one** addresses are reserved.
- Consequently, a `/24` has **256 total** addresses and normally **251 assignable** addresses; a `/28` has **16 total** and normally **11 assignable** addresses.
- Align CIDRs at valid network boundaries, e.g. `10.0.64.0/18`, not `10.0.50.0/18` as a distinct block.
- Subnets in the same VPC cannot have overlapping IPv4 ranges.
- Plan ranges with VPNs, peering and other VPCs in mind to avoid overlaps when connecting networks.

The reservation rule has special cases, such as particular bring-your-own-IP arrangements; consult AWS documentation before assuming all addresses are usable.

## 8. Practice exercise: design a VPC

**Goal:** Plan, but do not deploy, a three-tier application network.

```text
AWS Region: eu-central-1 (example)
VPC:        10.20.0.0/16

Public web subnet:  10.20.1.0/24
Private app subnet: 10.20.2.0/24
Private data subnet:10.20.3.0/24
```

Tasks:

1. Use an IP calculator to confirm each subnet has **256 total** addresses.
2. Confirm each falls within `10.20.0.0/16`.
3. Confirm none overlap.
4. Calculate the normally assignable AWS addresses per `/24`: **251**.
5. Explain why IP range planning alone **does not** make a subnet public or private: route tables, internet gateway configuration, public addressing and security policies determine connectivity.
6. For multi-AZ redundancy, plan additional distinct subnets in a second Availability Zone.

## 9. Common errors and checks

| Problem | Explanation / fix |
|---|---|
| Subnet CIDR overlaps an existing subnet | Choose a non-overlapping CIDR contained in the VPC range. |
| CIDR begins at the wrong network boundary | Calculate the canonical network address. |
| Miscounting usable IPs | Subtract AWS's five reserved IPv4 addresses per standard subnet. |
| Selecting `/32` for a VPC or subnet | `/32` is valid for matching one IP in some rules, but not a supported AWS IPv4 VPC/subnet size. |
| Reusing CIDRs in connected networks | Plan address space globally before VPC peering or VPN connectivity. |
| Using `0.0.0.0/0` in a security rule | This denotes all IPv4 sources/destinations; restrict the rule to what the service needs. |

## 10. Useful IP calculators

These three tools were supplied with the lesson. They help visualise ranges and subnet division:

- **IP Calculator:** https://mxtoolbox.com/subnetcalculator.aspx
- **IP Calculator with binary values:** http://jodies.de/ipcalc
- **Calculate sub-CIDR blocks:** http://www.davidc.net/sites/default/subnets/subnets.html

The calculator outputs show *mathematical address ranges*; always check AWS-specific subnet limits and reserved addresses separately.

## 11. Official references

- [Amazon VPC: VPC CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [Amazon VPC: Subnet CIDR blocks and reserved addresses](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [AWS CLI: describe-vpcs](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-vpcs.html)
- [AWS CLI: describe-subnets](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-subnets.html)

---

**Key takeaway:** The CIDR prefix defines how much of a 32-bit IPv4 address is fixed. Start with a VPC address range, divide it into **valid, non-overlapping subnet ranges**, and allow for AWS-reserved addresses and future network growth.
