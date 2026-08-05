# Cost Optimization Plan — Lab M2.10

**Student:** Hafiz Abdul Quddus  
**Date:** 05 August 2026  
**Target:** At least 30% projected cost reduction

## 1. Executive Summary

The M2.08 architecture used four EC2 instances: two `t3.small` instances and two `t3.medium` instances. Its documented estimate was approximately `$93.60/month`. A corrected model that also includes four assumed 8 GiB `gp3` root volumes and one public IPv4 address is `$97.31/month`.

Because the original Week 2 resources were removed, this lab will not rebuild the complete architecture. Instead, two optimizations will be demonstrated with a minimal temporary environment:

1. Right-size one `t3.small` instance to `t3.micro`.
2. Delete one unattached 1 GiB `gp3` volume.

These two changes reduce the validation-environment projection from `$15.904/month` to `$8.232/month`, a **48.24% reduction**.

## 2. Current State

| Item | Current state |
|---|---|
| Historical architecture | Four EC2 instances documented in M2.08 |
| Historical instance sizes | 2 × `t3.small`, 2 × `t3.medium` |
| Historical M2.08 estimate | `~$93.60/month` |
| Corrected modeled baseline | `$97.31/month` |
| Original Week 2 resources | Removed; verify with AWS CLI |
| Actual Week 2 cost | Obtain from Cost Explorer |
| Temporary M2.10 proof environment | 1 × `t3.small`, 8 GiB root EBS, 1 GiB unattached EBS |
| Utilization | Record actual CloudWatch CPU percentage |

## 3. Identified Optimizations

### Optimization 1 — Right-size EC2 instances

#### Immediate lab implementation

Change the temporary validation instance from `t3.small` to `t3.micro` after recording its low lab utilization.

```text
Before: 730 × $0.0208 = $15.184/month
After:  730 × $0.0104 =  $7.592/month
Saving:                  $7.592/month
Compute reduction:       50.00%
```

#### Historical architecture opportunity

| Server | Historical size | Proposed lab size | 24/7 monthly saving |
|---|---:|---:|---:|
| Web Server | `t3.small` | `t3.micro` | `$7.592` |
| Application Server | `t3.medium` | `t3.small` | `$15.184` |
| Database Server | `t3.medium` | `t3.small` | `$15.184` |
| **Total right-sizing opportunity** |  |  | **`$37.960/month`** |

Production right-sizing must use sustained CPU, memory, network, and disk evidence. The proposed sizes are appropriate as a lab model, not an automatic production recommendation.

### Optimization 2 — Delete unattached EBS volumes

An unattached EBS volume remains chargeable until it is deleted.

For the validation environment:

```text
1 GiB × $0.08/GiB-month = $0.08/month saving
```

Before deletion, verify that the volume:

- Has state `available`
- Has the expected `Lab=M2.10` tag
- Has the expected `Purpose=UnattachedWasteDemo` tag
- Does not contain required data

### Optimization 3 — Stop development resources outside working hours

Use a development schedule of 8 hours per day, 5 days per week, approximately 160 hours per month.

```text
730-hour month - 160-hour schedule = 570 hours avoided
Compute runtime reduction = 78.08%
```

For the optimized temporary `t3.micro`:

```text
Compute: 160 × $0.0104 = $1.664/month
Root EBS: 8 × $0.08    = $0.640/month
Total                     $2.304/month
```

A manual stop/start procedure is the lowest-cost solution for this short lab. Lambda and EventBridge are unnecessary unless automated scheduling is specifically required.

### Optimization 4 — Remove the dedicated bastion host

M2.08 already proposed replacing the bastion host with AWS Systems Manager Session Manager.

Modeled bastion-related monthly cost:

```text
t3.small compute: $15.184
8 GiB root EBS:    $0.640
Public IPv4:       $3.650
--------------------------
Total:            $19.474/month
```

For a real implementation, Session Manager requires correct IAM permissions and network connectivity. Do not remove the bastion until managed access has been tested.

### Optimization 5 — Release unnecessary public IPv4 addresses

```text
730 hours × $0.005/hour = $3.65/month per address
```

Use private addresses where possible and release unused Elastic IP allocations.

### Optimization 6 — Reserved Instances or Savings Plans

Commitment discounts can be considered for workloads that run continuously and predictably. They are not recommended for this temporary bootcamp lab because the resources will be stopped or terminated.

Before purchasing a commitment:

- Review at least several weeks of stable usage.
- Compare current On-Demand spend with Cost Explorer recommendations.
- Confirm the expected instance family, Region, and operating system.
- Use the current AWS Pricing Calculator or Cost Explorer recommendation rather than assuming a fixed discount.

## 4. Implementation Priority

### Priority 1 — Quick wins

1. Check for unattached EBS volumes.
2. Check for unused Elastic IP addresses.
3. Right-size the temporary `t3.small` to `t3.micro`.
4. Delete the tagged 1 GiB unattached volume.
5. Stop or terminate the temporary EC2 instance after evidence is captured.

### Priority 2 — This month

1. Use working-hours operation for all non-production instances.
2. Activate cost-allocation tags.
3. Configure a `$50/month` AWS Budget.
4. Review Cost Explorer by service, usage type, and instance type.

### Priority 3 — Long-term planning

1. Replace bastion-based SSH with a tested managed-access design.
2. Use Compute Optimizer or sustained monitoring before production right-sizing.
3. Evaluate Savings Plans only for stable, long-running workloads.
4. Reassess the self-managed database based on cost, backup, availability, and administration needs.

## 5. Minimum Implementation Procedure

### Temporary resources

Create only:

- One Amazon Linux EC2 `t3.small`
- One 8 GiB `gp3` root volume
- One 1 GiB unattached `gp3` volume
- No public IPv4 address
- No detailed monitoring
- No inbound rules unless required

Recommended tags:

```text
Project     = CloudBootcamp
Environment = Lab
Lab         = M2.10
Owner       = HafizAQ
Purpose     = CostValidation
```

For the unattached volume:

```text
Project = CloudBootcamp
Lab     = M2.10
Purpose = UnattachedWasteDemo
```

### Optimization commands

Set the region:

```bash
export AWS_REGION=us-east-1
```

Find the validation instance:

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters \
    "Name=tag:Lab,Values=M2.10" \
    "Name=tag:Purpose,Values=CostValidation" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[0].Instances[0].InstanceId' \
  --output text)

echo "$INSTANCE_ID"
```

Stop and right-size:

```bash
aws ec2 stop-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 wait instance-stopped \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 modify-instance-attribute \
  --region "$AWS_REGION" \
  --instance-id "$INSTANCE_ID" \
  --instance-type '{"Value":"t3.micro"}'
```

Verify:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name]' \
  --output table
```

Find the tagged waste volume:

```bash
WASTE_VOLUME_ID=$(aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters \
    "Name=status,Values=available" \
    "Name=tag:Lab,Values=M2.10" \
    "Name=tag:Purpose,Values=UnattachedWasteDemo" \
  --query 'Volumes[0].VolumeId' \
  --output text)

echo "$WASTE_VOLUME_ID"
```

Delete only after confirming the ID:

```bash
aws ec2 delete-volume \
  --region "$AWS_REGION" \
  --volume-id "$WASTE_VOLUME_ID"
```

## 6. Projected Savings

### Two required optimizations

| Measure | Before | After | Monthly saving |
|---|---:|---:|---:|
| EC2 right-sizing | `$15.184` | `$7.592` | `$7.592` |
| Unattached EBS deletion | `$0.080` | `$0.000` | `$0.080` |
| Root EBS | `$0.640` | `$0.640` | `$0.000` |
| **Total** | **`$15.904`** | **`$8.232`** | **`$7.672`** |

```text
Savings percentage = $7.672 / $15.904 × 100 = 48.24%
Annual saving = $7.672 × 12 = $92.06/year
```

### With working-hours operation

```text
Optimized scheduled cost = $2.304/month
Monthly saving            = $13.600/month
Saving percentage         = 85.51%
Annual saving             = $163.20/year
```

### Full M2.08 architecture target

Remove the bastion and its root volume/public IPv4, right-size the remaining servers, and operate the lab environment for 160 hours per month:

```text
Web t3.micro: 160 × $0.0104     = $1.664
App t3.small: 160 × $0.0208     = $3.328
DB t3.small: 160 × $0.0208      = $3.328
3 × 8 GiB gp3                   = $1.920
------------------------------------------------
Optimized architecture total    = $10.240/month
```

```text
Baseline                         = $97.314/month
Optimized                        = $10.240/month
Monthly saving                   = $87.074/month
Saving percentage                = 89.48%
Annual projected saving          = $1,044.89/year
```

## 7. Risk Controls

- Verify resource IDs before stop, modify, delete, or terminate operations.
- Never delete a volume without checking whether a snapshot or backup is required.
- Do not right-size a production instance using only one short CPU sample.
- Stopped EC2 instances continue to incur EBS storage charges.
- Do not purchase a Reserved Instance or Savings Plan for a temporary lab.
- Remove AWS account IDs, key files, and sensitive public IP information from screenshots.

## 8. Success Criteria

- [ ] Cost Explorer screenshots collected
- [ ] Actual Week 2 cost entered
- [ ] One EC2 instance right-sized
- [ ] One unattached EBS volume deleted
- [ ] Before-and-after evidence saved
- [ ] Projected saving is at least 30%
- [ ] Temporary resources cleaned up
- [ ] `$50/month` budget created for bonus marks

## 9. Sources

- https://github.com/HafizAQ/ce-lab-architecture-documentation
- https://github.com/cloud-engineering-bootcamp/ce-lab-cost-analysis-optimization
- https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- https://aws.amazon.com/ebs/pricing/
- https://aws.amazon.com/vpc/pricing/
