# Cost Analysis Report

## Environment Overview
The environment consists of:
- 1 × t3.micro (168 hrs/week)
- 1 × t3.small (120 hrs/week)
- 3 × 8GB EBS volumes

## Weekly Compute Costs

t3.micro:
168 hrs × $0.0104/hr = $1.75

t3.small:
120 hrs × $0.0208/hr = $2.50

Total Weekly Compute: $4.25

## Storage Costs

3 volumes × 8GB = 24GB total
24GB × $0.08/GB = $1.92/month

## Projected Monthly Cost

Weekly compute × 4 = ~$17
Storage = $1.92
Estimated Monthly Total = ~$18.92
