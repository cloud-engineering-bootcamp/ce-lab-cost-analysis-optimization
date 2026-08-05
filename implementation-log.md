# Implementation Log — Lab M2.10

**Student:** Hafiz Abdul Quddus  
**Date:** 05 August 2026  
**Status:** Complete this log while performing the AWS actions.

## Important Submission Rule

This file must record changes that were actually performed. Do not change an entry to `Completed` until the command output or console screenshot has been saved.

## 1. Evidence Checklist

| Evidence | Required filename | Status |
|---|---|---|
| Current project instances | `screenshots/01-current-instances.png` | Pending |
| Current EBS volumes | `screenshots/02-current-volumes.png` | Pending |
| Current unattached volumes | `screenshots/03-unattached-volumes.png` | Pending |
| Cost Explorer Week 2 total | `screenshots/05-cost-explorer-week2-total.png` | Pending |
| EC2 compute cost | `screenshots/06-cost-explorer-ec2-compute.png` | Pending |
| EC2 Other/EBS cost | `screenshots/07-cost-explorer-ec2-other.png` | Pending |
| CPU utilization before right-sizing | `screenshots/09-cpu-utilization.png` | Pending |
| Instance before right-sizing | `screenshots/10-before-t3-small.png` | Pending |
| Instance after right-sizing | `screenshots/11-after-t3-micro.png` | Pending |
| Unattached EBS before deletion | `screenshots/12-unattached-volume-before.png` | Pending |
| Empty result after deletion | `screenshots/13-unattached-volume-deleted.png` | Pending |
| Optional AWS Budget | `screenshots/14-budget-alert.png` | Pending |
| Final cleanup | `screenshots/15-final-cleanup.png` | Pending |

## 2. Environment Information

Complete before making changes:

| Field | Recorded value |
|---|---|
| AWS account alias or masked account | `________________________` |
| AWS Region | `________________________` |
| Week 2 start date | `________________________` |
| Week 2 end date | `________________________` |
| Actual Week 2 Cost Explorer total | `$_______________________` |
| Validation instance ID | `i-_______________________` |
| Validation root volume ID | `vol-_____________________` |
| Unattached test volume ID | `vol-_____________________` |

## 3. Initial Inventory

Set the Region:

```bash
export AWS_REGION=us-east-1
```

Record the current CloudBootcamp instances:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters \
    "Name=tag:Project,Values=CloudBootcamp" \
    "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table
```

Record current project volumes:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=tag:Project,Values=CloudBootcamp" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType]' \
  --output table
```

Record unattached volumes:

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters "Name=status,Values=available" \
  --query 'Volumes[].[VolumeId,Size,CreateTime]' \
  --output table
```

### Initial finding

```text
The original M2.08 resources were: ________________________________
The CLI currently returned: ______________________________________
Unattached volumes found: ________________________________________
Unused public IPv4/EIPs found: ___________________________________
```

## 4. Temporary Validation Environment

Record the temporary resources created for M2.10:

| Resource | Configuration | ID | Created at | Evidence |
|---|---|---|---|---|
| EC2 instance | Amazon Linux, `t3.small`, no public IPv4 | `i-________` | `________` | `10-before-t3-small.png` |
| Root EBS | 8 GiB `gp3`, delete on termination | `vol-________` | `________` | `10-before-t3-small.png` |
| Test EBS | 1 GiB `gp3`, unattached | `vol-________` | `________` | `12-unattached-volume-before.png` |

Tags used:

```text
Project     = CloudBootcamp
Environment = Lab
Lab         = M2.10
Owner       = HafizAQ
Purpose     = CostValidation
```

For the unattached volume:

```text
Purpose = UnattachedWasteDemo
```

## 5. Utilization Review

Record the observed metrics from the EC2 Monitoring tab:

| Metric | Result |
|---|---:|
| Observation start | `________________` |
| Observation end | `________________` |
| Average CPUUtilization | `________ %` |
| Maximum CPUUtilization | `________ %` |
| Network activity | `________________` |
| Right-sizing decision | `Approved / Not approved` |

Reason for the decision:

```text
__________________________________________________________________
__________________________________________________________________
```

## 6. Optimization 1 — Right-size EC2

### Before state

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids i-REPLACE_ME \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table
```

Recorded result:

```text
Instance ID: ______________________
Instance type: t3.small
State: ____________________________
Public IPv4: ______________________
```

### Change performed

```bash
INSTANCE_ID=i-REPLACE_ME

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

### After state

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[InstanceId,InstanceType,State.Name]' \
  --output table
```

Implementation record:

| Field | Value |
|---|---|
| Date/time | `________________________` |
| Instance ID | `i-______________________` |
| Before | `t3.small` |
| After | `t3.micro` |
| Status | `Pending / Completed / Failed` |
| Projected monthly saving | `$7.592` |
| Evidence | `screenshots/11-after-t3-micro.png` |
| Notes | `________________________` |

## 7. Optimization 2 — Delete Unattached EBS

### Before state

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters \
    "Name=status,Values=available" \
    "Name=tag:Lab,Values=M2.10" \
    "Name=tag:Purpose,Values=UnattachedWasteDemo" \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType,CreateTime]' \
  --output table
```

Safety verification:

| Check | Result |
|---|---|
| Correct volume ID | `Yes / No` |
| State is `available` | `Yes / No` |
| Correct M2.10 tags | `Yes / No` |
| Required data present | `No / Yes — stop deletion` |
| Snapshot required | `No / Yes — create first` |

### Change performed

```bash
WASTE_VOLUME_ID=vol-REPLACE_ME

aws ec2 delete-volume \
  --region "$AWS_REGION" \
  --volume-id "$WASTE_VOLUME_ID"
```

### After state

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

Implementation record:

| Field | Value |
|---|---|
| Date/time | `________________________` |
| Volume ID | `vol-____________________` |
| Before | `1 GiB gp3, available` |
| After | `Deleted` |
| Status | `Pending / Completed / Failed` |
| Projected monthly saving | `$0.080` |
| Evidence | `screenshots/13-unattached-volume-deleted.png` |
| Notes | `________________________` |

## 8. Optional Optimization — Stop Outside Lab Hours

Stop the instance after the lab session:

```bash
aws ec2 stop-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Record:

| Field | Value |
|---|---|
| Stop date/time | `________________________` |
| Instance state after command | `stopped / other` |
| Planned monthly runtime | `160 hours` |
| Projected scheduled cost | `$2.304/month` |
| Evidence | `________________________` |

## 9. Optional Bonus — AWS Budget

Budget configuration:

| Setting | Value |
|---|---|
| Budget name | `CloudBootcamp-Monthly-50` |
| Budget type | Monthly cost budget |
| Limit | `$50` |
| Actual alert | 50% or `$25` |
| Critical alert | 80% or `$40` |
| Forecast alert | 100% or `$50` |
| Status | `Pending / Completed` |

## 10. Final Cleanup

After all screenshots are captured, terminate the temporary instance:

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

Verify Elastic IP allocations:

```bash
aws ec2 describe-addresses \
  --region "$AWS_REGION" \
  --query 'Addresses[].[AllocationId,PublicIp,AssociationId,InstanceId]' \
  --output table
```

Cleanup record:

| Field | Value |
|---|---|
| Temporary instance terminated | `Yes / No` |
| Tagged unattached volumes remaining | `0 / ______` |
| Unused Elastic IPs remaining | `0 / ______` |
| Cleanup date/time | `________________________` |
| Final evidence | `screenshots/15-final-cleanup.png` |

## 11. Final Change Summary

| No. | Optimization | Before | After | Status | Monthly saving |
|---:|---|---|---|---|---:|
| 1 | EC2 right-sizing | `t3.small` | `t3.micro` | `________` | `$7.592` |
| 2 | Delete unattached EBS | 1 GiB `gp3` | Deleted | `________` | `$0.080` |
| 3 | Stop outside lab hours | 730 hours/month | 160 hours/month | `________` | Additional `$5.928` after right-sizing |
|  | **Two required optimizations total** | `$15.904/month` | `$8.232/month` |  | **`$7.672/month`** |

## 12. Validation

```text
Two required optimizations completed: Yes / No
Projected reduction: 48.24%
Required reduction: 30%
Success criterion achieved: Yes / No
```
