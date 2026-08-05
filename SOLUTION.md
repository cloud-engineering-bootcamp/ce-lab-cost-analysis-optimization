# Lab M2.10 - Cost Analysis and Optimization Solution

**Name:** Hafiz Abdul Quddus
**Date:** 05-08-2026
**Previous Lab:** [M2.08 - Architecture Documentation and Diagrams](https://github.com/HafizAQ/ce-lab-architecture-documentation)
**Target Repository:** `ce-lab-cost-optimization`

---

## 1. Objective

The objective of this lab is to analyze the cost of the Week 2 AWS environment, identify specific optimization opportunities, implement at least two cost-saving actions, and produce a plan that reduces the projected monthly cost by at least 30%.

The original Week 2 EC2 instances and related resources were terminated before this lab was completed. This does not prevent the lab from being completed because AWS Cost Explorer retains historical cost data. The solution therefore uses:

1. Historical Cost Explorer data for actual Week 2 spending.
2. The documented M2.08 architecture as the configuration baseline.
3. One temporary low-cost EC2 environment to demonstrate two optimizations.

---

## 2. Relevant Information Recovered from Lab M2.08

### 2.1 Architecture inventory

Lab M2.08 documented a three-tier application with a separate bastion host:

| Component                 | Type |          Size | Purpose                            |  M2.08 rounded monthly cost |
| ------------------------- | ---- | ------------: | ---------------------------------- | --------------------------: |
| Bastion Host              | EC2  |  `t3.small` | Secure administrative SSH gateway  |                  `$15.00` |
| Web Server                | EC2  |  `t3.small` | Public HTTP/HTTPS request handling |                  `$15.00` |
| Application Server        | EC2  | `t3.medium` | Node.js application logic          |                  `$30.00` |
| Database Server           | EC2  | `t3.medium` | Self-managed MySQL database        |                  `$30.00` |
| Security Groups           | VPC  |             4 | Network access control             |                        Free |
| Public IPv4/EIP           | VPC  |    1, if used | Bastion or public access           |                  `~$3.60` |
| **Estimated total** |      |               |                                    | **`~$93.60/month`** |

### 2.2 Network design

| Resource                   | Configuration                                         |
| -------------------------- | ----------------------------------------------------- |
| VPC                        | `10.0.0.0/16`                                       |
| Public subnet              | `10.0.1.0/24`                                       |
| Private subnet             | `10.0.2.0/24`                                       |
| Availability Zones         | One Availability Zone documented                      |
| Internet Gateway           | Attached to VPC                                       |
| Bastion security group     | SSH 22 from`YOUR_IP/32`                             |
| Web security group         | HTTP 80 and HTTPS 443 from internet; SSH from bastion |
| Application security group | TCP 8080 from web tier; SSH from bastion              |
| Database security group    | MySQL 3306 from application tier; SSH from bastion    |

### 2.3 Cost opportunities already identified in M2.08

The previous lab proposed:

- Replacing the bastion host with AWS Systems Manager Session Manager
- Using Reserved Instances or Savings Plans for stable long-running usage
- Reviewing the self-managed database design
- Adding monitoring and architectural improvements

These recommendations are extended and quantified in this lab.

---

## 3. Pricing and Calculation Assumptions

The following rates are used to keep the calculation consistent with the M2.10 lab examples:

| Item                          |                Rate |
| ----------------------------- | ------------------: |
| `t3.micro` Linux On-Demand  |    `$0.0104/hour` |
| `t3.small` Linux On-Demand  |    `$0.0208/hour` |
| `t3.medium` Linux On-Demand |    `$0.0416/hour` |
| EBS`gp3`                    | `$0.08/GiB-month` |
| Public IPv4                   |     `$0.005/hour` |
| Average month                 |       `730 hours` |
| Development schedule          | `160 hours/month` |

### Assumptions

- Region: `us-east-1` for comparison with the lab example.
- Operating system: Linux.
- Each historical EC2 instance is assumed to have one 8 GiB `gp3` root volume.
- One public IPv4/EIP is included because it was listed in M2.08 `COSTS.md`.
- The single public IPv4 is treated as the bastion host's public address for optimization calculations.
- Data transfer, snapshots, CPU surplus credits, taxes, and support charges are excluded.
- Actual Cost Explorer values take priority over modeled figures.

---

## 4. Gather Current and Historical Configuration

### 4.1 Configure the AWS CLI region

```bash
export AWS_REGION=us-east-1
```

Confirm the identity and account:

```bash
aws sts get-caller-identity
```

### 4.2 List active and stopped CloudBootcamp instances

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters \
    "Name=tag:Project,Values=CloudBootcamp" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress,PrivateIpAddress]' \
  --output table
```

Expected result for the old Week 2 environment:

```text
No matching active or stopped Week 2 instances are returned because the original resources were terminated.
```

Terminated EC2 instances normally disappear from `describe-instances` results after a period of time, but their historical charges remain visible in Cost Explorer.

### 4.3 List project EBS volumes

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=tag:Project,Values=CloudBootcamp" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,AvailabilityZone,CreateTime]' \
  --output table
```

### 4.4 List unattached EBS volumes

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=status,Values=available" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,CreateTime]' \
  --output table
```

Any `available` volume is unattached. It should be reviewed and deleted if it does not contain required data.

### 4.5 List public IPv4 addresses

```bash
aws ec2 describe-addresses \
  --region "$AWS_REGION" \
  --query 'Addresses[].[AllocationId,PublicIp,AssociationId,InstanceId,NetworkInterfaceId]' \
  --output table
```

An allocated but unused Elastic IP is still billable and should be released.

---

## 5. Review Historical Week 2 Costs in Cost Explorer

The old resources do not need to exist for their historical charges to appear.

### Console procedure

1. Open **AWS Console**.
2. Go to **Billing and Cost Management**.
3. Open **Cost Explorer**.
4. Set the exact Week 2 date range.
5. Set **Granularity** to `Daily`.
6. Set **Metric** to `Unblended cost`.
7. Filter by the following services:
   - `Amazon Elastic Compute Cloud - Compute`
   - `EC2 - Other`
8. Group the results by:
   - `Instance type`
   - `Usage type`
   - `Region`
9. Export the report to CSV.
10. Save screenshots in the repository.

### Required screenshots

```text
screenshots/01-cost-explorer-week2-total.png
screenshots/02-cost-explorer-ec2-compute.png
screenshots/03-cost-explorer-ec2-other-ebs.png
screenshots/04-cost-explorer-by-instance-type.png
```

### Optional Cost Explorer CLI query

Replace the dates with the actual Week 2 start and end dates. The end date is exclusive.

```bash
START_DATE=2026-07-DD
END_DATE=2026-07-DD

aws ce get-cost-and-usage \
  --time-period Start="$START_DATE",End="$END_DATE" \
  --granularity DAILY \
  --metrics UnblendedCost \
  --filter '{
    "Dimensions": {
      "Key": "SERVICE",
      "Values": [
        "Amazon Elastic Compute Cloud - Compute",
        "EC2 - Other"
      ]
    }
  }' \
  --group-by \
    Type=DIMENSION,Key=SERVICE \
    Type=DIMENSION,Key=USAGE_TYPE
```



## 5. Historical Cost Calculation

### 5.1 M2.08 rounded estimate

M2.08 documented:

```text
Bastion t3.small       = $15.00/month
Web t3.small           = $15.00/month
Application t3.medium  = $30.00/month
Database t3.medium     = $30.00/month
Public IPv4/EIP        = $3.60/month
------------------------------------------------
M2.08 rounded total    = $93.60/month
```

### 6.2 Corrected M2.10 monthly baseline

M2.10 recalculates the same architecture using hourly rates and includes the assumed EBS root volumes.

#### EC2 compute

```text
2 × t3.small × 730 × $0.0208
= $30.368/month

2 × t3.medium × 730 × $0.0416
= $60.736/month

Total EC2 compute
= $91.104/month
```

#### EBS storage

```text
4 volumes × 8 GiB × $0.08
= $2.56/month
```

#### Public IPv4

```text
730 hours × $0.005
= $3.65/month
```

#### Corrected total

```text
EC2 compute     $91.104
EBS storage      $2.560
Public IPv4      $3.650
------------------------
Total           $97.314/month
Rounded         $97.31/month
```

### 5.3 Full 168-hour week model

This model assumes that all four instances ran continuously for 168 hours. It is not a replacement for Cost Explorer actuals.

```text
2 × t3.small × 168 × $0.0208 =  $6.9888
2 × t3.medium × 168 × $0.0416 = $13.9776
EBS weekly allocation                $0.5973
Public IPv4: 168 × $0.005            $0.8400
------------------------------------------------
Modeled full-week total             $22.4037
Rounded                              $22.40
```

---

## 6. Minimum Validation Environment

Rebuilding all four Week 2 instances would create unnecessary cost. The following temporary environment is enough to implement and prove two optimizations.

### 6.1 Temporary EC2 configuration

Launch one instance with:

| Setting                           | Value                     |
| --------------------------------- | ------------------------- |
| Name                              | `m2-10-cost-validation` |
| AMI                               | Amazon Linux 2023         |
| Initial instance type             | `t3.small`              |
| Root volume                       | 8 GiB`gp3`              |
| Public IPv4                       | Disabled                  |
| Detailed monitoring               | Disabled                  |
| Inbound security rules            | None required             |
| Delete root volume on termination | Enabled                   |

Tags:

```text
Project     = CloudBootcamp
Environment = Lab
Lab         = M2.10
Owner       = HafizAQ
Purpose     = CostValidation
```

### 6.2 Temporary unattached volume

Create one volume:

| Setting           | Value                          |
| ----------------- | ------------------------------ |
| Type              | `gp3`                        |
| Size              | 1 GiB                          |
| Availability Zone | Same as the temporary instance |
| Attachment        | Leave unattached               |

Tags:

```text
Project = CloudBootcamp
Lab     = M2.10
Purpose = UnattachedWasteDemo
```

### 6.3 Initial resource capture

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters \
    "Name=tag:Lab,Values=M2.10" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table
```

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=tag:Lab,Values=M2.10" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType]' \
  --output table
```

Expected initial evidence:

```text
1 running t3.small instance
1 attached 8 GiB gp3 root volume
1 available 1 GiB gp3 unattached volume
No public IPv4 address
```

---

## 7. Utilization Review

Open:

```text
EC2 Console → Instances → m2-10-cost-validation → Monitoring
```

Review:

- `CPUUtilization`
- `NetworkIn`
- `NetworkOut`
- `EBSReadOps`
- `EBSWriteOps`

Save the CPU screenshot as:

```text
screenshots/05-cpu-utilization-before-rightsizing.png
```


Decision rule for this lab:

```text
If the instance is only being used for a short lab and CPU utilization remains low,
a t3.small is unnecessarily large. A t3.micro is sufficient for validation.
```

---

## 9. Optimization Opportunities

### Opportunity 1 - Right-size EC2 instances

Historical architecture opportunity:

| Resource                            |  Current size | Proposed size |              Monthly saving |
| ----------------------------------- | ------------: | ------------: | --------------------------: |
| Web Server                          |  `t3.small` |  `t3.micro` |                  `$7.592` |
| Application Server                  | `t3.medium` |  `t3.small` |                 `$15.184` |
| Database Server                     | `t3.medium` |  `t3.small` |                 `$15.184` |
| **Total right-sizing saving** |               |               | **`$37.960/month`** |

Right-sizing should be based on measured CPU, memory, network, and disk usage. The sizes above are suitable as a lab cost model, not an automatic production recommendation.

### Opportunity 2 - Remove the dedicated bastion host

The historical bastion host costs:

```text
t3.small compute     = $15.184/month
8 GiB gp3 root EBS   =  $0.640/month
Public IPv4          =  $3.650/month
-----------------------------------
Total                = $19.474/month
```

For a real environment, AWS Systems Manager Session Manager can replace inbound SSH and the dedicated bastion, subject to correct IAM permissions and network connectivity.

### Opportunity 3 - Stop non-production instances outside working hours

A development schedule of 8 hours per day, 5 days per week is modeled as 160 hours per month.

```text
Scheduled hours: 8 × 5 × 4 = 160 hours/month
Runtime reduction: 730 - 160 = 570 hours/month
Compute runtime reduction: 78.08%
```

Stopping an EC2 instance removes compute charges, but EBS storage remains chargeable.

### Opportunity 4 - Delete unattached EBS volumes

```text
1 GiB gp3 waste volume × $0.08
= $0.08/month saving
```

For a real account, inspect the volume carefully before deleting it.

### Opportunity 5 - Release unused public IPv4 addresses

```text
730 hours × $0.005
= $3.65/month per address
```

### Opportunity 6 - Use commitment discounts only for stable workloads

Reserved Instances or Savings Plans may reduce compute cost when usage is predictable and consistently utilized. They should not be purchased for a temporary bootcamp lab because the environment is short-lived and may be stopped or terminated.

---

## 10. Implemented Optimization 1 - Right-size `t3.small` to `t3.micro`

### 10.1 Identify the temporary instance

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

Do not continue if the result is `None`, empty, or an unexpected instance ID.

### 10.2 Capture the before state

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table
```

Expected:

```text
Instance type: t3.small
```

### 10.3 Stop the instance

```bash
aws ec2 stop-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 wait instance-stopped \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

### 10.4 Change the instance type

```bash
aws ec2 modify-instance-attribute \
  --region "$AWS_REGION" \
  --instance-id "$INSTANCE_ID" \
  --instance-type '{"Value":"t3.micro"}'
```

### 10.5 Verify the change

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name]' \
  --output table
```

Expected:

```text
Instance type: t3.micro
State: stopped
```

### 10.6 Start for final verification

```bash
aws ec2 start-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 wait instance-running \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Final verification:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table
```

Expected:

```text
t3.micro | running | no public IPv4
```

### Saving from implementation 1

```text
Before: 730 × $0.0208 = $15.184/month
After:  730 × $0.0104 =  $7.592/month
Saving:                  $7.592/month
Reduction in compute:       50.00%
```

---

## 11. Implemented Optimization 2 - Delete an Unattached EBS Volume

### 11.1 Find the validation waste volume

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

Do not delete anything if the returned volume ID is unexpected.

### 11.2 Capture the before state

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --volume-ids "$WASTE_VOLUME_ID" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,CreateTime]' \
  --output table
```

Expected:

```text
Size: 1 GiB
State: available
Type: gp3
```

### 11.3 Delete the unattached volume

```bash
aws ec2 delete-volume \
  --region "$AWS_REGION" \
  --volume-id "$WASTE_VOLUME_ID"
```

### 11.4 Verify deletion

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters \
    "Name=status,Values=available" \
    "Name=tag:Lab,Values=M2.10" \
    "Name=tag:Purpose,Values=UnattachedWasteDemo" \
  --query 'Volumes[].[VolumeId,Size,State]' \
  --output table
```

Expected:

```text
No matching volumes returned.
```

### Saving from implementation 2

```text
Before: 1 GiB × $0.08 = $0.08/month
After:  Deleted           = $0.00/month
Saving:                     $0.08/month
Reduction for waste volume: 100%
```

---

## 12. Minimal Proof Cost Comparison

### 12.1 Before optimization

```text
t3.small compute:
730 × $0.0208 = $15.184

8 GiB root gp3:
8 × $0.08 = $0.640

1 GiB unattached gp3:
1 × $0.08 = $0.080

Total before:
$15.184 + $0.640 + $0.080
= $15.904/month
```

### 12.2 After two implemented optimizations

```text
t3.micro compute:
730 × $0.0104 = $7.592

8 GiB root gp3:
8 × $0.08 = $0.640

Unattached volume:
Deleted = $0.000

Total after:
$7.592 + $0.640
= $8.232/month
```

### 12.3 Projected saving

```text
Monthly saving:
$15.904 - $8.232 = $7.672/month

Saving percentage:
($7.672 ÷ $15.904) × 100 = 48.24%

Annual saving:
$7.672 × 12 = $92.064/year
Rounded annual saving = $92.06/year
```

**Success criterion achieved:** `48.24% > 30%`.

---

## 13. Optional Development-Hours Schedule

The temporary lab instance does not need to run 24/7. A manual start/stop practice provides the lowest-resource implementation because it does not require Lambda, EventBridge, DynamoDB, or an Instance Scheduler stack.

### Stop when the lab session ends

```bash
aws ec2 stop-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

### Start before the next lab session

```bash
aws ec2 start-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

### Scheduled-use projection

```text
160 hours × $0.0104 = $1.664 compute/month
8 GiB gp3             = $0.640 storage/month
------------------------------------------------
Scheduled total       = $2.304/month
```

Compared with the original minimal proof baseline:

```text
Saving:
$15.904 - $2.304 = $13.600/month

Reduction:
($13.600 ÷ $15.904) × 100 = 85.51%

Annual saving:
$13.600 × 12 = $163.20/year
```

---

## 14. Full M2.08 Architecture Optimization Plan

This plan shows the potential saving if the historical architecture were recreated as a non-production lab environment.

### Stage 1 - Remove the dedicated bastion

```text
Corrected baseline                 $97.314
Bastion compute saving            -$15.184
Bastion EBS saving                 -$0.640
Public IPv4 saving                 -$3.650
------------------------------------------------
Remaining monthly cost             $77.840
```

### Stage 2 - Right-size the remaining tiers

Proposed remaining environment:

- Web: `t3.micro`
- Application: `t3.small`
- Database: `t3.small`
- Three 8 GiB EBS volumes

```text
Web t3.micro: 730 × $0.0104             $7.592
App t3.small: 730 × $0.0208            $15.184
DB t3.small: 730 × $0.0208             $15.184
3 × 8 GiB gp3                            $1.920
------------------------------------------------
Right-sized 24/7 total                  $39.880
```

### Stage 3 - Run non-production servers 160 hours per month

```text
Web t3.micro: 160 × $0.0104              $1.664
App t3.small: 160 × $0.0208              $3.328
DB t3.small: 160 × $0.0208               $3.328
3 × 8 GiB gp3                             $1.920
------------------------------------------------
Optimized scheduled total               $10.240
```

### Full projected saving

```text
Original corrected baseline             $97.314/month
Optimized scheduled architecture        $10.240/month
------------------------------------------------------
Monthly saving                          $87.074/month
Saving percentage                         89.48%
Annual saving                         $1,044.888/year
Rounded annual saving                 $1,044.89/year
```

This projection is appropriate for a temporary development or training environment. A production system may require high availability, backups, monitoring, and continuous operation, so production savings would be lower.

---

## 15. Cost Optimization Plan

### Current state

- Historical architecture: four EC2 instances
- Instance sizes: two `t3.small`, two `t3.medium`
- Historical M2.08 rounded estimate: `$93.60/month`
- Corrected modeled baseline: `$97.31/month`
- Current old-resource state: terminated/unavailable
- Actual Week 2 charge: obtain from Cost Explorer
- Minimal validation setup: one temporary `t3.small` and one unattached 1 GiB volume

### Identified optimizations

1. Right-size lightly used EC2 instances.
2. Delete unattached EBS volumes.
3. Stop lab instances outside working hours.
4. Remove or avoid unused public IPv4 addresses.
5. Replace the dedicated bastion with managed access for a real long-lived environment.
6. Use commitment pricing only for stable, continuously utilized workloads.
7. Activate cost-allocation tags and configure a budget alert.

### Implementation priority

#### Quick wins - immediately

- Delete unattached EBS volumes.
- Release unused Elastic IP addresses.
- Stop or terminate unused EC2 instances.
- Right-size the validation instance from `t3.small` to `t3.micro`.

#### Medium term - this month

- Review 14 days of CloudWatch/Compute Optimizer metrics before changing production sizes.
- Add a controlled working-hours start/stop schedule.
- Standardize tags across all resources.
- Create an AWS Budget and alerts.

#### Long term - planning

- Replace bastion-based SSH with a managed administrative access pattern.
- Review Savings Plans only when utilization is stable.
- Consider managed database alternatives based on reliability and operational requirements, not cost alone.

---

## 16. Bonus - Cost Allocation Tags

Use these tags consistently:

| Tag key         | Example value      | Purpose                      |
| --------------- | ------------------ | ---------------------------- |
| `Project`     | `CloudBootcamp`  | Group project costs          |
| `Environment` | `Lab`            | Separate lab from production |
| `Lab`         | `M2.10`          | Identify this activity       |
| `Owner`       | `HafizAQ`        | Identify responsibility      |
| `Purpose`     | `CostValidation` | Explain resource purpose     |

Tags must be activated as cost-allocation tags before they can be reliably used to group billing data in Cost Explorer.

Console path:

```text
Billing and Cost Management
→ Cost Allocation Tags
→ User-defined cost allocation tags
→ Select Project, Environment, Lab, Owner
→ Activate
```

Activation is not retroactive for charges incurred before the tag became active.

---

## 17. Bonus - Create a $50 Monthly Budget

Console path:

```text
Billing and Cost Management
→ Budgets
→ Create budget
→ Use a template or customize
→ Monthly cost budget
→ Amount: $50
```

Recommended alerts:

| Alert                   |      Threshold |
| ----------------------- | -------------: |
| Actual cost warning     |  50% (`$25`) |
| Actual cost critical    |  80% (`$40`) |
| Forecasted cost warning | 100% (`$50`) |

Save evidence as:

```text
screenshots/09-budget-alert.png
```

---

## 18. Implementation Log

Copy this section into `implementation-log.md` and replace the placeholders with actual resource IDs and timestamps.

| Date/time    | Action                           | Resource                     | Before                | After                        | Result                                         |
| ------------ | -------------------------------- | ---------------------------- | --------------------- | ---------------------------- | ---------------------------------------------- |
| `________` | Checked current Week 2 resources | Tag`Project=CloudBootcamp` | Previous lab existed  | No active matching resources | Confirmed historical resources were terminated |
| `________` | Created validation EC2           | `i-________`               | None                  | `t3.small`, 8 GiB `gp3`  | Created for cost demonstration                 |
| `________` | Reviewed CloudWatch metrics      | `i-________`               | No utilization record | Average CPU`____%`         | Instance suitable for right-sizing             |
| `________` | Right-sized EC2                  | `i-________`               | `t3.small`          | `t3.micro`                 | Saving`$7.592/month` projected               |
| `________` | Identified unattached EBS        | `vol-________`             | 1 GiB,`available`   | Confirmed waste              | Safe to delete                                 |
| `________` | Deleted unattached EBS           | `vol-________`             | 1 GiB`gp3`          | Deleted                      | Saving`$0.08/month` projected                |
| `________` | Created budget                   | `CloudBootcamp-Monthly-50` | No budget             | `$50/month`                | Cost alert enabled                             |
| `________` | Final cleanup                    | `i-________`               | Temporary instance    | Terminated                   | No ongoing compute cost                        |

---

## 19. Cost Calculator Data

Copy this into `cost-calculator.csv`:

```csv
Scenario,Resource,Current Configuration,Current Monthly Cost,Optimized Configuration,Optimized Monthly Cost,Monthly Savings
Historical,Bastion EC2,t3.small 730h,15.184,Remove dedicated bastion,0.000,15.184
Historical,Bastion EBS,8 GiB gp3,0.640,Delete with bastion,0.000,0.640
Historical,Public IPv4,1 address 730h,3.650,Release address,0.000,3.650
Historical,Web EC2,t3.small 730h,15.184,t3.micro 160h,1.664,13.520
Historical,Application EC2,t3.medium 730h,30.368,t3.small 160h,3.328,27.040
Historical,Database EC2,t3.medium 730h,30.368,t3.small 160h,3.328,27.040
Historical,Remaining EBS,3 x 8 GiB gp3,1.920,3 x 8 GiB gp3,1.920,0.000
Historical,Total,,97.314,,10.240,87.074
Historical,Savings Percentage,,,,,89.48%
Historical,Annual Savings,,,,,1044.89
Minimal Proof,EC2,t3.small 730h,15.184,t3.micro 730h,7.592,7.592
Minimal Proof,Root EBS,8 GiB gp3,0.640,8 GiB gp3,0.640,0.000
Minimal Proof,Unattached EBS,1 GiB gp3,0.080,Deleted,0.000,0.080
Minimal Proof,Total,,15.904,,8.232,7.672
Minimal Proof,Savings Percentage,,,,,48.24%
Minimal Proof,Annual Savings,,,,,92.06
```

---

## 20. Projected Savings Report

Copy this section into `projected-savings-report.md`:

### Executive summary

The minimum M2.10 proof environment is projected to reduce monthly cost from `$15.904` to `$8.232` by right-sizing a `t3.small` instance to `t3.micro` and deleting a 1 GiB unattached EBS volume. This produces a projected saving of `$7.672/month`, or **48.24%**, exceeding the lab's minimum 30% target.

If the optimized instance is also operated only during development hours, the projected monthly cost falls to `$2.304`, an **85.51%** reduction from the minimal proof baseline.

For the complete historical M2.08 architecture, removing the bastion, releasing its public IPv4, right-sizing the remaining servers, and using a 160-hour monthly development schedule could reduce the modeled monthly cost from `$97.314` to `$10.240`, a projected reduction of **89.48%** or `$1,044.89/year`.

### Savings table

| Scope                             |                    Before |                                          After | Monthly saving | Reduction | Annual saving |
| --------------------------------- | ------------------------: | ---------------------------------------------: | -------------: | --------: | ------------: |
| Two implemented optimizations     |  `$15.904` | `$8.232` |     `$7.672` | **48.24%** | `$92.06` |                |           |               |
| Two optimizations plus schedule   |  `$15.904` | `$2.304` |   `$13.600` | **85.51%** | `$163.20` |                |           |               |
| Full historical architecture plan | `$97.314` | `$10.240` | `$87.074` | **89.48%** | `$1,044.89` |                |           |               |

---

## 21. Final Cleanup

After all screenshots and command outputs have been saved, terminate the temporary instance.

```bash
aws ec2 terminate-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 wait instance-terminated \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Verify that no M2.10 volumes remain:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=tag:Lab,Values=M2.10" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType]' \
  --output table
```

Verify that no unused Elastic IP remains:

```bash
aws ec2 describe-addresses \
  --region "$AWS_REGION" \
  --query 'Addresses[].[AllocationId,PublicIp,AssociationId,InstanceId]' \
  --output table
```

Final expected state:

```text
No running M2.10 EC2 instances
No unattached M2.10 EBS volumes
No unused M2.10 public IPv4/EIP
Only Cost Explorer history, documentation, screenshots, and the optional budget remain
```

---

## 22. Submission Checklist

- [ ] `README.md`
- [ ] `SOLUTION.md`
- [ ] `COST-ANALYSIS.md`
- [ ] `OPTIMIZATION-PLAN.md`
- [ ] `implementation-log.md`
- [ ] `projected-savings-report.md`
- [ ] `cost-calculator.csv`
- [ ] Cost Explorer screenshots
- [ ] Before and after right-sizing screenshots
- [ ] Before and after EBS deletion screenshots
- [ ] CloudWatch utilization screenshot
- [ ] Optional `$50/month` budget screenshot
- [ ] Repository is public
- [ ] No AWS credentials, account numbers, private keys, or sensitive IP information committed

---

## 23. Conclusion

The historical Week 2 resources were no longer present, but the architecture and cost assumptions were recovered from Lab M2.08 and the historical spend can still be reviewed in Cost Explorer.

The lowest-cost method for demonstrating M2.10 is to create one temporary `t3.small` instance and one 1 GiB unattached EBS volume. Right-sizing the instance to `t3.micro` and deleting the unattached volume reduces the projected monthly cost from `$15.904` to `$8.232`, a **48.24% saving**. This exceeds the required 30% optimization target while avoiding the cost of rebuilding the complete four-instance environment.

The long-term plan further recommends stopping development resources outside working hours, avoiding unnecessary public IPv4 addresses, removing the dedicated bastion where technically appropriate, applying cost-allocation tags, and configuring a monthly AWS Budget.

---

## References

1. [HafizAQ M2.08 architecture repository](https://github.com/HafizAQ/ce-lab-architecture-documentation)
2. [M2.10 original lab repository](https://github.com/cloud-engineering-bootcamp/ce-lab-cost-analysis-optimization)
3. [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
4. [Exploring Cost Explorer data](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html)
5. [Amazon EC2 T3 instances](https://aws.amazon.com/ec2/instance-types/t3/)
6. [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)
7. [Amazon VPC public IPv4 pricing](https://aws.amazon.com/vpc/pricing/)
8. [EC2 StopInstances billing behavior](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_StopInstances.html)
9. [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
10. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
11. [User-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/custom-tags.html)
