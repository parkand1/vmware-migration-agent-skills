# DuploCloud Import Skill

This skill covers the final step of VMware-to-AWS migration: converting migrated EC2 instances into AMIs and importing them as native workloads in DuploCloud. It assumes EC2 instances already exist in AWS (via AWS MGN or similar replication tooling) and need to be promoted into DuploCloud-managed infrastructure.

---

## Prerequisites

- Migrated EC2 instances running in AWS (output of $aws-mgn-operations or $aws-transform).
- AWS CLI v2 configured with credentials that have EC2 and IAM permissions.
- DuploCloud tenant provisioned or a plan to create one.
- DuploCloud API token with admin-level access.
- Terraform >= 1.5 with the DuploCloud provider installed.

---

## Workflow Overview

```
EC2 Instance (migrated) --> Create AMI --> (Optional) Share AMI Cross-Account
        |
        v
DuploCloud Tenant --> Launch duplocloud_aws_host from AMI --> Validate
```

---

## Step 1: EC2 Instance to AMI Conversion

### 1a. Create AMI from Migrated Instance

Use `--no-reboot` to avoid downtime during image creation. If the instance can tolerate a reboot, omit the flag for a cleaner filesystem snapshot.

```bash
aws ec2 create-image \
  --instance-id i-0abc123def456789 \
  --name "migrated-linux-webserver-2026-03-01" \
  --description "AMI from VMware-migrated Linux web server" \
  --no-reboot
```

This returns an `ImageId` (e.g., `ami-0fedcba987654321`). Record it for all subsequent steps.

### 1b. Wait for AMI to Become Available

AMI creation is asynchronous. Wait for the image to reach the `available` state before using it.

```bash
aws ec2 wait image-available --image-ids ami-0fedcba987654321
```

This command blocks until the AMI is ready (or times out after ~40 attempts at 15-second intervals).

### 1c. Tag AMI for Tracking

Apply tags to track migration provenance and lifecycle.

```bash
aws ec2 create-tags \
  --resources ami-0fedcba987654321 \
  --tags \
    Key=migration-source,Value=vmware \
    Key=migration-date,Value=2026-03-01 \
    Key=original-instance,Value=i-0abc123def456789 \
    Key=workload-name,Value=linux-webserver \
    Key=managed-by,Value=duplocloud-import
```

### 1d. Verify AMI Details

```bash
aws ec2 describe-images \
  --image-ids ami-0fedcba987654321 \
  --query 'Images[0].{State:State,Name:Name,RootDevice:RootDeviceName,BlockDevices:BlockDeviceMappings[*].Ebs.VolumeSize}'
```

---

## Step 2: AMI Cross-Account Sharing (If Required)

If the migration target AWS account differs from the DuploCloud-managed account, share the AMI.

### 2a. Share AMI with DuploCloud Account

```bash
aws ec2 modify-image-attribute \
  --image-id ami-0fedcba987654321 \
  --launch-permission "Add=[{UserId=123456789012}]"
```

Replace `123456789012` with the DuploCloud-managed AWS account ID.

### 2b. Copy AMI into DuploCloud Account (Optional but Recommended)

Run this from the DuploCloud account's credentials to get a local copy:

```bash
aws ec2 copy-image \
  --source-image-id ami-0fedcba987654321 \
  --source-region us-east-1 \
  --region us-east-1 \
  --name "migrated-linux-webserver-local-copy" \
  --description "Local copy of cross-account migrated AMI"
```

### 2c. Encrypted AMI Sharing

If the source AMI uses a custom KMS key, you must grant the target account access to the key, or re-encrypt during copy:

```bash
aws ec2 copy-image \
  --source-image-id ami-0fedcba987654321 \
  --source-region us-east-1 \
  --region us-east-1 \
  --name "migrated-linux-webserver-encrypted" \
  --encrypted \
  --kms-key-id alias/duplocloud-migration-key
```

---

## Step 3: DuploCloud Terraform Provider Configuration

### 3a. Provider Block

```hcl
terraform {
  required_providers {
    duplocloud = {
      source  = "duplocloud/duplocloud"
      version = "~> 0.10"
    }
  }
}

provider "duplocloud" {
  duplo_host  = "https://your-duplo-host.duplocloud.net"
  duplo_token = var.duplo_token
}
```

### 3b. Variables

```hcl
variable "duplo_token" {
  description = "DuploCloud API token"
  type        = string
  sensitive   = true
}

variable "plan_id" {
  description = "DuploCloud plan ID for tenant creation"
  type        = string
}
```

Set the token via environment variable to avoid storing it in files:

```bash
export duplo_token="YOUR_DUPLOCLOUD_API_TOKEN"
```

---

## Step 4: DuploCloud Tenant Creation / Selection

A DuploCloud tenant maps to an isolated namespace within a plan. Each tenant gets its own security group, IAM role, and optional VPC subnet.

### 4a. Create a New Tenant

```hcl
resource "duplocloud_tenant" "migration_target" {
  account_name = "migration-workloads"
  plan_id      = var.plan_id
}
```

### 4b. Use an Existing Tenant (Data Source)

```hcl
data "duplocloud_tenant" "existing" {
  name = "migration-workloads"
}
```

---

## Step 5: Launch Migrated Workloads as DuploCloud Native Hosts

### 5a. Single Host

```hcl
resource "duplocloud_aws_host" "migrated_vm" {
  tenant_id     = duplocloud_tenant.migration_target.tenant_id
  friendly_name = "migrated-linux-webserver"
  image_id      = "ami-0fedcba987654321"
  capacity      = "t3.medium"
  zone          = 0

  minion_tags {
    key   = "migration-source"
    value = "vmware"
  }

  minion_tags {
    key   = "migration-date"
    value = "2026-03-01"
  }
}
```

### 5b. Multiple Hosts from a Map

```hcl
variable "migrated_vms" {
  description = "Map of migrated VMs to their AMI IDs and instance types"
  type = map(object({
    ami_id        = string
    instance_type = string
    zone          = number
  }))
  default = {
    "linux-webserver" = {
      ami_id        = "ami-0fedcba987654321"
      instance_type = "t3.medium"
      zone          = 0
    }
    "linux-appserver" = {
      ami_id        = "ami-0abcdef123456789"
      instance_type = "t3.large"
      zone          = 1
    }
  }
}

resource "duplocloud_aws_host" "migrated" {
  for_each = var.migrated_vms

  tenant_id     = duplocloud_tenant.migration_target.tenant_id
  friendly_name = each.key
  image_id      = each.value.ami_id
  capacity      = each.value.instance_type
  zone          = each.value.zone

  minion_tags {
    key   = "migration-source"
    value = "vmware"
  }

  minion_tags {
    key   = "workload-name"
    value = each.key
  }
}
```

### 5c. Host with User Data (Post-Migration Bootstrap)

```hcl
resource "duplocloud_aws_host" "migrated_with_bootstrap" {
  tenant_id     = duplocloud_tenant.migration_target.tenant_id
  friendly_name = "migrated-linux-webserver"
  image_id      = "ami-0fedcba987654321"
  capacity      = "t3.medium"
  zone          = 0
  user_data     = base64encode(file("${path.module}/scripts/post-migration-bootstrap.sh"))

  minion_tags {
    key   = "migration-source"
    value = "vmware"
  }
}
```

---

## Step 6: DuploCloud Service Configuration

For migrated applications that need DuploCloud service management (load balancing, DNS, auto-scaling):

### 6a. DuploCloud Service for a Web Application

```hcl
resource "duplocloud_duplo_service" "migrated_web_app" {
  tenant_id                            = duplocloud_tenant.migration_target.tenant_id
  name                                 = "migrated-web-app"
  agent_platform                       = 0  # EC2 (Linux)
  docker_image                         = ""  # Not container-based; uses AMI host
  replicas                             = 1
  cloud                                = 0  # AWS
  other_docker_host_config = jsonencode({
    "HostNetworkingEnabled" = true
  })
}
```

### 6b. Load Balancer for Migrated Service

```hcl
resource "duplocloud_duplo_service_lbconfigs" "migrated_web_lb" {
  tenant_id                   = duplocloud_tenant.migration_target.tenant_id
  replication_controller_name = duplocloud_duplo_service.migrated_web_app.name

  lbconfigs {
    lb_type          = 1  # Application Load Balancer
    port             = "443"
    external_port    = 443
    protocol         = "HTTPS"
    is_native        = true
    health_check_url = "/health"
  }
}
```

---

## Step 7: Validation Checklist

After launching migrated workloads, validate each item before declaring the migration complete.

### Networking
- [ ] Instance can reach other hosts in the DuploCloud tenant (ping, traceroute).
- [ ] Security group rules allow required inbound/outbound traffic.
- [ ] VPC routing is correct (check route tables via DuploCloud or AWS console).
- [ ] If the workload uses static IPs, EIPs have been attached.

### DNS
- [ ] Internal DNS resolves correctly within the tenant.
- [ ] External DNS (Route 53 or DuploCloud DNS) points to the correct load balancer or EIP.
- [ ] TTLs have been set low during migration, then raised after validation.

### Application Health
- [ ] Application processes are running (`systemctl status`, `ps aux`).
- [ ] Application logs show no errors (`journalctl -u app-name`, `/var/log/`).
- [ ] Health check endpoints return 200 OK.
- [ ] Database connectivity is confirmed.
- [ ] Dependent services (queues, caches, APIs) are reachable.

### Monitoring
- [ ] DuploCloud monitoring shows the host as healthy.
- [ ] CloudWatch metrics are being emitted (CPU, memory, disk).
- [ ] Alerts are configured for the migrated workload.
- [ ] Log aggregation (CloudWatch Logs or third-party) is active.

### Security
- [ ] IAM role assigned by DuploCloud tenant has required permissions.
- [ ] No credentials are hard-coded; instance profile is used.
- [ ] Encryption at rest is enabled for EBS volumes.

---

## Step 8: Rollback Procedure

If the migrated workload fails validation and needs to be rolled back:

### 8a. Terminate DuploCloud Host

```bash
# Via Terraform
terraform destroy -target=duplocloud_aws_host.migrated_vm

# Via DuploCloud API
curl -X DELETE \
  "https://your-duplo-host.duplocloud.net/subscriptions/${TENANT_ID}/DeleteNativeHost/${HOST_ID}" \
  -H "Authorization: Bearer ${DUPLO_TOKEN}"
```

### 8b. Deregister AMI (If No Longer Needed)

```bash
# Get snapshot IDs before deregistering
aws ec2 describe-images \
  --image-ids ami-0fedcba987654321 \
  --query 'Images[0].BlockDeviceMappings[*].Ebs.SnapshotId' \
  --output text

# Deregister the AMI
aws ec2 deregister-image --image-id ami-0fedcba987654321

# Delete associated snapshots
aws ec2 delete-snapshot --snapshot-id snap-0abc123def456789
```

### 8c. Revert DNS

Point DNS records back to the original (VMware or MGN cutover) endpoints while investigating the failure.

---

## Boundaries with Adjacent Skills

This skill focuses specifically on AMI creation from migrated EC2 instances and DuploCloud import. It does NOT cover:

- **$aws-transform**: Covers Terraform infrastructure provisioning for VPC, subnets, security groups, and the underlying AWS environment that DuploCloud manages. Use $aws-transform for setting up the base infrastructure before DuploCloud import.

- **$aws-mgn-operations**: Covers AWS Application Migration Service (MGN) agent installation, replication configuration, test launches, and cutover execution. Use $aws-mgn-operations to get EC2 instances running from VMware sources. Once instances are running, hand off to this skill ($duplocloud-import).

- **$aws**: General AWS CLI usage, IAM configuration, and service management. Use $aws for foundational AWS operations that do not specifically relate to AMI conversion or DuploCloud integration.

The handoff flow is:

```
$aws-transform (infra) --> $aws-mgn-operations (replication/cutover) --> $duplocloud-import (AMI + DuploCloud)
```
