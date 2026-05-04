# Implementation Log

## Status: Planned / In Progress

---

## Optimization 1 — Terminate Stopped EC2 Instances

**Status:** Done

**Instances to terminate:**
- i-0423e925a5610b4ef (t3.micro, stopped)
- i-0be8ac2429fd0e8b4 (t3.micro, stopped)
- i-093f98279195ce0d9 (t3.micro, stopped)

**Command:**
```bash
aws ec2 terminate-instances \
  --instance-ids i-0423e925a5610b4ef i-0be8ac2429fd0e8b4 i-093f98279195ce0d9
```

**Expected outcome:** 3 instances terminated; associated EBS volumes deleted automatically.

**Estimated savings:** ~$2.11/month

**Date completed:** 04/05/2026

---

## Optimization 2 — Stop RDS Instance When Not in Use

**Status:** Done

**Instance:** `database-troubleshooting` (db.t4g.micro, MySQL, eu-central-1)

**Command to stop:**
```bash
aws rds stop-db-instance \
  --db-instance-identifier database-troubleshooting
```

**Command to restart when needed:**
```bash
aws rds start-db-instance \
  --db-instance-identifier database-troubleshooting
```

**Note:** AWS automatically restarts stopped RDS instances after 7 days. Stop again as needed.

**Estimated savings:** ~$8.76/month (assuming stopped ~75% of the time)

**Date completed:** 04/05/2026

---

## Optimization 3 — Purchase Reserved Instances for Stable EC2 Instances

**Status:** ⬜ Pending

**Recommended:** Purchase 1-year No Upfront Reserved Instances for 3–6 of the stable running t3.micro instances (eu-central-1).

**How to purchase (AWS Console):**
1. Go to EC2 → Reserved Instances → Purchase Reserved Instances
2. Select: Platform = Linux/UNIX, Instance type = t3.micro, Region = eu-central-1, Tenancy = Default
3. Term = 1 year, Offering = No Upfront
4. Quantity = 3 (conservative) or 6 (aggressive)

**Pricing:**
- On-Demand rate: $0.0114/hr per instance
- Reserved 1-yr No Upfront rate: $0.0069/hr per instance (~39% savings)

**Estimated savings:**
- 3 RIs: ~$9.66/month
- 6 RIs: ~$19.31/month

**Note:** This is a 1-year commitment. Only purchase RIs for instances you expect to keep running throughout the bootcamp and beyond.

**Date completed:** ___________

---

## Change Log

| Date | Action | Resource | Result |
|------|--------|----------|--------|
|      |        |          |        |

---

## Notes

- No unattached EBS volumes were found — no cleanup needed there.
- S3 bucket (`eric-borba-bootcamp-bucket-2026`) contains only 9 bytes — no action needed.
- No Elastic IPs or Load Balancers found — no idle resource charges.
