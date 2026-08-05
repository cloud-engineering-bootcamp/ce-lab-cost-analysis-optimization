# Cost Analysis — Lab M2.10

**Student:** Hafiz Abdul Quddus  
**Date:** 05 August 2026  
**Previous lab:** M2.08 — Architecture Documentation and Diagrams  
**AWS Region used for estimates:** `us-east-1`

## 1. Purpose

This document analyzes the Week 2 AWS architecture documented in Lab M2.08. The original EC2 instances and related resources are no longer available, so the analysis uses:

1. AWS Cost Explorer for the real historical Week 2 charges.
2. The M2.08 repository for the documented architecture and estimated cost.
3. A transparent pricing model for projected monthly costs and savings.

> **Important:** Do not replace the Cost Explorer values with estimates. Enter the real Week 2 amounts in Section 5 before submission.

## 2. Architecture Recovered from M2.08

M2.08 documented a four-instance, three-tier architecture inside one VPC:

| Component | AWS service | Documented size | Purpose | M2.08 estimate |
|---|---|---:|---|---:|
| Bastion Host | Amazon EC2 | `t3.small` | Controlled SSH administration | `$15.00/month` |
| Web Server | Amazon EC2 | `t3.small` | HTTP/HTTPS web tier | `$15.00/month` |
| Application Server | Amazon EC2 | `t3.medium` | Node.js application tier | `$30.00/month` |
| Database Server | Amazon EC2 | `t3.medium` | Self-managed MySQL database | `$30.00/month` |
| Security Groups | Amazon VPC | 4 | Tier-level access control | Free |
| Public IPv4 / Elastic IP | Amazon VPC | 1 if used | Public access for bastion or web tier | `~$3.60/month` |
| **M2.08 estimated total** |  |  |  | **`~$93.60/month`** |

### Network details recovered from M2.08

- VPC: `10.0.0.0/16`
- Public subnet: `10.0.1.0/24`
- Private subnet: `10.0.2.0/24`
- Bastion access: TCP 22 from `YOUR_IP/32`
- Web access: TCP 80 and 443
- Web-to-application traffic: TCP 8080
- Application-to-database traffic: TCP 3306
- One Availability Zone was documented.

## 3. Pricing Assumptions for the Model

The model follows the rates used by the M2.10 lab and the stated AWS storage/network pricing examples.

| Item | Rate used |
|---|---:|
| Linux `t3.micro` On-Demand | `$0.0104/hour` |
| Linux `t3.small` On-Demand | `$0.0208/hour` |
| Linux `t3.medium` On-Demand | `$0.0416/hour` |
| EBS `gp3` storage | `$0.08/GiB-month` |
| Public IPv4 | `$0.005/hour` |
| Average month | `730 hours` |
| Development schedule | `160 hours/month` |

Additional assumptions:

- Each EC2 instance has one 8 GiB `gp3` root volume.
- One public IPv4 address is included in the historical architecture model.
- Data transfer, snapshots, taxes, support, and burst-credit charges are excluded.
- Free Tier credits or promotional credits are not subtracted from the usage-cost model.

## 4. Gather Current AWS Configuration

Set the region:

```bash
export AWS_REGION=us-east-1
```

Confirm the active AWS identity:

```bash
aws sts get-caller-identity
```

List active or stopped project instances:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters \
    "Name=tag:Project,Values=CloudBootcamp" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress,PrivateIpAddress]' \
  --output table
```

List project EBS volumes:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=tag:Project,Values=CloudBootcamp" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,AvailabilityZone,CreateTime]' \
  --output table
```

List all unattached EBS volumes:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=status,Values=available" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,CreateTime]' \
  --output table
```

List Elastic IP addresses:

```bash
aws ec2 describe-addresses \
  --region "$AWS_REGION" \
  --query 'Addresses[].[AllocationId,PublicIp,AssociationId,InstanceId,NetworkInterfaceId]' \
  --output table
```

### Current-state result

Because the Week 2 resources were previously removed, the expected result is no active or stopped Week 2 EC2 instances. This does not remove their historical billing data from Cost Explorer.

| Resource type | Current finding | Evidence file |
|---|---|---|
| EC2 instances | `________________________` | `screenshots/01-current-instances.png` |
| EBS volumes | `________________________` | `screenshots/02-current-volumes.png` |
| Unattached EBS volumes | `________________________` | `screenshots/03-unattached-volumes.png` |
| Elastic IP addresses | `________________________` | `screenshots/04-elastic-ips.png` |

## 5. Actual Week 2 Cost from Cost Explorer

### Console steps

1. Open **Billing and Cost Management**.
2. Open **Cost Explorer**.
3. Select the exact Week 2 start and end dates.
4. Set **Granularity** to `Daily`.
5. Set **Metric** to `Unblended cost`.
6. Filter by:
   - `Amazon Elastic Compute Cloud - Compute`
   - `EC2 - Other`
7. Group by `Service`, then repeat using `Usage type` and `Instance type`.
8. Export the result as CSV and capture screenshots.

Cost Explorer normally includes usage through the previous day. If Cost Explorer has just been enabled, the current month's data can take about 24 hours to appear and older history can take longer to prepare.

### Actual-cost table — complete before submission

| Cost Explorer category | Actual Week 2 amount |
|---|---:|
| EC2 compute | `$__________` |
| EBS / EC2 Other | `$__________` |
| Public IPv4 / network | `$__________` |
| Other AWS services | `$__________` |
| Credits or refunds | `$__________` |
| **Total Week 2 usage cost** | **`$__________`** |

Required evidence:

```text
screenshots/05-cost-explorer-week2-total.png
screenshots/06-cost-explorer-ec2-compute.png
screenshots/07-cost-explorer-ec2-other.png
screenshots/08-cost-explorer-instance-type.png
```

## 6. Modeled Historical Monthly Cost

### EC2 compute

```text
2 × t3.small × 730 hours × $0.0208 = $30.368
2 × t3.medium × 730 hours × $0.0416 = $60.736
EC2 compute total                         $91.104
```

### EBS storage

```text
4 volumes × 8 GiB × $0.08 = $2.560/month
```

### Public IPv4

```text
1 address × 730 hours × $0.005 = $3.650/month
```

### Corrected architecture model

| Cost component | Monthly cost |
|---|---:|
| EC2 compute | `$91.104` |
| Four 8 GiB `gp3` root volumes | `$2.560` |
| One public IPv4 | `$3.650` |
| **Modeled monthly total** | **`$97.314`** |
| **Rounded total** | **`$97.31`** |

The difference between the M2.08 estimate (`$93.60`) and this model (`$97.31`) is mainly caused by including four assumed EBS root volumes and using exact hourly calculations rather than rounded instance estimates.

## 7. Minimal M2.10 Validation Environment

The complete four-instance architecture does not need to be recreated. The minimum proof environment is:

- One temporary `t3.small` EC2 instance
- One 8 GiB `gp3` root volume
- One 1 GiB unattached `gp3` test volume
- No public IPv4 address
- Default EC2 CloudWatch metrics

### Before optimization

```text
t3.small: 730 × $0.0208            = $15.184
8 GiB root volume: 8 × $0.08       =  $0.640
1 GiB unattached volume: 1 × $0.08 =  $0.080
------------------------------------------------
Total                               = $15.904/month
```

### After two optimizations

1. Change `t3.small` to `t3.micro`.
2. Delete the unattached 1 GiB volume.

```text
t3.micro: 730 × $0.0104       = $7.592
8 GiB root volume: 8 × $0.08  = $0.640
Unattached volume deleted      = $0.000
-----------------------------------------
Total                          = $8.232/month
```

### Result

```text
Monthly saving = $15.904 - $8.232 = $7.672
Saving %       = $7.672 / $15.904 × 100 = 48.24%
Annual saving  = $7.672 × 12 = $92.06
```

The minimum implementation exceeds the required 30% saving target.

## 8. Accuracy Notes

- The Cost Explorer amount is the **actual** Week 2 cost.
- The `$97.31` figure is a **modeled historical monthly cost** based on M2.08.
- The `$15.904` and `$8.232` figures are **projected validation-environment costs**.
- Do not state that a change was implemented until its command output and screenshot are saved.
- Actual AWS charges can differ by Region, operating system, credits, exact runtime, storage type, and data transfer.

## 9. Sources

- M2.08 repository: https://github.com/HafizAQ/ce-lab-architecture-documentation
- M2.10 lab: https://github.com/cloud-engineering-bootcamp/ce-lab-cost-analysis-optimization
- AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- AWS Cost Explorer data: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html
- Amazon EBS pricing: https://aws.amazon.com/ebs/pricing/
- Amazon VPC pricing: https://aws.amazon.com/vpc/pricing/
