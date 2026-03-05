# VMware-to-AWS Migration Knowledge Base (Condensed)

## AWS Transform for VMware

**Lifecycle**: Discovery → Wave Planning → Network Conversion → Replication → Test → Cutover → Finalize

**Prerequisites**:
- AWS Organizations + IAM Identity Center configured
- MGN service-linked role + policies: `AWSApplicationMigrationFullAccess`, `AWSApplicationMigrationAgentInstallationPolicy`
- Network: source → MGN endpoint TCP 443, source → staging TCP 1500, staging → S3/EC2 TCP 443
- No SSL interception on MGN/replication traffic
- Workspace regions: us-east-1, eu-central-1, eu-west-2, ca-central-1, ap-south-1, ap-southeast-2, ap-northeast-1, ap-northeast-2

**Discovery**: Deploy agentless collector OVA in vCenter. Polls every ~60 min. Data stored in S3.
```bash
aws discovery list-configurations --configuration-type SERVER --region us-east-1
```

**Wave Planning**: Group VMs by application affinity, dependency mapping, business criticality.

---

## MGN Operations

**Replication monitoring**:
```bash
aws mgn describe-source-servers --filters '{"isArchived": false}' \
  --query 'items[*].[sourceServerID, lifeCycle.state, dataReplicationInfo.dataReplicationState, dataReplicationInfo.lagDuration]' \
  --output table --region REGION
```

**Healthy**: `CONTINUOUS` replication, `PT0S` lag.
**Warning states**: `INITIAL_SYNC` (in progress), `RESCAN` (re-scanning), `STALLED` (investigate), `DISCONNECTED` (connectivity lost).

**Agent install (Linux)**:
```bash
wget -O ./aws-replication-installer-init \
  https://aws-application-migration-service-REGION.s3.REGION.amazonaws.com/latest/linux/aws-replication-installer-init
chmod +x aws-replication-installer-init
sudo ./aws-replication-installer-init --region REGION --aws-access-key-id KEY --aws-secret-access-key SECRET --no-prompt
```

**Test/Cutover lifecycle**:
```bash
# Launch test instance
aws mgn start-test --source-server-ids s-xxx --region REGION
# Mark test complete
aws mgn mark-as-archived --source-server-id s-xxx  # or finalize-cutover
# Start cutover
aws mgn start-cutover --source-server-ids s-xxx --region REGION
# Finalize (removes replication resources)
aws mgn finalize-cutover --source-server-id s-xxx --region REGION
```

**Troubleshooting stalled replication**: Check TCP 1500 connectivity, staging subnet capacity, EBS volume limits, agent service status (`sudo systemctl status aws-replication-agent`).

---

## VMware Inventory

**Methods**: RVTools (GUI export), PowerCLI, govc CLI, AWS Agentless Collector.

**PowerCLI key commands**:
```powershell
Connect-VIServer -Server vcenter.domain.com -User admin@vsphere.local
Get-VM | Select Name, PowerState, NumCpu, MemoryGB, @{N='DiskGB';E={(Get-HardDisk -VM $_ | Measure -Sum CapacityGB).Sum}}, Guest.OSFullName | Export-Csv inventory.csv
Get-VM | Get-NetworkAdapter | Select Parent, NetworkName, MacAddress | Export-Csv vm-networks.csv
Get-VMHost | Select Name, ConnectionState, NumCpu, MemoryTotalGB, Version | Export-Csv hosts.csv
```

**govc key commands**:
```bash
export GOVC_URL=vcenter.domain.com GOVC_USERNAME=admin@vsphere.local GOVC_PASSWORD='pass' GOVC_INSECURE=true
govc ls /datacenter/vm/
govc vm.info -json /datacenter/vm/* | jq '.virtualMachines[] | {name: .name, cpu: .config.hardware.numCPU, memoryMB: .config.hardware.memoryMB}'
```

**Migration readiness checks**: Verify VMware Tools installed, no ISO mounted, no snapshots, no shared disks, no RDMs, BIOS vs UEFI boot mode.

---

## Network Migration (VMware → AWS)

**Core mapping**:
| VMware | AWS Equivalent |
|---|---|
| vCenter Datacenter | AWS Region |
| Cluster | Availability Zone(s) |
| dvS / vSS | VPC |
| VLAN / Port Group | Subnet |
| NSX DFW Rules | Security Groups (stateful) |
| ESG Firewall | Network ACLs (stateless) |
| ESG NAT | NAT Gateway / Elastic IP |
| ESG Load Balancer | ALB / NLB |
| NSX Tier-0 Router | Transit Gateway |

**Key differences**: No Layer 2 adjacency (AWS is Layer 3). All subnets in VPC route to each other by default. No promiscuous mode. AWS assigns MAC addresses.

**VPC design patterns**:
- **Small (<50 VMs)**: Single VPC, public + private subnets per AZ
- **Medium (50-200 VMs)**: Hub-spoke with Transit Gateway, shared services VPC
- **Large (200+ VMs)**: Multi-account with AWS Organizations, dedicated VPCs per workload tier

**Subnet sizing**: Use /24 (251 IPs) for app tiers, /28 (11 IPs) for small management subnets. Reserve 5 IPs per subnet (AWS).

---

## Observability (Post-Migration)

**CloudWatch agent install via SSM**:
```bash
aws ssm send-command --document-name "AWS-ConfigureAWSPackage" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}' \
  --targets "Key=tag:MigrationSource,Values=vmware"
```

**Key metrics to monitor**: `CPUUtilization`, `mem_used_percent`, `disk_used_percent`, `NetworkIn/Out`, `StatusCheckFailed`.

**Critical alarms to set**:
```bash
# CPU > 90% for 10 min
aws cloudwatch put-metric-alarm --alarm-name "HighCPU-INSTANCE" --metric-name CPUUtilization \
  --namespace AWS/EC2 --statistic Average --period 300 --evaluation-periods 2 --threshold 90 \
  --comparison-operator GreaterThanThreshold --dimensions Name=InstanceId,Value=i-xxx \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:ops-alerts
```

**Log aggregation**: Use CloudWatch agent to ship `/var/log/syslog`, `/var/log/messages`, application logs. Use Log Insights for querying.

**VMware-to-CloudWatch metric comparison**: vCenter CPU Ready → EC2 CPUCreditBalance, vCenter Memory Balloon → mem_used_percent, vCenter Disk Latency → EBS VolumeReadLatency.

---

## Security Posture

**Post-migration security checklist**:
1. GuardDuty enabled: `aws guardduty list-detectors --region REGION`
2. Security Hub enabled: `aws securityhub describe-hub --region REGION`
3. IAM Access Analyzer: `aws accessanalyzer list-analyzers --region REGION`
4. EBS encryption default: `aws ec2 get-ebs-encryption-by-default --region REGION`
5. S3 public access blocked: `aws s3control get-public-access-block --account-id ACCOUNT`

**Critical finding queries**:
```bash
# GuardDuty high-severity findings
aws guardduty list-findings --detector-id ID --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}'
# Security Hub critical findings
aws securityhub get-findings --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}'
```

**IAM review**: Check for unused access keys (>90 days), users without MFA, overly permissive policies (`*:*`), cross-account role trusts.

**Encryption audit**: Verify EBS volumes encrypted, S3 buckets encrypted, RDS instances encrypted. Use `aws ec2 describe-volumes --filters Name=encrypted,Values=false` to find unencrypted volumes.

---

## Cost Optimization

**Pre-migration baseline**: Capture VMware licensing (vSphere, vSAN, NSX), hardware depreciation, datacenter costs, ops labor.

**Post-migration right-sizing** (after 14+ days):
```bash
aws compute-optimizer get-ec2-instance-recommendations --region REGION
```

**Cost tracking**:
```bash
# Monthly cost by service
aws ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
# Cost by migration tag
aws ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-02-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --filter '{"Tags":{"Key":"project","Values":["vmware-migration"]}}'
```

**Quick wins**: Stop idle instances, delete orphaned EBS volumes/snapshots, right-size over-provisioned instances, purchase Reserved Instances or Savings Plans for steady-state workloads.

---

## DuploCloud Import

**Workflow**: Migrated EC2 → Create AMI → Import into DuploCloud Tenant

**Create AMI from migrated instance**:
```bash
aws ec2 create-image --instance-id i-xxx --name "migrated-vm-YYYY-MM-DD" --no-reboot
aws ec2 wait image-available --image-ids ami-xxx
```

**DuploCloud Terraform import**:
```hcl
resource "duplocloud_aws_host" "migrated_vm" {
  tenant_id     = data.duplocloud_tenant.target.id
  friendly_name = "migrated-webserver"
  image_id      = "ami-xxx"
  capacity       = "t3.large"
  agent_platform = 0  # Linux
  zone           = 0  # AZ index
  cloud          = 0  # AWS
}
```

**DuploCloud API import**:
```bash
curl -s -X POST "https://DUPLO_HOST/subscriptions/TENANT_ID/NativeHostV2" \
  -H "Authorization: Bearer $DUPLO_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"FriendlyName":"migrated-vm","ImageId":"ami-xxx","Capacity":"t3.large","AgentPlatform":0,"Zone":0}'
```

**Post-import validation**: Verify instance running in correct tenant, security groups applied, monitoring enabled, tags propagated.
