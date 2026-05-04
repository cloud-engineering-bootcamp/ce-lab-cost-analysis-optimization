# Cost Analysis - Week 2 AWS Usage

## Region
eu-central-1 (Frankfurt)

---

## EC2 Instances

```bash
# All instances
aws ec2 describe-instances \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
  --output table

# Running only
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,PublicIpAddress]' \
  --output table

# Stopped only
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=stopped" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType]' \
  --output table
```

### Running Instances (6)

| Instance ID           | Type      | State   | Public IP        |
|-----------------------|-----------|---------|-----------------|
| i-0f2345d6577b63952   | t3.micro  | running | 3.120.243.44    |
| i-02af174750dfb96af   | t3.micro  | running | 35.157.150.73   |
| i-021fb2a0e5882f416   | t3.micro  | running | 3.126.209.56    |
| i-0d07c84c9e6f4086c   | t3.micro  | running | 18.196.8.29     |
| i-007099a0cecbfc1db   | t3.micro  | running | 35.159.129.43   |
| i-00bfb911860fdba4e   | t3.micro  | running | 3.124.205.22    |

### Stopped Instances (3)

| Instance ID           | Type      | State   |
|-----------------------|-----------|---------|
| i-0423e925a5610b4ef   | t3.micro  | stopped |
| i-0be8ac2429fd0e8b4   | t3.micro  | stopped |
| i-093f98279195ce0d9   | t3.micro  | stopped |

**Total EC2:** 9 instances (6 running, 3 stopped)

---

## EBS Volumes

```bash
# All volumes with state and type
aws ec2 describe-volumes \
  --query 'Volumes[].[VolumeId,Size,State,VolumeType]' \
  --output table

# Unattached volumes (potential waste)
aws ec2 describe-volumes \
  --filters "Name=status,Values=available" \
  --query 'Volumes[].[VolumeId,Size,CreateTime]' \
  --output table
```

| Volume ID              | Size | State  | Type |
|------------------------|------|--------|------|
| vol-0065d920bb2599d8d  | 8 GB | in-use | gp3  |
| vol-0e2e4dada198552e6  | 8 GB | in-use | gp3  |
| vol-06bf2ded1d0e25fbc  | 8 GB | in-use | gp3  |
| vol-0887ffe324b4a3892  | 8 GB | in-use | gp3  |
| vol-095e8316761066c4a  | 8 GB | in-use | gp3  |
| vol-011a2adbf64562f86  | 8 GB | in-use | gp3  |
| vol-04186de2742cef602  | 8 GB | in-use | gp3  |
| vol-0854e94d92b803e59  | 8 GB | in-use | gp3  |
| vol-03f20f71f90e13fbe  | 8 GB | in-use | gp3  |

**Total EBS:** 9 volumes × 8 GB = 72 GB (all attached, none unattached)

---

## RDS

```bash
# RDS instance details
aws rds describe-db-instances \
  --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceClass,Engine,DBInstanceStatus,Endpoint.Address]' \
  --output table

# Storage and Multi-AZ info
aws rds describe-db-instances \
  --query 'DBInstances[].[DBInstanceIdentifier,AllocatedStorage,StorageType,MultiAZ]' \
  --output table
```

| Identifier               | Class         | Engine | Status    | Multi-AZ | Storage |
|--------------------------|---------------|--------|-----------|----------|---------|
| database-troubleshooting | db.t4g.micro  | MySQL  | available | No       | 20 GB (gp2) |

---

## S3

```bash
# List buckets
aws s3 ls

# Bucket sizes
aws s3api list-buckets --query 'Buckets[].Name' --output text | tr '\t' '\n' | while read bucket; do
  echo "Bucket: $bucket"
  aws s3 ls s3://$bucket --recursive --human-readable --summarize | grep "Total Size"
done
```

| Bucket                          | Size   |
|---------------------------------|--------|
| eric-borba-bootcamp-bucket-2026 | 9 Bytes |

---

## Networking

```bash
# VPC
aws ec2 describe-vpcs \
  --query 'Vpcs[].[VpcId,CidrBlock,State]' \
  --output table

# Subnets
aws ec2 describe-subnets \
  --query 'Subnets[].[SubnetId,VpcId,CidrBlock,AvailabilityZone]' \
  --output table

# Elastic IPs
aws ec2 describe-addresses \
  --query 'Addresses[].[PublicIp,InstanceId,AllocationId]' \
  --output table

# Load Balancers
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[].[LoadBalancerName,DNSName,State.Code]' \
  --output table
```

- **VPC:** vpc-0eeea26d366acd499 (172.31.0.0/16)
- **Subnets:** 6 subnets across eu-central-1a, 1b, 1c
- **Load Balancers:** None
- **Elastic IPs:** None

---

## Security Groups

```bash
# All security groups
aws ec2 describe-security-groups \
  --query 'SecurityGroups[].[GroupId,GroupName,VpcId]' \
  --output table

# Groups with no inbound rules (potentially unused)
aws ec2 describe-security-groups \
  --query 'SecurityGroups[?length(IpPermissions)==`0`].[GroupId,GroupName]' \
  --output table
```

- **Total:** 20 security groups
- **No inbound rules (unused):** sg-05944d8e0088b8759 (ec2-rds-3), sg-0d181d703f03d44d7 (ec2-rds-1), sg-0158445ffbf159c46 (ec2-rds-2)

---

## Cost Explorer

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-05-01,End=2026-05-31 \
  --granularity MONTHLY \
  --metrics "UnblendedCost"
```

> Note: Cost Explorer showed ~$0 for the current billing period as it was queried early in the month. Costs below are calculated from resource inventory.

---

## Cost Calculations

### EC2 (t3.micro @ $0.0114/hr in eu-central-1)

```
Running instances: 6 × 168 hours/week × $0.0114/hr = $11.49/week
Stopped instances: $0 (no compute charge while stopped)
```

### EBS (gp3 @ $0.088/GB/month in eu-central-1)

```
9 volumes × 8 GB × $0.088/GB/month = $6.34/month
Note: Stopped instances still incur EBS storage costs.
```

### RDS (db.t4g.micro @ $0.016/hr + storage)

```
Compute: 730 hours/month × $0.016/hr = $11.68/month
Storage: 20 GB × $0.115/GB/month (gp2) = $2.30/month
RDS subtotal: ~$13.98/month
```

### S3

```
9 Bytes — essentially $0.00
```

### Weekly Summary

| Service         | Weekly Cost | Monthly Cost |
|-----------------|-------------|--------------|
| EC2 (running)   | $11.49      | ~$49.77      |
| EC2 (stopped)   | $0.00       | $0.00        |
| EBS (all vols)  | $1.59       | $6.34        |
| RDS             | $3.50       | $13.98       |
| S3              | ~$0.00      | ~$0.00       |
| **Total**       | **~$16.57** | **~$70.09**  |

---

## Observations

- **No unattached EBS volumes** — good hygiene.
- **3 stopped instances** still accumulate EBS costs. They should be evaluated for termination.
- **RDS instance** (`database-troubleshooting`) appears to be a lab/troubleshooting resource — may not need to run 24/7.
- **No Elastic IPs** in use — no idle EIP charges.
- **No Load Balancers** active — no LB charges.
- **20 security groups** present; ec2-rds-1, ec2-rds-2, ec2-rds-3 have no inbound rules and appear unused.
