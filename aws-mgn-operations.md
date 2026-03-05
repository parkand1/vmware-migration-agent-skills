---
name: aws-mgn-operations
description: Use for day-to-day AWS Application Migration Service (MGN) operations during VMware-to-AWS migration. Covers replication monitoring, lag diagnosis, agent installation and health checks, test instance launch and validation, cutover execution and finalization, post-launch actions, and rollback procedures.
---

# AWS MGN Operations Skill

## 1. Establish replication context

- Confirm AWS region where MGN is initialized.
- Confirm source server IDs and their current lifecycle state.
- Confirm staging area subnet and replication server configuration.

## 2. Monitor replication health

Check all source servers:
```bash
aws mgn describe-source-servers --filters '{"isArchived": false}' \
  --query 'items[*].[sourceServerID, lifeCycle.state, dataReplicationInfo.dataReplicationState, dataReplicationInfo.lagDuration]' \
  --output table --region REGION
```

Healthy states: `CONTINUOUS` replication with `PT0S` lag (zero lag).

Warning states requiring attention:
- `INITIAL_SYNC` — initial sync in progress, monitor progress percentage
- `RESCAN` — agent re-scanning disks after changes
- `STALLED` — replication stopped, investigate immediately
- `DISCONNECTED` — agent lost connectivity

For runbook details, read `references/operations.md`.
For official links, read `references/official-links.md`.

## 3. Install and manage agents

### Linux agent installation
```bash
wget -O ./aws-replication-installer-init \
  https://aws-application-migration-service-REGION.s3.REGION.amazonaws.com/latest/linux/aws-replication-installer-init
chmod +x aws-replication-installer-init
sudo ./aws-replication-installer-init --region REGION \
  --aws-access-key-id KEY --aws-secret-access-key SECRET --no-prompt
```

### Windows agent installation
```powershell
Invoke-WebRequest -Uri "https://aws-application-migration-service-REGION.s3.REGION.amazonaws.com/latest/windows/AwsReplicationWindowsInstaller.exe" -OutFile AwsReplicationWindowsInstaller.exe
.\AwsReplicationWindowsInstaller.exe --region REGION --aws-access-key-id KEY --aws-secret-access-key SECRET --no-prompt
```

### Agent health checks
- Linux: `systemctl status aws-replication`
- Windows: Check "AWS Replication Agent" in Services (services.msc)
- Verify connectivity: `nc -zv <replication-server-ip> 1500`

## 4. Execute test launch

```bash
# Mark ready for test
aws mgn change-server-life-cycle-state --source-server-id s-xxx \
  --life-cycle '{"state": "READY_FOR_TEST"}' --region REGION

# Launch test instance
aws mgn start-test --source-server-ids s-xxx --region REGION

# Monitor job progress
aws mgn describe-jobs --filters '{"jobIDs": ["mgn-job-xxx"]}' --region REGION
```

Validate test instance:
- SSH/RDP connectivity
- Application functionality
- Network routing and DNS resolution
- Data integrity

## 5. Execute cutover

```bash
# Mark ready for cutover (after successful test)
aws mgn change-server-life-cycle-state --source-server-id s-xxx \
  --life-cycle '{"state": "READY_FOR_CUTOVER"}' --region REGION

# Launch cutover instance
aws mgn start-cutover --source-server-ids s-xxx --region REGION

# Finalize cutover (stops replication, cleans up within 90 min)
aws mgn finalize-cutover --source-server-id s-xxx --region REGION
```

IMPORTANT: `finalize-cutover` is irreversible. Replication stops permanently.

## 6. Troubleshoot replication issues

| Symptom | Diagnostic | Resolution |
|---------|-----------|------------|
| High lag (lagDuration > PT0S) | Check source disk write rate vs bandwidth | Increase replication bandwidth; upgrade EBS type on replication disks |
| NOT_CONVERGING | Source writes exceed replication capacity | Calculate required bandwidth; consider throttling source I/O |
| STALLED | Network connectivity failure | Verify TCP 1500 between source and staging; check security groups |
| Agent not seen | Agent service not running | Linux: `systemctl restart aws-replication`; verify TCP 443 to MGN endpoint |
| SNAPSHOTS_FAILURE | IAM or SCP blocking | Check CloudTrail for CreateSnapshot errors |
| Test instance boot failure | Driver or OS compatibility | Check conversion server logs; verify supported OS version |

## 7. Rollback procedures

- **Before cutover finalized**: Terminate test/cutover instance via `aws mgn terminate-target-instances`
- **After cutover finalized**: Cannot revert to MGN replication. Restore from source VM backup.
- **Agent reinstall**: Uninstall agent, delete source server from MGN, reinstall fresh.

## 8. Boundary with adjacent skills

- Use `$aws-transform` for full migration lifecycle planning and orchestration.
- Use `$aws-networking-migration` for VPC and network conversion issues.
- Use `$aws` for IAM, VPC, and foundational AWS operations.
