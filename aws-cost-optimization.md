---
name: aws-cost-optimization
description: Use when analyzing and optimizing costs for VMware-to-AWS migration. Covers pre-migration cost baselining (VMware licensing, hardware, datacenter), EC2 right-sizing via Compute Optimizer, Cost Explorer queries for migration tracking, Reserved Instance and Savings Plans analysis, cost anomaly detection, budget setup, cost allocation tags, and pre/post migration cost comparison reporting. Trigger for unexpected cost spikes, over-provisioned instances, orphaned resources, and migration ROI analysis.
---

# AWS Cost Optimization for VMware Migration Skill

## 1. Establish cost optimization context

- Confirm the migration project tag key/value (e.g., `project:vmware-migration`).
- Confirm the AWS account(s) in scope: planning, discovery, target account(s).
- Confirm the target Region for cost analysis.
- Confirm the VMware environment baseline: number of hosts, VMs, vSphere/vSAN licensing tier.
- Determine the migration phase: pre-migration planning, active migration, or post-migration optimization.

## 2. Pre-migration cost baseline

### VMware cost inventory

Capture the full on-premises cost profile before migration:

| Category | Items to Capture |
|----------|-----------------|
| Licensing | vSphere per-CPU, vCenter Server, vSAN, NSX, vRealize Suite |
| Hardware | Server depreciation, storage arrays, network switches, HCI nodes |
| Datacenter | Power, cooling, rack space, physical security, insurance |
| Operations | VMware admin FTEs, training, support contracts (SNS) |
| Network | WAN circuits, MPLS links, internet egress, load balancers |

### TCO estimation formula

```
Annual VMware TCO = Licensing + Hardware_Amortization + Datacenter + Ops_Labor + Network
Annual AWS TCO    = EC2 + EBS + Data_Transfer + Support_Plan + Migration_One_Time / Amortization_Years
Savings           = VMware_TCO - AWS_TCO
ROI%              = (Savings / Migration_One_Time_Cost) * 100
```

## 3. EC2 right-sizing with Compute Optimizer

After migrated instances have been running for at least 14 days, Compute Optimizer generates recommendations.

```bash
# Get recommendations for all EC2 instances in a region
aws compute-optimizer get-ec2-instance-recommendations --region REGION

# Get recommendations for a specific instance
aws compute-optimizer get-ec2-instance-recommendations \
  --instance-arns arn:aws:ec2:REGION:ACCOUNT:instance/i-xxx

# Export recommendations to S3
aws compute-optimizer export-ec2-instance-recommendations \
  --s3-destination-config bucket=BUCKET,keyPrefix=compute-optimizer/ \
  --region REGION

# Check Compute Optimizer enrollment status
aws compute-optimizer get-enrollment-status --region REGION

# Opt in to Compute Optimizer (if not already enrolled)
aws compute-optimizer update-enrollment-status --status Active --region REGION
```

### Interpreting recommendations

| Finding | Action |
|---------|--------|
| OVER_PROVISIONED | Downsize to recommended instance type |
| UNDER_PROVISIONED | Upsize or investigate performance issues |
| OPTIMIZED | No action needed |
| NOT_OPTIMIZED | Review utilization patterns |

## 4. Cost Explorer queries for migration cost tracking

### Monthly cost by service

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

### Migration-specific costs (tagged resources)

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity DAILY \
  --metrics UnblendedCost \
  --filter '{"Tags":{"Key":"project","Values":["vmware-migration"]}}'
```

### Cost by instance type (for right-sizing validation)

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost UsageQuantity \
  --group-by Type=DIMENSION,Key=INSTANCE_TYPE \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["Amazon Elastic Compute Cloud - Compute"]}}'
```

### Cost by linked account (multi-account migrations)

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=LINKED_ACCOUNT
```

## 5. Reserved Instance analysis

### Check current RI coverage

```bash
aws ce get-reservation-coverage \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --group-by Type=DIMENSION,Key=INSTANCE_TYPE
```

### Get RI purchase recommendations

```bash
aws ce get-reservation-purchase-recommendation \
  --service "Amazon Elastic Compute Cloud - Compute"
```

### Check RI utilization

```bash
aws ce get-reservation-utilization \
  --time-period Start=2026-01-01,End=2026-02-01 \
  --group-by Type=DIMENSION,Key=INSTANCE_TYPE
```

### RI decision framework for migration

| Migration Phase | RI Strategy |
|----------------|-------------|
| Pre-migration (0-3 months) | No RIs; use On-Demand for flexibility |
| Active migration (3-6 months) | Convertible RIs for known base load only |
| Post-migration (6+ months) | Standard 1-year RIs for stable workloads |
| Fully optimized (12+ months) | 3-year RIs or Savings Plans for predictable spend |

## 6. Savings Plans analysis

### Check Savings Plans coverage

```bash
aws ce get-savings-plans-coverage \
  --time-period Start=2026-01-01,End=2026-02-01
```

### Get Savings Plans purchase recommendations

```bash
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP \
  --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT \
  --lookback-period-in-days THIRTY_DAYS
```

### Check Savings Plans utilization

```bash
aws ce get-savings-plans-utilization \
  --time-period Start=2026-01-01,End=2026-02-01
```

### Savings Plans vs Reserved Instances

| Factor | Savings Plans | Reserved Instances |
|--------|--------------|-------------------|
| Flexibility | Applies across instance families, regions, OS | Locked to instance type, region, OS |
| Discount depth | Up to 72% | Up to 72% |
| Best for migration | Yes (Compute SP) | Only after workloads stabilize |
| Recommendation | Start with Compute SP post-migration | Layer on Standard RIs for steady state |

## 7. Cost comparison reporting (pre vs post migration)

### Pre/post cost comparison query

```bash
# Pre-migration month
aws ce get-cost-and-usage \
  --time-period Start=2025-12-01,End=2026-01-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE

# Post-migration month
aws ce get-cost-and-usage \
  --time-period Start=2026-02-01,End=2026-03-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

### Cost trend over migration period

```bash
aws ce get-cost-and-usage \
  --time-period Start=2025-10-01,End=2026-03-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

### Forecast post-migration costs

```bash
aws ce get-cost-forecast \
  --time-period Start=2026-03-01,End=2026-06-01 \
  --metric UNBLENDED_COST \
  --granularity MONTHLY
```

## 8. Cost anomaly detection

### Get recent cost anomalies

```bash
aws ce get-anomalies \
  --date-interval '{"StartDate":"2026-01-01","EndDate":"2026-02-01"}'
```

### Create an anomaly monitor for migration costs

```bash
aws ce create-anomaly-monitor \
  --anomaly-monitor '{"MonitorName":"vmware-migration-monitor","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}'
```

### Create anomaly subscription for alerts

```bash
aws ce create-anomaly-subscription \
  --anomaly-subscription '{
    "SubscriptionName": "migration-cost-alerts",
    "MonitorArnList": ["arn:aws:ce::ACCOUNT:anomalymonitor/MONITOR_ID"],
    "Subscribers": [{"Address": "team@example.com", "Type": "EMAIL"}],
    "Frequency": "DAILY",
    "ThresholdExpression": {"Dimensions": {"Key": "ANOMALY_TOTAL_IMPACT_ABSOLUTE", "Values": ["100"], "MatchOptions": ["GREATER_THAN_OR_EQUAL"]}}
  }'
```

## 9. Budget setup for migration project

### Create a cost budget for migration

```bash
aws budgets create-budget --account-id ACCOUNT_ID --budget '{
  "BudgetName": "vmware-migration-budget",
  "BudgetLimit": {"Amount": "10000", "Unit": "USD"},
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "CostFilters": {"TagKeyValue": ["user:project$vmware-migration"]}
}' --notifications-with-subscribers '[{
  "Notification": {
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 80,
    "ThresholdType": "PERCENTAGE"
  },
  "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "team@example.com"}]
}]'
```

### Check budget status

```bash
aws budgets describe-budgets --account-id ACCOUNT_ID
aws budgets describe-budget --account-id ACCOUNT_ID --budget-name vmware-migration-budget
```

## 10. Cost allocation tags strategy

### Recommended tag schema for migration

| Tag Key | Example Values | Purpose |
|---------|---------------|---------|
| `project` | `vmware-migration` | Cost allocation to migration project |
| `environment` | `staging`, `production` | Distinguish replication vs production |
| `migration-wave` | `wave-1`, `wave-2` | Track costs per migration wave |
| `source-vm` | `vm-webserver-01` | Map AWS cost back to source VM |
| `cost-center` | `it-infrastructure` | Business unit allocation |
| `migration-phase` | `replication`, `testing`, `cutover` | Track costs by migration stage |

### Activate cost allocation tags

```bash
# Activate user-defined tags for Cost Explorer
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status '[
    {"TagKey": "project", "Status": "Active"},
    {"TagKey": "environment", "Status": "Active"},
    {"TagKey": "migration-wave", "Status": "Active"}
  ]'

# List current cost allocation tag status
aws ce list-cost-allocation-tags
```

Note: Cost allocation tags take up to 24 hours to appear in Cost Explorer after activation.

## 11. Troubleshoot cost issues

### Unexpected cost spikes

| Symptom | Investigation |
|---------|--------------|
| High EC2 costs | Check for over-provisioned instances via Compute Optimizer; look for unintended instance types from test launches |
| High EBS costs | Look for orphaned volumes from terminated test/cutover instances: `aws ec2 describe-volumes --filters Name=status,Values=available` |
| High data transfer | Check cross-AZ and cross-Region transfers; review VPC endpoints vs NAT Gateway usage |
| Replication costs | MGN replication servers (t3.small) run 24/7 during active replication; finalize cutover to stop |
| Snapshot costs | Old MGN snapshots not cleaned up; check: `aws ec2 describe-snapshots --owner-ids self --filters Name=description,Values="*mgn*"` |

### Over-provisioned instances

```bash
# Find instances with low CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-02-01T00:00:00Z --end-time 2026-02-28T00:00:00Z \
  --period 86400 --statistics Average

# Find instances with low memory (requires CloudWatch agent)
aws cloudwatch get-metric-statistics \
  --namespace CWAgent --metric-name mem_used_percent \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-02-01T00:00:00Z --end-time 2026-02-28T00:00:00Z \
  --period 86400 --statistics Average
```

### Orphaned resources

```bash
# Unattached EBS volumes
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[*].[VolumeId,Size,CreateTime]' --output table

# Unused Elastic IPs
aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]' --output table

# Old snapshots (older than 90 days)
aws ec2 describe-snapshots --owner-ids self \
  --query 'Snapshots[?StartTime<`2025-12-01`].[SnapshotId,VolumeSize,StartTime,Description]' \
  --output table

# Stopped instances still incurring EBS costs
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=stopped \
  --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,LaunchTime]' --output table
```

For operating guidance, read `references/operations.md`.
For official links, read `references/official-links.md`.

## 12. Boundary with adjacent skills

- Use `$aws-transform` for MGN replication, test/cutover lifecycle, and discovery operations.
- Use `$aws` for foundational IAM, VPC, KMS, Route53/ELB/ACM, and broader account operations.
- Use `$terraform-skill` for infrastructure-as-code cost estimation with `infracost` or Terraform plan review.
