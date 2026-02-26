# Cost Optimization Plan

## Current State
- Monthly cost: ~$18.92
- 2 running instances
- 1 stopped instance
- Low CPU utilization on t3.small (5%)

## Identified Optimizations

1. Terminate unused stopped instance
   - Savings: $0.64/month

2. Downgrade t3.small to t3.micro
   - Savings: ~$15/month

3. Consider 1-year Reserved Instance
   - Savings: ~$180/year

## Implementation Priority

1. Terminate unused resources (Immediate)
2. Right-size underutilized instances (Short term)
3. Reserved pricing for stable workloads (Long term)

## Projected Savings

Estimated reduction: ~50%
New projected monthly cost: ~$9–10
