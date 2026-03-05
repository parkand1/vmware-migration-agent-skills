# AWS Security Posture

Validate security configuration, compliance posture, and threat detection readiness for post-migration AWS environments. This skill covers security service enablement, encryption auditing, IAM review, compliance framework mapping, and Well-Architected security pillar alignment.

---

## Security Service Enablement Verification

After migration, confirm that all core security services are active and properly configured.

### Amazon GuardDuty

GuardDuty provides intelligent threat detection by analyzing CloudTrail logs, VPC flow logs, and DNS logs.

```bash
# List active detectors in a region
aws guardduty list-detectors --region REGION

# Get detector configuration details
aws guardduty get-detector --detector-id DETECTOR_ID

# Check detector status (should be ENABLED)
aws guardduty get-detector --detector-id DETECTOR_ID --query 'Status'

# List recent findings sorted by severity
aws guardduty list-findings --detector-id DETECTOR_ID \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}' \
  --sort-criteria '{"AttributeName":"severity","OrderBy":"DESC"}'

# Get finding details
aws guardduty get-findings --detector-id DETECTOR_ID --finding-ids FINDING_ID
```

### AWS Security Hub

Security Hub aggregates findings from GuardDuty, Inspector, IAM Access Analyzer, and third-party tools. It runs automated compliance checks against standards like CIS AWS Foundations Benchmark.

```bash
# Check if Security Hub is enabled
aws securityhub describe-hub --region REGION

# List enabled security standards
aws securityhub get-enabled-standards --region REGION

# Get critical findings
aws securityhub get-findings --filters '{
  "SeverityLabel": [{"Value": "CRITICAL", "Comparison": "EQUALS"}]
}'

# Get findings by compliance status
aws securityhub get-findings --filters '{
  "ComplianceStatus": [{"Value": "FAILED", "Comparison": "EQUALS"}]
}'

# Get findings for a specific resource
aws securityhub get-findings --filters '{
  "ResourceId": [{"Value": "arn:aws:ec2:REGION:ACCOUNT:instance/i-xxx", "Comparison": "EQUALS"}]
}'

# Get security score for a standard
aws securityhub get-security-control-definitions --standards-arn \
  "arn:aws:securityhub:::standards/aws-foundational-security-best-practices/v/1.0.0"
```

### Amazon Inspector

Inspector provides automated vulnerability scanning for EC2 instances, container images, and Lambda functions.

```bash
# List coverage (what Inspector is scanning)
aws inspector2 list-coverage --region REGION

# List findings by severity
aws inspector2 list-findings --filter-criteria '{
  "severity": [{"comparison": "EQUALS", "value": "CRITICAL"}]
}'

# List findings for a specific instance
aws inspector2 list-findings --filter-criteria '{
  "resourceId": [{"comparison": "EQUALS", "value": "i-0123456789abcdef0"}]
}'

# Get account-level scan status
aws inspector2 batch-get-account-status
```

### IAM Access Analyzer

Access Analyzer identifies resources shared with external entities and validates IAM policies.

```bash
# List active analyzers
aws accessanalyzer list-analyzers --region REGION

# List findings (external access)
aws accessanalyzer list-findings --analyzer-arn ANALYZER_ARN

# Get specific finding details
aws accessanalyzer get-finding --analyzer-arn ANALYZER_ARN --id FINDING_ID

# Validate a policy
aws accessanalyzer validate-policy --policy-document file://policy.json --policy-type IDENTITY_POLICY
```

---

## EBS Volume Encryption Audit

All EBS volumes should be encrypted at rest. Migrated volumes from on-premises may not have encryption enabled by default.

```bash
# Find all unencrypted volumes
aws ec2 describe-volumes \
  --query 'Volumes[?!Encrypted].[VolumeId,State,Attachments[0].InstanceId]' \
  --output table

# Count unencrypted vs encrypted volumes
aws ec2 describe-volumes \
  --query 'length(Volumes[?!Encrypted])' --output text

aws ec2 describe-volumes \
  --query 'length(Volumes[?Encrypted])' --output text

# Check default encryption setting for the account
aws ec2 get-ebs-encryption-by-default --region REGION

# Enable default EBS encryption
aws ec2 enable-ebs-encryption-by-default --region REGION

# Set default KMS key for EBS encryption
aws ec2 modify-ebs-default-kms-key-id --kms-key-id KEY_ID --region REGION

# To encrypt an existing unencrypted volume:
# 1. Create a snapshot
aws ec2 create-snapshot --volume-id vol-xxx --description "Pre-encryption snapshot"

# 2. Copy snapshot with encryption
aws ec2 copy-snapshot --source-region REGION --source-snapshot-id snap-xxx \
  --encrypted --kms-key-id KEY_ID --description "Encrypted copy"

# 3. Create new volume from encrypted snapshot
aws ec2 create-volume --snapshot-id snap-encrypted --availability-zone AZ \
  --encrypted --kms-key-id KEY_ID

# Check for unencrypted snapshots
aws ec2 describe-snapshots --owner-ids self \
  --query 'Snapshots[?!Encrypted].[SnapshotId,VolumeId,StartTime]' --output table
```

---

## Security Group Audit

Review security groups for overly permissive rules, especially after migration when temporary rules may have been created.

```bash
# Find security groups with 0.0.0.0/0 ingress (open to the world)
aws ec2 describe-security-groups \
  --query 'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]].[GroupId,GroupName]' \
  --output table

# Find security groups allowing all traffic (all ports, all protocols)
aws ec2 describe-security-groups \
  --query 'SecurityGroups[?IpPermissions[?IpProtocol==`-1` && IpRanges[?CidrIp==`0.0.0.0/0`]]].[GroupId,GroupName]' \
  --output table

# Find security groups with SSH (port 22) open to the world
aws ec2 describe-security-groups \
  --query 'SecurityGroups[?IpPermissions[?ToPort==`22` && IpRanges[?CidrIp==`0.0.0.0/0`]]].[GroupId,GroupName]' \
  --output table

# Find security groups with RDP (port 3389) open to the world
aws ec2 describe-security-groups \
  --query 'SecurityGroups[?IpPermissions[?ToPort==`3389` && IpRanges[?CidrIp==`0.0.0.0/0`]]].[GroupId,GroupName]' \
  --output table

# List all inbound rules for a specific security group
aws ec2 describe-security-groups --group-ids sg-xxx \
  --query 'SecurityGroups[0].IpPermissions' --output json

# Find unused security groups (not attached to any ENI)
aws ec2 describe-network-interfaces \
  --query 'NetworkInterfaces[*].Groups[*].GroupId' --output text | tr '\t' '\n' | sort -u > /tmp/used-sgs.txt
aws ec2 describe-security-groups \
  --query 'SecurityGroups[*].GroupId' --output text | tr '\t' '\n' | sort -u > /tmp/all-sgs.txt
comm -23 /tmp/all-sgs.txt /tmp/used-sgs.txt
```

---

## IAM Role and Policy Review

Review IAM configurations for least-privilege compliance. Migrated workloads often start with overly broad permissions.

```bash
# List all roles
aws iam list-roles --query 'Roles[*].[RoleName,Arn]' --output table

# List policies attached to a role
aws iam list-attached-role-policies --role-name ROLE_NAME

# List inline policies for a role
aws iam list-role-policies --role-name ROLE_NAME

# Get inline policy document
aws iam get-role-policy --role-name ROLE_NAME --policy-name POLICY_NAME

# Simulate principal permissions to check for overly broad access
aws iam simulate-principal-policy \
  --policy-source-arn ROLE_ARN \
  --action-names s3:* ec2:*

# Find roles with AdministratorAccess
aws iam list-entities-for-policy \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess \
  --entity-filter Role

# Check for roles without permission boundaries
aws iam list-roles \
  --query 'Roles[?!PermissionsBoundary].[RoleName,Arn]' --output table

# Generate credential report for user audit
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d

# Check for access keys older than 90 days
aws iam list-users --query 'Users[*].UserName' --output text | while read user; do
  aws iam list-access-keys --user-name "$user" \
    --query "AccessKeyMetadata[?CreateDate<='$(date -d '-90 days' +%Y-%m-%d)'].[UserName,AccessKeyId,CreateDate,Status]" \
    --output text
done

# Check for users without MFA
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d | \
  awk -F, '$4 == "true" && $8 == "false" {print $1}'
```

---

## AWS Config Rules for Compliance

AWS Config rules continuously evaluate resource configurations against desired baselines.

```bash
# List all Config rules and their compliance status
aws configservice describe-compliance-by-config-rule --region REGION

# Get details for a specific rule
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name RULE_NAME

# List non-compliant resources across all rules
aws configservice describe-compliance-by-config-rule \
  --compliance-types NON_COMPLIANT --region REGION

# Get non-compliant resource details for a specific rule
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name RULE_NAME \
  --compliance-types NON_COMPLIANT

# List conformance packs (groups of rules)
aws configservice describe-conformance-packs --region REGION

# Get conformance pack compliance
aws configservice get-conformance-pack-compliance-summary --region REGION

# Deploy a managed Config rule (example: encrypted-volumes)
aws configservice put-config-rule --config-rule '{
  "ConfigRuleName": "encrypted-volumes",
  "Source": {
    "Owner": "AWS",
    "SourceIdentifier": "ENCRYPTED_VOLUMES"
  }
}'
```

### Essential Config Rules for Post-Migration

| Rule Name | What It Checks |
|-----------|---------------|
| `encrypted-volumes` | All EBS volumes are encrypted |
| `ec2-ebs-encryption-by-default` | Default EBS encryption is enabled |
| `restricted-ssh` | SSH not open to 0.0.0.0/0 |
| `vpc-flow-logs-enabled` | VPC flow logs are active |
| `cloud-trail-enabled` | CloudTrail is enabled |
| `guardduty-enabled-centralized` | GuardDuty is active |
| `securityhub-enabled` | Security Hub is active |
| `iam-root-access-key-check` | Root account has no access keys |
| `mfa-enabled-for-iam-console-access` | MFA is enabled for console users |
| `iam-policy-no-statements-with-admin-access` | No IAM policies grant full admin |
| `s3-bucket-public-read-prohibited` | S3 buckets are not publicly readable |
| `s3-bucket-ssl-requests-only` | S3 buckets require SSL |
| `rds-storage-encrypted` | RDS instances use encryption |

---

## Well-Architected Security Pillar Checks

The AWS Well-Architected Framework security pillar defines five areas of focus. Validate each after migration.

### 1. Identity and Access Management

- All workloads use IAM roles (not long-lived credentials)
- Least-privilege policies are applied
- Permission boundaries are set for delegated administration
- MFA is enforced for privileged users
- Root account is secured (no access keys, MFA enabled)
- Service control policies (SCPs) are in place for organizational guardrails

```bash
# Check root account access keys
aws iam get-account-summary --query 'SummaryMap.AccountAccessKeysPresent'

# Verify password policy strength
aws iam get-account-password-policy
```

### 2. Detection Controls

- GuardDuty is enabled in all regions
- Security Hub aggregates findings centrally
- CloudTrail logs all API activity
- VPC flow logs capture network traffic
- AWS Config records resource changes
- CloudWatch alarms are set for security events

```bash
# Verify multi-region CloudTrail
aws cloudtrail describe-trails --query 'trailList[?IsMultiRegionTrail]'

# Check CloudWatch alarms for security events
aws cloudwatch describe-alarms --alarm-name-prefix "Security-"
```

### 3. Infrastructure Protection

- Network segmentation via VPCs, subnets, and security groups
- AWS WAF protects public-facing applications
- NACLs provide subnet-level filtering
- Systems Manager manages EC2 instances (no direct SSH)
- AWS Shield protects against DDoS (Standard is automatic)

```bash
# Check if WAF is associated with ALBs
aws wafv2 list-web-acls --scope REGIONAL --region REGION

# Verify NACLs are not overly permissive
aws ec2 describe-network-acls --query 'NetworkAcls[*].[NetworkAclId,Entries]'
```

### 4. Data Protection

- Encryption at rest for all storage (EBS, S3, RDS, EFS)
- Encryption in transit (TLS for all connections)
- KMS key management with proper key policies
- S3 bucket policies enforce SSL
- Database connections use TLS

```bash
# Check S3 bucket encryption
aws s3api get-bucket-encryption --bucket BUCKET_NAME

# Check RDS encryption
aws rds describe-db-instances \
  --query 'DBInstances[?!StorageEncrypted].[DBInstanceIdentifier,Engine]' --output table

# Check EFS encryption
aws efs describe-file-systems \
  --query 'FileSystems[?!Encrypted].[FileSystemId,Name]' --output table

# Verify KMS key rotation
aws kms list-keys --query 'Keys[*].KeyId' --output text | while read key; do
  echo "Key: $key - Rotation: $(aws kms get-key-rotation-status --key-id $key --query 'KeyRotationEnabled')"
done
```

### 5. Incident Response Readiness

- CloudTrail logs are stored in a protected S3 bucket
- Log file validation is enabled
- SNS topics are configured for security alerts
- Automated remediation playbooks exist
- Security contact information is current in account settings

```bash
# Check CloudTrail log file validation
aws cloudtrail describe-trails \
  --query 'trailList[*].[Name,LogFileValidationEnabled,S3BucketName]' --output table

# Check SNS topics for security notifications
aws sns list-topics --query 'Topics[*].TopicArn'

# Verify EventBridge rules for security events
aws events list-rules --name-prefix "security-"
```

---

## Compliance Framework Mapping

Map AWS security controls to common compliance frameworks relevant to migrated workloads.

### SOC 2

| SOC 2 Trust Service Criteria | AWS Control |
|------------------------------|-------------|
| CC6.1 - Logical access controls | IAM roles, policies, MFA |
| CC6.6 - System boundaries | Security groups, NACLs, VPCs |
| CC7.1 - Detect unauthorized activity | GuardDuty, CloudTrail, Security Hub |
| CC7.2 - Monitor system components | CloudWatch, AWS Config |
| CC8.1 - Change management | AWS Config, CloudTrail |
| A1.2 - Availability monitoring | CloudWatch alarms, Auto Scaling |

```bash
# SOC 2 audit: verify logging is comprehensive
aws cloudtrail get-trail-status --name TRAIL_NAME --query '[IsLogging,LatestDeliveryTime]'
aws configservice describe-configuration-recorder-status --query 'ConfigurationRecordersStatus[*].[name,recording,lastStatus]'
```

### HIPAA

| HIPAA Safeguard | AWS Control |
|----------------|-------------|
| Access controls (164.312(a)) | IAM, MFA, permission boundaries |
| Audit controls (164.312(b)) | CloudTrail, VPC flow logs, CloudWatch |
| Integrity controls (164.312(c)) | S3 versioning, CloudTrail log validation |
| Transmission security (164.312(e)) | TLS, VPN, PrivateLink |
| Encryption (164.312(a)(2)(iv)) | KMS, EBS encryption, S3 SSE |

```bash
# HIPAA audit: verify encryption everywhere
# Check EBS encryption
aws ec2 describe-volumes --query 'length(Volumes[?!Encrypted])' --output text

# Check S3 bucket encryption
for bucket in $(aws s3api list-buckets --query 'Buckets[*].Name' --output text); do
  echo -n "Bucket: $bucket - Encryption: "
  aws s3api get-bucket-encryption --bucket "$bucket" 2>/dev/null && echo "ENABLED" || echo "DISABLED"
done

# Check RDS encryption
aws rds describe-db-instances --query 'DBInstances[?!StorageEncrypted].DBInstanceIdentifier' --output text
```

### PCI DSS

| PCI DSS Requirement | AWS Control |
|--------------------|-------------|
| Req 1 - Network segmentation | VPC, subnets, security groups, NACLs |
| Req 2 - Secure configurations | AWS Config rules, Systems Manager |
| Req 3 - Protect stored data | EBS/S3/RDS encryption via KMS |
| Req 7 - Restrict access | IAM least-privilege, permission boundaries |
| Req 8 - Identify and authenticate | IAM, MFA, password policy |
| Req 10 - Track and monitor access | CloudTrail, CloudWatch, VPC flow logs |
| Req 11 - Test security systems | Inspector, GuardDuty, penetration testing |

### NIST 800-53

| NIST Control Family | AWS Control |
|--------------------|-------------|
| AC - Access Control | IAM, SCPs, security groups |
| AU - Audit and Accountability | CloudTrail, CloudWatch, Config |
| CA - Assessment | Security Hub, Inspector, Well-Architected Tool |
| CM - Configuration Management | AWS Config, Systems Manager |
| IA - Identification and Authentication | IAM, MFA, STS |
| IR - Incident Response | GuardDuty, EventBridge, SNS |
| SC - System and Communications Protection | VPC, TLS, KMS, WAF |
| SI - System and Information Integrity | Inspector, GuardDuty, Patch Manager |

---

## VPC Flow Logs Enablement

VPC flow logs capture IP traffic information for network monitoring and forensics.

```bash
# Check if flow logs are enabled for a VPC
aws ec2 describe-flow-logs --filter "Name=resource-id,Values=vpc-xxx"

# Check flow logs for all VPCs
for vpc in $(aws ec2 describe-vpcs --query 'Vpcs[*].VpcId' --output text); do
  echo -n "VPC: $vpc - Flow Logs: "
  aws ec2 describe-flow-logs --filter "Name=resource-id,Values=$vpc" \
    --query 'length(FlowLogs)' --output text
done

# Create flow logs to CloudWatch Logs
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-xxx \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /vpc/flow-logs \
  --deliver-logs-permission-arn arn:aws:iam::ACCOUNT:role/flowlogsRole

# Create flow logs to S3 (for long-term archival)
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-xxx \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::flow-logs-bucket/prefix

# Query flow logs in CloudWatch Logs Insights
aws logs start-query \
  --log-group-name /vpc/flow-logs \
  --start-time $(date -d '-1 hour' +%s) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, srcAddr, dstAddr, dstPort, action | filter action = "REJECT" | sort @timestamp desc | limit 50'
```

---

## CloudTrail Verification

CloudTrail records all AWS API calls. Verify it is properly configured for the migrated environment.

```bash
# List all trails
aws cloudtrail describe-trails --region REGION

# Check trail status (is it logging?)
aws cloudtrail get-trail-status --name TRAIL_NAME

# Verify multi-region logging
aws cloudtrail describe-trails \
  --query 'trailList[*].[Name,IsMultiRegionTrail,IsOrganizationTrail,S3BucketName]' \
  --output table

# Check if management events and data events are logged
aws cloudtrail get-event-selectors --trail-name TRAIL_NAME

# Verify log file validation is enabled
aws cloudtrail describe-trails \
  --query 'trailList[?LogFileValidationEnabled].[Name]' --output text

# Lookup recent events for an instance
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-xxx \
  --max-results 10

# Check for unauthorized API calls
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
  --start-time $(date -d '-24 hours' +%Y-%m-%dT%H:%M:%S) \
  --query 'Events[*].[EventTime,Username,EventName]' --output table
```

---

## Troubleshooting

### Missing GuardDuty Findings

- **Detector not enabled**: Run `aws guardduty list-detectors`. If empty, enable GuardDuty.
- **Findings suppressed**: Check suppression filters with `aws guardduty list-filters --detector-id DETECTOR_ID`.
- **Region mismatch**: GuardDuty is regional. Ensure it is enabled in all regions where workloads run.
- **New account delay**: Findings may take up to 24 hours to appear after initial enablement.

### Security Hub Not Aggregating Findings

- **Standards not enabled**: Run `aws securityhub get-enabled-standards` to verify CIS and FSBP are active.
- **Integrations disabled**: Check `aws securityhub list-enabled-products-for-import`.
- **Cross-region**: Enable a finding aggregation region with `aws securityhub create-finding-aggregator`.

### Non-Compliant AWS Config Rules

- **Resources not recorded**: Verify Config recorder is active: `aws configservice describe-configuration-recorder-status`.
- **Rule evaluation pending**: Manually trigger: `aws configservice start-config-rules-evaluation --config-rule-names RULE_NAME`.
- **Remediation needed**: Set up auto-remediation with SSM Automation documents.

### Disabled Security Services

If a security service is unexpectedly disabled:

```bash
# Re-enable GuardDuty
aws guardduty create-detector --enable

# Re-enable Security Hub
aws securityhub enable-security-hub --enable-default-standards

# Re-enable Inspector
aws inspector2 enable --resource-types EC2 ECR LAMBDA

# Re-enable IAM Access Analyzer
aws accessanalyzer create-analyzer --analyzer-name account-analyzer --type ACCOUNT
```

### Encryption Remediation for Existing Resources

Encrypting existing unencrypted resources requires creating encrypted copies:

1. **EBS volumes**: Snapshot, copy with encryption, create new volume, swap
2. **RDS instances**: Create encrypted read replica, promote to standalone
3. **S3 objects**: Use S3 Batch Operations to copy objects with SSE-KMS
4. **EFS**: Cannot encrypt existing file systems; create new encrypted EFS and migrate data

---

## Boundaries

- **$aws**: Use for core IAM, VPC, EC2, and security service operations
- **$aws-networking-migration**: Use for network security configuration (security groups, NACLs, VPC peering, Transit Gateway)
- This skill focuses on security validation and compliance assessment; it does not perform infrastructure provisioning
- For automated remediation workflows, integrate with AWS Systems Manager and EventBridge
