---
name: aws-transform
description: Use when working with AWS Transform for VMware — migrating VMware VMs to AWS EC2 via MGN. Covers the full lifecycle: discovery (vCenter agentless collectors), wave planning (AI-driven grouping), network conversion (IaC template generation), and server migration (MGN replication, test, cutover). Trigger for prerequisites validation, multi-account setup, MGN agent installation, replication monitoring, troubleshooting, and DuploCloud AMI import.
---

# AWS Transform for VMware Skill

## 1. Establish migration context

- Confirm AWS account structure: planning account, discovery account, target account(s).
- Confirm target Region. Workspace regions: us-east-1, eu-central-1, eu-west-2, ca-central-1, ap-south-1, ap-southeast-2, ap-northeast-1, ap-northeast-2.
- Confirm vCenter version (5.5–7.0 supported) and ESXi host accessibility.
- Confirm which VMs are in scope for migration.

## 2. Validate prerequisites

### IAM and accounts
- AWS Organizations enabled with all features.
- IAM Identity Center configured with admin/user groups.
- MGN service-linked role: `AWSServiceRoleForApplicationMigrationService`.
- Key managed policies attached: `AWSApplicationMigrationFullAccess`, `AWSApplicationMigrationAgentInstallationPolicy`, `AWSApplicationMigrationVCenterClientPolicy`.
- For multi-account: Discovery Account Connector (v1.0) and Target Account Connector (v2.0) configured.

### Network
- Source servers → AWS MGN endpoint on TCP 443.
- Source servers → staging area replication servers on TCP 1500.
- Staging subnet → MGN API, S3, EC2 endpoints on TCP 443.
- SSL interception must NOT be applied to MGN or replication traffic.

### Automated setup
For Organizations + Identity Center bootstrapping:
```bash
git clone https://github.com/aws-solutions-library-samples/guidance-for-automated-setup-of-aws-transform
cd guidance-for-automated-setup-of-aws-transform/source
./deploy-phase1.sh   # AWS Organizations setup
./deploy-phase2.sh   # IAM Identity Center + workspace admin
```

For operating guidance, read `references/operations.md`.
For official links, read `references/official-links.md`.

## 3. Discovery phase

Deploy the agentless collector OVA in vCenter. It polls vCenter every ~60 minutes collecting: VM name, CPU/RAM/disk specs, OS, performance metrics, network/VLAN info, power state.

Data stored in S3 bucket in the discovery account.

```bash
# Check discovered servers
aws discovery list-configurations --configuration-type SERVER --region us-east-1
aws discovery get-discovery-summary --region us-east-1

# Export discovery data
aws discovery start-export-task --region us-east-1
```

## 4. Wave planning and network conversion

- Wave planning uses graph neural networks for dependency analysis and server grouping.
- Network conversion agent generates IaC templates (CloudFormation, CDK, or Terraform) for target VPCs, subnets, security groups, Transit Gateway.
- Review and apply generated templates before proceeding to server migration.

## 5. Server migration (MGN)

### Initialize MGN
```bash
aws mgn initialize-service --region us-east-1
```

### Configure replication
```bash
TEMPLATE_ID=$(aws mgn describe-replication-configuration-templates \
  --region us-east-1 --query 'items[0].replicationConfigurationTemplateID' --output text)

aws mgn update-replication-configuration-template \
  --region us-east-1 \
  --replication-configuration-template-id $TEMPLATE_ID \
  --staging-area-subnet-id <SUBNET_ID> \
  --replication-server-instance-type t3.small \
  --use-dedicated-replication-server false \
  --data-plane-routing PUBLIC_IP
```

### Install agent on source VM (Linux)
```bash
wget -O ./aws-replication-installer-init \
  https://aws-application-migration-service-<REGION>.s3.<REGION>.amazonaws.com/latest/linux/aws-replication-installer-init
chmod +x aws-replication-installer-init
sudo ./aws-replication-installer-init \
  --region <REGION> \
  --aws-access-key-id <KEY> \
  --aws-secret-access-key <SECRET> \
  --no-prompt
```

### Migration lifecycle
```
DISCOVERED → PENDING_INSTALLATION → NOT_READY → READY_FOR_TEST → TESTING → READY_FOR_CUTOVER → CUTTING_OVER → CUTOVER
```

```bash
# Monitor replication status
aws mgn describe-source-servers --filters '{"isArchived": false}' \
  --query 'items[*].[sourceServerID, lifeCycle.state, dataReplicationInfo.dataReplicationState]' \
  --output table --region us-east-1

# Check replication lag
aws mgn describe-source-servers --source-server-ids "s-xxx" \
  --query 'items[0].dataReplicationInfo.lagDuration' --region us-east-1

# Launch test instance
aws mgn start-test --source-server-ids "s-xxx" --region us-east-1

# Launch cutover instance
aws mgn start-cutover --source-server-ids "s-xxx" --region us-east-1

# Finalize (stops replication, cleans up within 90 min)
aws mgn finalize-cutover --source-server-id "s-xxx" --region us-east-1
```

## 6. Troubleshoot by layer

### Replication issues
| Symptom | Check |
|---------|-------|
| NOT_CONVERGING | Source write rate exceeds bandwidth; check EBS type on replication disks |
| SNAPSHOTS_FAILURE | CloudTrail for CreateSnapshot errors; check IAM roles and SCPs |
| UNSTABLE_NETWORK | Connectivity test between source and staging area |
| Agent not seen | Linux: `systemctl status aws-replication`; verify TCP 443 to MGN endpoint |
| Replication STALLED | vCenter collector connectivity to AWS endpoints |

### Agentless/vCenter issues
| Symptom | Check |
|---------|-------|
| No machines discovered | vCenter client connection and permissions |
| UNSUPPORTED_VM_CONFIGURATION | Delete VMware snapshots on guest; wait for next replication cycle |
| LAST_SNAPSHOT_JOB_FAILED | vCenter VM > Monitor > Tasks; check `/var/lib/aws-vcenter-client/active/tmp/<ID>/<snapshot>.log.0` |

### Key log files
- `/var/lib/aws-vcenter-client/active/vcenter_commands_client.log` — discovery process
- `/var/lib/aws-vcenter-client/active/aws-vcenter-client-upgrader.log` — software upgrades

### Diagnostic commands
```bash
systemctl status aws-replication              # Agent status (Linux)
wget https://mgn.<region>.amazonaws.com/      # Verify MGN endpoint connectivity
nc -zv <replication-server-ip> 1500           # Verify replication port
```

## 7. Boundary with adjacent skills

- Use `$aws-transform-custom` for custom transformation-definition creation and publication via `atx`.
- Use `$aws` for foundational IAM, VPC, KMS, Route53/ELB/ACM, and broader account operations.
