# Projected Savings Report — Lab M2.10

**Student:** Hafiz Abdul Quddus  
**Date:** 05 August 2026

## 1. Executive Summary

The Week 2 architecture documented in M2.08 contained four EC2 instances: a `t3.small` bastion host, a `t3.small` web server, a `t3.medium` application server, and a `t3.medium` database server. M2.08 estimated the architecture at approximately `$93.60/month`.

For M2.10, the same architecture is modeled at `$97.314/month` after adding four assumed 8 GiB `gp3` root volumes and applying exact hourly calculations plus one public IPv4 address.

Because the original Week 2 resources were removed, two cost-saving actions are demonstrated through a minimal validation environment:

1. Right-size one temporary EC2 instance from `t3.small` to `t3.micro`.
2. Delete one unattached 1 GiB `gp3` volume.

These two optimizations reduce the projected validation cost from `$15.904/month` to `$8.232/month`, producing a saving of `$7.672/month` or **48.24%**. This exceeds the lab requirement of at least 30% savings.

## 2. Actual Week 2 Cost

Complete from AWS Cost Explorer before submission:

| Item | Actual amount |
|---|---:|
| EC2 compute | `$__________` |
| EBS / EC2 Other | `$__________` |
| Public IPv4 / network | `$__________` |
| Other | `$__________` |
| Credits or refunds | `$__________` |
| **Total Week 2 cost** | **`$__________`** |

The Cost Explorer amount is the actual historical cost. The calculations below are projections.

## 3. Historical M2.08 Monthly Model

| Resource | Quantity and usage | Monthly cost |
|---|---|---:|
| Bastion EC2 | 1 × `t3.small` × 730 hours | `$15.184` |
| Web EC2 | 1 × `t3.small` × 730 hours | `$15.184` |
| Application EC2 | 1 × `t3.medium` × 730 hours | `$30.368` |
| Database EC2 | 1 × `t3.medium` × 730 hours | `$30.368` |
| EBS root storage | 4 × 8 GiB `gp3` | `$2.560` |
| Public IPv4 | 1 × 730 hours | `$3.650` |
| **Total** |  | **`$97.314/month`** |

## 4. Required Implementation Savings

### Before optimization

| Resource | Monthly cost |
|---|---:|
| `t3.small`, 730 hours | `$15.184` |
| 8 GiB root `gp3` | `$0.640` |
| 1 GiB unattached `gp3` | `$0.080` |
| **Total** | **`$15.904`** |

### After optimization

| Resource | Monthly cost |
|---|---:|
| `t3.micro`, 730 hours | `$7.592` |
| 8 GiB root `gp3` | `$0.640` |
| Unattached volume deleted | `$0.000` |
| **Total** | **`$8.232`** |

### Savings calculation

```text
Monthly saving = $15.904 - $8.232
               = $7.672/month

Savings % = ($7.672 / $15.904) × 100
          = 48.24%

Annual saving = $7.672 × 12
              = $92.064
              = $92.06/year
```

### Result

| Metric | Result |
|---|---:|
| Monthly cost before | `$15.904` |
| Monthly cost after | `$8.232` |
| Monthly saving | `$7.672` |
| Saving percentage | **`48.24%`** |
| Annual saving | `$92.06` |
| Required target | `≥30%` |
| **Target achieved** | **Yes** |

## 5. Savings with Development-Hours Operation

Assumption:

```text
8 hours/day × 5 days/week × 4 weeks = 160 hours/month
```

Optimized scheduled cost:

```text
t3.micro compute: 160 × $0.0104 = $1.664
8 GiB root EBS: 8 × $0.08       = $0.640
------------------------------------------------
Total                              $2.304/month
```

Comparison with the original validation baseline:

```text
Monthly saving = $15.904 - $2.304 = $13.600
Saving % = $13.600 / $15.904 × 100 = 85.51%
Annual saving = $13.600 × 12 = $163.20
```

| Metric | Result |
|---|---:|
| Baseline | `$15.904/month` |
| Scheduled optimized cost | `$2.304/month` |
| Monthly saving | `$13.600` |
| Saving percentage | **`85.51%`** |
| Annual saving | `$163.20` |

## 6. Full M2.08 Architecture Optimization Projection

The full lab architecture can be optimized by:

- Replacing/removing the dedicated bastion after managed access is tested.
- Releasing the bastion public IPv4 address.
- Removing the bastion root EBS volume.
- Right-sizing the web server from `t3.small` to `t3.micro`.
- Right-sizing the application and database servers from `t3.medium` to `t3.small` for the lab model.
- Operating the non-production environment for 160 hours per month.

### Optimized monthly cost

| Resource | Optimized configuration | Monthly cost |
|---|---|---:|
| Web EC2 | `t3.micro`, 160 hours | `$1.664` |
| Application EC2 | `t3.small`, 160 hours | `$3.328` |
| Database EC2 | `t3.small`, 160 hours | `$3.328` |
| Root EBS | 3 × 8 GiB `gp3` | `$1.920` |
| Bastion EC2 | Removed | `$0.000` |
| Public IPv4 | Removed from bastion design | `$0.000` |
| **Optimized total** |  | **`$10.240/month`** |

### Full-architecture saving

```text
Baseline = $97.314/month
Optimized = $10.240/month
Monthly saving = $87.074/month
Saving % = $87.074 / $97.314 × 100 = 89.48%
Annual saving = $87.074 × 12 = $1,044.89/year
```

| Metric | Result |
|---|---:|
| Modeled baseline | `$97.314/month` |
| Optimized lab architecture | `$10.240/month` |
| Monthly saving | `$87.074` |
| Saving percentage | **`89.48%`** |
| Annual saving | `$1,044.89` |

## 7. Savings by Optimization

| Optimization | Projected monthly saving | Confidence | Notes |
|---|---:|---|---|
| Validation EC2 right-sizing | `$7.592` | High | Based on lab rates; verify low utilization |
| Delete 1 GiB unattached volume | `$0.080` | High | Applies after actual deletion |
| Operate `t3.micro` for 160 rather than 730 hours | Additional `$5.928` | High | EBS remains chargeable |
| Remove bastion compute | `$15.184` | Medium | Only after managed access is tested |
| Remove bastion root EBS | `$0.640` | Medium | Assumes 8 GiB root volume |
| Remove one public IPv4 | `$3.650` | High | Applies when no longer allocated/used |
| Right-size remaining historical servers | `$37.960` at 24/7 use | Medium | Requires performance evidence |
| Savings Plan / Reserved pricing | Not included | Variable | Obtain a current AWS recommendation |

## 8. Assumptions and Limitations

- Actual Week 2 spend must come from Cost Explorer.
- The model uses `us-east-1` Linux rates stated in the lab examples.
- Four 8 GiB `gp3` root volumes are assumed for the historical model.
- One public IPv4 address is assumed.
- The full-architecture projection is for a training/development environment.
- Production workloads may require continuous operation, high availability, backups, monitoring, and larger instance sizes.
- Free Tier credits, promotional credits, taxes, data transfer, snapshots, and support charges are excluded.
- Commitment-pricing savings are excluded because current quotes and stable usage history are required.

## 9. Conclusion

The two required M2.10 optimizations produce a projected saving of **48.24%**, exceeding the 30% success requirement. Adding working-hours operation increases the projected saving to **85.51%** for the minimal environment. The broader M2.08 optimization plan indicates a potential **89.48%** reduction for a non-production lab architecture, subject to validation and actual AWS usage requirements.

## 10. Sources

- https://github.com/HafizAQ/ce-lab-architecture-documentation
- https://github.com/cloud-engineering-bootcamp/ce-lab-cost-analysis-optimization
- https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
- https://aws.amazon.com/ebs/pricing/
- https://aws.amazon.com/vpc/pricing/
