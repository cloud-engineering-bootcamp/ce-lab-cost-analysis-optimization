# Cost Optimization Plan

## Current State
- Total monthly cost: ~$70.09
- Instances: 6 running, 3 stopped
- EBS volumes: 9 × 8 GB (all in-use, including stopped instances)
- RDS: 1 × db.t4g.micro running 24/7
- Average EC2 utilization: low (lab/bootcamp workloads)

---

## Identified Optimizations

### 1. Terminate stopped instances
The 3 stopped instances (i-0423e925a5610b4ef, i-0be8ac2429fd0e8b4, i-093f98279195ce0d9) are not running but their attached EBS volumes continue to incur storage costs. Terminating them will also delete their volumes automatically.

- **Savings:** 3 volumes × 8 GB × $0.088/GB/month = **~$2.11/month**

### 2. Stop the RDS instance when not in use
The `database-troubleshooting` RDS instance is clearly a lab-specific resource. It does not need to run 24/7. RDS instances can be stopped for up to 7 days at a time (AWS auto-restarts after 7 days, but it can be stopped again immediately).

- **Savings (stopped ~75% of the time):** $11.68/month × 0.75 = **~$8.76/month** on compute; storage cost ($2.30/month) still applies

### 3. Convert running EC2 instances to Reserved Instances (1-year, No Upfront)
The 6 running t3.micro instances appear to be persistent lab infrastructure. Switching from On-Demand to 1-year No Upfront Reserved Instances reduces the hourly rate from $0.0114 to $0.0069 — a ~39% discount on EC2 compute.

This is a commitment to use the instance type for 1 year, so it is most appropriate for the instances that run continuously (e.g. web server, bastion). If only 3 of the 6 running instances are consistently on, converting just those 3 still yields meaningful savings.

| Scenario              | On-Demand/month | Reserved/month | Savings/month |
|-----------------------|-----------------|----------------|---------------|
| Convert all 6         | $49.77          | $30.46         | **$19.31**    |
| Convert 3 (stable)    | $24.89          | $15.23         | **$9.66**     |

- **Recommended:** Convert at least 3 stable running instances to 1-year No Upfront RIs
- **Savings:** **~$9.66–$19.31/month**

---

## Implementation Priority

### 1. Quick wins (this week)
- Terminate the 3 stopped EC2 instances
- Stop the RDS `database-troubleshooting` instance

### 2. Medium term (this month)
- Purchase Reserved Instance commitments for the stable running EC2 instances via the AWS Console → EC2 → Reserved Instances → Purchase

### 3. Long term (planning)
- Set up a billing budget alert at $50/month
- Revisit Reserved Instance coverage as lab progresses and stable instances become clearer

---

## Projected Savings

| Optimization                                    | Monthly Savings |
|-------------------------------------------------|-----------------|
| Terminate 3 stopped instances (EBS)             | $2.11           |
| Stop RDS when not in use (~75%)                 | $8.76           |
| Reserved Instances for 3 stable EC2 instances   | $9.66           |
| **Total**                                       | **~$20.53/month** |

- **Current monthly cost:** ~$70.09
- **Optimized monthly cost:** ~$49.56
- **Savings:** ~$20.53/month (**~29.3% reduction**)
- **Annual savings:** ~$246.36/year

> If all 6 running instances are converted to Reserved Instances, monthly savings reach ~$30.18 (~**43% reduction**), well above the 30% target.
