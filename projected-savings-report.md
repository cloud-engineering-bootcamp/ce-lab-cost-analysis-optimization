# Projected Savings Report

## Baseline: Current Monthly Cost

| Service         | Monthly Cost |
|-----------------|--------------|
| EC2 (6 running t3.micro, On-Demand) | $49.77 |
| EBS (9 × 8 GB gp3)                  | $6.34  |
| RDS (db.t4g.micro + 20 GB gp2)      | $13.98 |
| S3                                  | ~$0.00 |
| **Total**                           | **$70.09** |

---

## Optimizations & Individual Impact

### Optimization 1 — Terminate Stopped Instances
Terminating the 3 stopped EC2 instances (i-0423e925a5610b4ef, i-0be8ac2429fd0e8b4, i-093f98279195ce0d9) removes their attached EBS volumes.

| Before | After | Monthly Saving |
|--------|-------|----------------|
| 3 × 8 GB gp3 = $2.11/month | $0.00 | **$2.11** |

---

### Optimization 2 — Stop RDS Instance When Not in Use
Stopping the `database-troubleshooting` RDS instance when not actively used (~75% of the time) eliminates most of its compute cost. Storage ($2.30/month) continues to apply.

| Before | After | Monthly Saving |
|--------|-------|----------------|
| $11.68 compute + $2.30 storage = $13.98 | $2.92 compute + $2.30 storage = $5.22 | **$8.76** |

---

### Optimization 3 — Reserved Instances for Stable EC2 Instances
Switching from On-Demand to 1-year No Upfront Reserved Instances reduces the hourly rate from $0.0114 to $0.0069 per instance (~39% discount).

#### Conservative scenario — 3 Reserved Instances

| Before | After | Monthly Saving |
|--------|-------|----------------|
| 3 × $8.32 = $24.89 (On-Demand) | 3 × $5.04 = $15.23 (Reserved) | **$9.66** |

#### Aggressive scenario — 6 Reserved Instances

| Before | After | Monthly Saving |
|--------|-------|----------------|
| 6 × $8.32 = $49.77 (On-Demand) | 6 × $5.04 = $30.46 (Reserved) | **$19.31** |

---

## Combined Projections

### Conservative (3 Reserved Instances)

| Optimization                        | Monthly Saving | Annual Saving |
|-------------------------------------|----------------|---------------|
| Terminate stopped instances         | $2.11          | $25.32        |
| Stop RDS when not in use            | $8.76          | $105.12       |
| Reserved Instances (3 instances)    | $9.66          | $115.92       |
| **Total**                           | **$20.53**     | **$246.36**   |

- **Optimized monthly cost:** $49.56
- **Reduction:** 29.3%

### Aggressive (6 Reserved Instances)

| Optimization                        | Monthly Saving | Annual Saving |
|-------------------------------------|----------------|---------------|
| Terminate stopped instances         | $2.11          | $25.32        |
| Stop RDS when not in use            | $8.76          | $105.12       |
| Reserved Instances (6 instances)    | $19.31         | $231.72       |
| **Total**                           | **$30.18**     | **$362.16**   |

- **Optimized monthly cost:** $39.91
- **Reduction:** 43.1% ✅ (exceeds 30% target)

---

## Summary

| Scenario     | Monthly Cost | Monthly Saving | % Reduction | Annual Saving |
|--------------|-------------|----------------|-------------|---------------|
| Current      | $70.09      | —              | —           | —             |
| Conservative | $49.56      | $20.53         | 29.3%       | $246.36       |
| Aggressive   | $39.91      | $30.18         | **43.1%**   | $362.16       |

> The aggressive scenario (converting all 6 running instances to Reserved Instances) comfortably exceeds the 30% savings target. The conservative scenario approaches it and can be upgraded to aggressive at any point by purchasing the remaining 3 RIs.
