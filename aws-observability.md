# AWS Observability for Migrated VMware Workloads

Post-migration monitoring skill for VMware workloads running on AWS. Covers CloudWatch agent deployment, metrics collection, log aggregation, alarm configuration, dashboards, and performance validation.

## CloudWatch Agent Installation

### Install via SSM (Recommended)

Deploy the CloudWatch agent to migrated EC2 instances using AWS Systems Manager:

```bash
# Install CloudWatch agent on specific instances
aws ssm send-command --document-name "AWS-ConfigureAWSPackage" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}' \
  --targets "Key=instanceids,Values=i-xxx"

# Install on all instances with a migration tag
aws ssm send-command --document-name "AWS-ConfigureAWSPackage" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}' \
  --targets "Key=tag:MigrationSource,Values=vmware"

# Check installation status
aws ssm list-command-invocations --command-id <command-id> --details
```

### Install Manually (Linux)

```bash
# Amazon Linux 2 / RHEL / CentOS
sudo yum install -y amazon-cloudwatch-agent

# Ubuntu / Debian
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb

# Start agent with config
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
```

### Install Manually (Windows)

```powershell
# Download and install
Invoke-WebRequest -Uri "https://s3.amazonaws.com/amazoncloudwatch-agent/windows/amd64/latest/amazon-cloudwatch-agent.msi" -OutFile "amazon-cloudwatch-agent.msi"
Start-Process msiexec.exe -Wait -ArgumentList '/i amazon-cloudwatch-agent.msi /qn'

# Start agent with config
& "C:\Program Files\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-ctl.ps1" `
  -a fetch-config -m ec2 `
  -c file:"C:\ProgramData\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent.json" -s
```

## CloudWatch Agent Configuration

### Standard Configuration for Migrated Linux Instances

Store this at `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`:

```json
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "cwagent"
  },
  "metrics": {
    "namespace": "MigratedVMware",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}",
      "AutoScalingGroupName": "${aws:AutoScalingGroupName}"
    },
    "aggregation_dimensions": [["InstanceId"]],
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent", "mem_total", "mem_available"],
        "metrics_collection_interval": 60
      },
      "disk": {
        "measurement": ["disk_used_percent", "disk_free", "disk_total"],
        "resources": ["*"],
        "ignore_file_system_types": ["sysfs", "devtmpfs", "tmpfs"],
        "metrics_collection_interval": 60
      },
      "diskio": {
        "measurement": ["reads", "writes", "read_bytes", "write_bytes", "io_time"],
        "resources": ["*"],
        "metrics_collection_interval": 60
      },
      "net": {
        "measurement": ["bytes_sent", "bytes_recv", "packets_sent", "packets_recv", "err_in", "err_out"],
        "resources": ["*"],
        "metrics_collection_interval": 60
      },
      "swap": {
        "measurement": ["swap_used_percent"],
        "metrics_collection_interval": 60
      },
      "cpu": {
        "measurement": ["cpu_usage_idle", "cpu_usage_user", "cpu_usage_system", "cpu_usage_iowait"],
        "totalcpu": true,
        "metrics_collection_interval": 60
      },
      "processes": {
        "measurement": ["running", "sleeping", "zombies", "stopped", "total"]
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/syslog",
            "log_group_name": "/migration/{instance_id}/syslog",
            "log_stream_name": "{instance_id}",
            "timezone": "UTC"
          },
          {
            "file_path": "/var/log/messages",
            "log_group_name": "/migration/{instance_id}/messages",
            "log_stream_name": "{instance_id}",
            "timezone": "UTC"
          },
          {
            "file_path": "/var/log/secure",
            "log_group_name": "/migration/{instance_id}/secure",
            "log_stream_name": "{instance_id}",
            "timezone": "UTC"
          }
        ]
      }
    }
  }
}
```

### Standard Configuration for Migrated Windows Instances

Store at `C:\ProgramData\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent.json`:

```json
{
  "agent": {
    "metrics_collection_interval": 60
  },
  "metrics": {
    "namespace": "MigratedVMware",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "Memory": {
        "measurement": ["% Committed Bytes In Use"],
        "metrics_collection_interval": 60
      },
      "LogicalDisk": {
        "measurement": ["% Free Space", "% Disk Read Time", "% Disk Write Time"],
        "resources": ["*"],
        "metrics_collection_interval": 60
      },
      "Processor": {
        "measurement": ["% Idle Time", "% User Time", "% Processor Time"],
        "resources": ["_Total"],
        "metrics_collection_interval": 60
      },
      "Network Interface": {
        "measurement": ["Bytes Sent/sec", "Bytes Received/sec", "Packets Sent/sec", "Packets Received/sec"],
        "resources": ["*"],
        "metrics_collection_interval": 60
      },
      "Paging File": {
        "measurement": ["% Usage"],
        "resources": ["_Total"],
        "metrics_collection_interval": 60
      }
    }
  },
  "logs": {
    "logs_collected": {
      "windows_events": {
        "collect_list": [
          {
            "event_name": "System",
            "event_levels": ["ERROR", "WARNING", "CRITICAL"],
            "log_group_name": "/migration/windows/system",
            "log_stream_name": "{instance_id}"
          },
          {
            "event_name": "Application",
            "event_levels": ["ERROR", "WARNING", "CRITICAL"],
            "log_group_name": "/migration/windows/application",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

### Push Config via SSM Parameter Store

```bash
# Store agent config in Parameter Store
aws ssm put-parameter \
  --name "/cloudwatch-agent/migration/linux-config" \
  --type String \
  --value file://amazon-cloudwatch-agent.json

# Apply config to instances via SSM
aws ssm send-command \
  --document-name "AmazonCloudWatch-ManageAgent" \
  --parameters '{"action":["configure"],"mode":["ec2"],"optionalConfigurationSource":["ssm"],"optionalConfigurationLocation":["/cloudwatch-agent/migration/linux-config"],"optionalRestart":["yes"]}' \
  --targets "Key=tag:MigrationSource,Values=vmware"
```

## CloudWatch Metrics Monitoring

### Query EC2 Metrics

```bash
# CPU utilization for a specific instance
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Average

# Network traffic
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name NetworkIn \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Sum

# Disk read/write operations
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name DiskReadOps \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Sum

# Status check failures
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name StatusCheckFailed \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Maximum
```

### Query Custom Metrics from CloudWatch Agent

```bash
# Memory utilization (custom metric from agent)
aws cloudwatch get-metric-statistics --namespace MigratedVMware --metric-name mem_used_percent \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Average

# Disk utilization
aws cloudwatch get-metric-statistics --namespace MigratedVMware --metric-name disk_used_percent \
  --dimensions Name=InstanceId,Value=i-xxx Name=path,Value=/ \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Average

# List all custom metrics published by the agent
aws cloudwatch list-metrics --namespace MigratedVMware
```

### EBS Volume Metrics

```bash
# Volume read latency
aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name VolumeReadLatency \
  --dimensions Name=VolumeId,Value=vol-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Average

# Volume queue length (indicates I/O bottleneck)
aws cloudwatch get-metric-statistics --namespace AWS/EBS --metric-name VolumeQueueLength \
  --dimensions Name=VolumeId,Value=vol-xxx \
  --start-time 2026-01-01T00:00:00Z --end-time 2026-01-02T00:00:00Z \
  --period 300 --statistics Average
```

## CloudWatch Logs Setup and Insights

### Create Log Groups

```bash
# Create log group for migrated application
aws logs create-log-group --log-group-name /migration/app-name

# Set retention policy (30 days recommended for migration validation)
aws logs put-retention-policy --log-group-name /migration/app-name --retention-in-days 30

# Create log group with tags
aws logs create-log-group --log-group-name /migration/app-name \
  --tags Project=VMwareMigration,Environment=Production
```

### CloudWatch Logs Insights Queries

```bash
# Find errors in migrated application logs
aws logs start-query --log-group-name /migration/app-name \
  --start-time $(date -d '1 hour ago' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 20'

# Get query results (use query-id from start-query response)
aws logs get-query-results --query-id <query-id>

# Count errors by type over time
aws logs start-query --log-group-name /migration/app-name \
  --start-time $(date -d '24 hours ago' +%s) --end-time $(date +%s) \
  --query-string 'filter @message like /ERROR/
    | parse @message "* ERROR * - *" as timestamp, component, errorMsg
    | stats count(*) as errorCount by component
    | sort errorCount desc'

# Analyze response times post-migration
aws logs start-query --log-group-name /migration/app-name \
  --start-time $(date -d '1 hour ago' +%s) --end-time $(date +%s) \
  --query-string 'filter @message like /response_time/
    | parse @message "response_time=*ms" as latency
    | stats avg(latency) as avgLatency, max(latency) as maxLatency, pct(latency, 95) as p95Latency by bin(5m)'

# Find disk space warnings
aws logs start-query --log-group-name /migration/app-name \
  --start-time $(date -d '24 hours ago' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message
    | filter @message like /disk|storage|space|full/
    | sort @timestamp desc
    | limit 50'

# Identify boot issues after migration
aws logs start-query --log-group-name /migration/app-name \
  --start-time $(date -d '7 days ago' +%s) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message
    | filter @message like /boot|startup|init|systemd/
    | filter @message like /fail|error|warning/
    | sort @timestamp desc
    | limit 50'
```

## Alarm Configuration

### CPU Alarms

```bash
# High CPU alarm for migrated instance
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-high-cpu" \
  --metric-name CPUUtilization --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-xxx \
  --statistic Average --period 300 --threshold 80 \
  --comparison-operator GreaterThanThreshold --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "CPU above 80% for 10 minutes on migrated VM" \
  --treat-missing-data notBreaching
```

### Memory Alarms (Custom Metric)

```bash
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-high-memory" \
  --metric-name mem_used_percent --namespace MigratedVMware \
  --dimensions Name=InstanceId,Value=i-xxx \
  --statistic Average --period 300 --threshold 85 \
  --comparison-operator GreaterThanThreshold --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "Memory above 85% for 10 minutes on migrated VM" \
  --treat-missing-data breaching
```

### Disk Alarms

```bash
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-disk-full" \
  --metric-name disk_used_percent --namespace MigratedVMware \
  --dimensions Name=InstanceId,Value=i-xxx Name=path,Value=/ \
  --statistic Average --period 300 --threshold 90 \
  --comparison-operator GreaterThanThreshold --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "Disk above 90% on migrated VM root volume" \
  --treat-missing-data breaching
```

### Status Check Alarm

```bash
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-status-check" \
  --metric-name StatusCheckFailed --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-xxx \
  --statistic Maximum --period 60 --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "Status check failure on migrated VM"
```

### Network Anomaly Alarm

```bash
# Alarm when network drops significantly (possible connectivity issue)
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-network-drop" \
  --metric-name NetworkIn --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=i-xxx \
  --statistic Sum --period 300 --threshold 1000 \
  --comparison-operator LessThanThreshold --evaluation-periods 3 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "Network traffic dropped significantly on migrated VM"
```

### List and Describe Alarms

```bash
# List all migration-related alarms
aws cloudwatch describe-alarms --alarm-name-prefix "migrated-vm-"

# Check alarm state
aws cloudwatch describe-alarms --state-value ALARM

# Get alarm history
aws cloudwatch describe-alarm-history --alarm-name "migrated-vm-high-cpu" --history-item-type StateUpdate
```

## SNS Topic and Notification Setup

```bash
# Create SNS topic for migration alerts
aws sns create-topic --name migration-alerts

# Subscribe email
aws sns subscribe --topic-arn arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --protocol email --notification-endpoint ops-team@example.com

# Subscribe Lambda (for automated remediation)
aws sns subscribe --topic-arn arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --protocol lambda --notification-endpoint arn:aws:lambda:REGION:ACCOUNT:function:migration-alert-handler

# Subscribe HTTPS endpoint (PagerDuty, Slack webhook, etc.)
aws sns subscribe --topic-arn arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --protocol https --notification-endpoint https://events.pagerduty.com/integration/xxx/enqueue

# Publish test notification
aws sns publish --topic-arn arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --subject "Test Alert" --message "Testing migration monitoring alerts"
```

## Dashboard Creation

### Create Migration Fleet Dashboard

```bash
aws cloudwatch put-dashboard --dashboard-name "VMware-Migration-Fleet" \
  --dashboard-body file://migration-dashboard.json
```

Dashboard JSON template (`migration-dashboard.json`):

```json
{
  "widgets": [
    {
      "type": "text",
      "x": 0, "y": 0, "width": 24, "height": 1,
      "properties": {
        "markdown": "# VMware Migration Fleet - Post-Migration Monitoring"
      }
    },
    {
      "type": "metric",
      "x": 0, "y": 1, "width": 12, "height": 6,
      "properties": {
        "title": "CPU Utilization - Migrated VMs",
        "metrics": [
          ["AWS/EC2", "CPUUtilization", "InstanceId", "i-instance1", {"label": "Web Server 1"}],
          ["AWS/EC2", "CPUUtilization", "InstanceId", "i-instance2", {"label": "App Server 1"}],
          ["AWS/EC2", "CPUUtilization", "InstanceId", "i-instance3", {"label": "DB Server 1"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 300,
        "stat": "Average"
      }
    },
    {
      "type": "metric",
      "x": 12, "y": 1, "width": 12, "height": 6,
      "properties": {
        "title": "Memory Utilization - Migrated VMs",
        "metrics": [
          ["MigratedVMware", "mem_used_percent", "InstanceId", "i-instance1", {"label": "Web Server 1"}],
          ["MigratedVMware", "mem_used_percent", "InstanceId", "i-instance2", {"label": "App Server 1"}],
          ["MigratedVMware", "mem_used_percent", "InstanceId", "i-instance3", {"label": "DB Server 1"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 300,
        "stat": "Average"
      }
    },
    {
      "type": "metric",
      "x": 0, "y": 7, "width": 12, "height": 6,
      "properties": {
        "title": "Disk Utilization - Migrated VMs",
        "metrics": [
          ["MigratedVMware", "disk_used_percent", "InstanceId", "i-instance1", "path", "/", {"label": "Web Server 1"}],
          ["MigratedVMware", "disk_used_percent", "InstanceId", "i-instance2", "path", "/", {"label": "App Server 1"}],
          ["MigratedVMware", "disk_used_percent", "InstanceId", "i-instance3", "path", "/", {"label": "DB Server 1"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 300,
        "stat": "Average"
      }
    },
    {
      "type": "metric",
      "x": 12, "y": 7, "width": 12, "height": 6,
      "properties": {
        "title": "Network Traffic - Migrated VMs",
        "metrics": [
          ["AWS/EC2", "NetworkIn", "InstanceId", "i-instance1", {"label": "Web In"}],
          ["AWS/EC2", "NetworkOut", "InstanceId", "i-instance1", {"label": "Web Out"}],
          ["AWS/EC2", "NetworkIn", "InstanceId", "i-instance2", {"label": "App In"}],
          ["AWS/EC2", "NetworkOut", "InstanceId", "i-instance2", {"label": "App Out"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 300,
        "stat": "Sum"
      }
    },
    {
      "type": "metric",
      "x": 0, "y": 13, "width": 12, "height": 6,
      "properties": {
        "title": "Status Checks - Migrated VMs",
        "metrics": [
          ["AWS/EC2", "StatusCheckFailed", "InstanceId", "i-instance1", {"label": "Web Server 1"}],
          ["AWS/EC2", "StatusCheckFailed", "InstanceId", "i-instance2", {"label": "App Server 1"}],
          ["AWS/EC2", "StatusCheckFailed", "InstanceId", "i-instance3", {"label": "DB Server 1"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 60,
        "stat": "Maximum"
      }
    },
    {
      "type": "metric",
      "x": 12, "y": 13, "width": 12, "height": 6,
      "properties": {
        "title": "EBS Volume Latency",
        "metrics": [
          ["AWS/EBS", "VolumeReadLatency", "VolumeId", "vol-xxx1", {"label": "Web Root Read"}],
          ["AWS/EBS", "VolumeWriteLatency", "VolumeId", "vol-xxx1", {"label": "Web Root Write"}],
          ["AWS/EBS", "VolumeReadLatency", "VolumeId", "vol-xxx2", {"label": "DB Data Read"}],
          ["AWS/EBS", "VolumeWriteLatency", "VolumeId", "vol-xxx2", {"label": "DB Data Write"}]
        ],
        "view": "timeSeries",
        "stacked": false,
        "region": "us-east-1",
        "period": 300,
        "stat": "Average"
      }
    },
    {
      "type": "alarm",
      "x": 0, "y": 19, "width": 24, "height": 3,
      "properties": {
        "title": "Migration Fleet Alarms",
        "alarms": [
          "arn:aws:cloudwatch:REGION:ACCOUNT:alarm:migrated-vm-high-cpu",
          "arn:aws:cloudwatch:REGION:ACCOUNT:alarm:migrated-vm-high-memory",
          "arn:aws:cloudwatch:REGION:ACCOUNT:alarm:migrated-vm-disk-full",
          "arn:aws:cloudwatch:REGION:ACCOUNT:alarm:migrated-vm-status-check"
        ]
      }
    }
  ]
}
```

### List and Manage Dashboards

```bash
# List dashboards
aws cloudwatch list-dashboards

# Get dashboard body
aws cloudwatch get-dashboard --dashboard-name "VMware-Migration-Fleet"

# Delete dashboard
aws cloudwatch delete-dashboards --dashboard-names "VMware-Migration-Fleet"
```

## Application Performance Comparison (Pre vs Post Migration)

### Capture Baseline Metrics

Compare performance before and after migration to validate the migration was successful.

```bash
# Export pre-migration baseline (run before cutover)
aws cloudwatch get-metric-data --metric-data-queries '[
  {
    "Id": "cpu",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/EC2",
        "MetricName": "CPUUtilization",
        "Dimensions": [{"Name": "InstanceId", "Value": "i-xxx"}]
      },
      "Period": 3600,
      "Stat": "Average"
    }
  },
  {
    "Id": "netin",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/EC2",
        "MetricName": "NetworkIn",
        "Dimensions": [{"Name": "InstanceId", "Value": "i-xxx"}]
      },
      "Period": 3600,
      "Stat": "Sum"
    }
  }
]' --start-time 2026-01-01T00:00:00Z --end-time 2026-01-08T00:00:00Z > baseline-metrics.json

# Export post-migration metrics (run 1 week after cutover)
# Use the same query with the new instance ID and updated time range
# Compare averages, p95, and max values between baseline and post-migration
```

### Metric Math for Comparison

```bash
# Use metric math to compare current vs baseline threshold
aws cloudwatch get-metric-data --metric-data-queries '[
  {
    "Id": "current_cpu",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/EC2",
        "MetricName": "CPUUtilization",
        "Dimensions": [{"Name": "InstanceId", "Value": "i-new-instance"}]
      },
      "Period": 3600,
      "Stat": "Average"
    }
  },
  {
    "Id": "baseline_threshold",
    "Expression": "current_cpu - 50",
    "Label": "Deviation from 50% baseline"
  }
]' --start-time 2026-02-01T00:00:00Z --end-time 2026-02-02T00:00:00Z
```

### Anomaly Detection for Post-Migration Validation

```bash
# Create anomaly detection model based on post-migration data
aws cloudwatch put-anomaly-detector \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxx \
  --stat Average

# Create alarm based on anomaly detection
aws cloudwatch put-metric-alarm --alarm-name "migrated-vm-cpu-anomaly" \
  --metrics '[
    {
      "Id": "cpu",
      "MetricStat": {
        "Metric": {
          "Namespace": "AWS/EC2",
          "MetricName": "CPUUtilization",
          "Dimensions": [{"Name": "InstanceId", "Value": "i-xxx"}]
        },
        "Period": 300,
        "Stat": "Average"
      }
    },
    {
      "Id": "anomaly_band",
      "Expression": "ANOMALY_DETECTION_BAND(cpu, 2)"
    }
  ]' \
  --threshold-metric-id anomaly_band \
  --comparison-operator LessThanLowerOrGreaterThanUpperThreshold \
  --evaluation-periods 3 \
  --alarm-actions arn:aws:sns:REGION:ACCOUNT:migration-alerts \
  --alarm-description "Anomalous CPU behavior on migrated VM"
```

## X-Ray for Application Tracing

If migrated applications support distributed tracing, enable X-Ray for end-to-end visibility.

### Install X-Ray Daemon

```bash
# Install X-Ray daemon on Linux
curl https://s3.us-east-2.amazonaws.com/aws-xray-assets.us-east-2/xray-daemon/aws-xray-daemon-linux-3.x.zip -o xray-daemon.zip
unzip xray-daemon.zip
sudo cp xray-daemon /usr/local/bin/
sudo xray-daemon -o -n us-east-1 &

# Install via SSM
aws ssm send-command --document-name "AWS-ConfigureAWSPackage" \
  --parameters '{"action":["Install"],"name":["AWSXRayDaemon"]}' \
  --targets "Key=instanceids,Values=i-xxx"
```

### Query X-Ray Traces

```bash
# Get trace summaries for the migrated application
aws xray get-trace-summaries \
  --start-time $(date -d '1 hour ago' +%s) \
  --end-time $(date +%s) \
  --filter-expression 'service("migrated-app") AND responsetime > 1'

# Get service graph
aws xray get-service-graph \
  --start-time $(date -d '1 hour ago' +%s) \
  --end-time $(date +%s)

# Get trace details
aws xray batch-get-traces --trace-ids <trace-id>
```

## Troubleshooting

### Missing Metrics

```bash
# Check if CloudWatch agent is running (Linux)
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status

# Check agent logs (Linux)
tail -100 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

# Check agent logs (Windows)
Get-Content "C:\ProgramData\Amazon\AmazonCloudWatchAgent\Logs\amazon-cloudwatch-agent.log" -Tail 100

# Verify IAM role has CloudWatch permissions
aws iam list-attached-role-policies --role-name <instance-role-name>

# Required IAM permissions:
# - cloudwatch:PutMetricData
# - logs:CreateLogStream
# - logs:PutLogEvents
# - logs:CreateLogGroup
# - ssm:GetParameter (if config stored in Parameter Store)
```

### Agent Connectivity Issues

```bash
# Test connectivity to CloudWatch endpoint
curl -s https://monitoring.us-east-1.amazonaws.com/

# Test connectivity to Logs endpoint
curl -s https://logs.us-east-1.amazonaws.com/

# Check security group allows outbound HTTPS (443)
aws ec2 describe-security-groups --group-ids sg-xxx \
  --query 'SecurityGroups[*].IpPermissionsEgress'

# Check VPC endpoint if in private subnet
aws ec2 describe-vpc-endpoints \
  --filters "Name=service-name,Values=com.amazonaws.us-east-1.monitoring"

# Restart the agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a stop
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
```

### Log Delivery Delays

```bash
# Check log group ingestion
aws logs describe-log-streams --log-group-name /migration/app-name \
  --order-by LastEventTime --descending --limit 5

# Check if agent buffer is full (look for buffer-related errors)
grep -i "buffer\|overflow\|drop" /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

# Increase agent buffer size in config
# Add to agent section: "force_flush_interval": 5

# Check CloudWatch service limits
aws service-quotas get-service-quota \
  --service-code logs \
  --quota-code L-D2832E65
```

### Alarm Not Triggering

```bash
# Check alarm configuration
aws cloudwatch describe-alarms --alarm-names "migrated-vm-high-cpu"

# Verify the metric has data
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxx \
  --start-time $(date -d '1 hour ago' --iso-8601=seconds) \
  --end-time $(date --iso-8601=seconds) \
  --period 300 --statistics Average

# Check if treat-missing-data is causing issues
# "missing" = alarm stays in current state
# "breaching" = missing data counts as breach
# "notBreaching" = missing data does not count as breach
# "ignore" = alarm evaluates only existing data points

# Force alarm state for testing
aws cloudwatch set-alarm-state --alarm-name "migrated-vm-high-cpu" \
  --state-value ALARM --state-reason "Manual test"
```

## Boundaries

- **IAM and VPC configuration**: Use `$aws` skill for IAM role creation, VPC endpoint setup, and security group configuration.
- **Migration replication monitoring**: Use `$aws-mgn-operations` skill for MGN replication lag, source server status, and cutover tracking.
- This skill focuses on post-migration observability: metrics, logs, alarms, dashboards, and performance validation after workloads are running on EC2.
