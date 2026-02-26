# Implementation Log

## Objective
Reduce ongoing AWS infrastructure costs identified in Cost Explorer.

## Initial Findings

Based on Cost Explorer, the following services were incurring charges:

- EC2 – Other ($27.81)
- EC2 Compute ($10.63)
- Elastic Load Balancing ($9.28)
- VPC ($7.94)

This indicated that compute instances, networking components, and load balancing resources were still active.

---

## Actions Taken

### 1. Terminated EC2 Instances
- Identified running EC2 instances.
- Terminated all instances that were part of the 3-tier architecture project.
- Verified instance state changed to "terminated".

Result:
Stopped further compute charges.

---

### 2. Deleted NAT Gateway
- Located active NAT Gateway in the VPC dashboard.
- Deleted the NAT Gateway to stop hourly networking charges.

Result:
Eliminated high “EC2 – Other” and VPC networking costs.

---

### 3. Removed Elastic Load Balancer
- Navigated to EC2 → Load Balancers.
- Deleted the Application Load Balancer.
- Removed associated target groups.

Result:
Stopped Elastic Load Balancing hourly charges.

---

### 4. Deleted Unused Subnets and Networking Components
- Removed custom subnets created for the 3-tier architecture.
- Detached and deleted the Internet Gateway.
- Cleaned up route tables and security groups where applicable.

---

### 5. Verified Cleanup
- Confirmed no running EC2 instances.
- Confirmed no NAT Gateway present.
- Confirmed no Load Balancers active.
- Checked that no additional resources remained attached to the VPC.

---

## Outcome

All cost-incurring resources related to the 3-tier architecture project have been stopped or deleted.

This prevents further hourly infrastructure charges and reduces the risk of unexpected billing increases.
