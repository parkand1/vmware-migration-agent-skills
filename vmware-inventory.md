---
name: vmware-inventory
description: Use when assessing and inventorying a source VMware environment for migration planning. Covers vCenter connectivity, VM inventory collection (RVTools, AWS Agentless Collector, PowerCLI, govc), performance data analysis, dependency mapping, ESXi host assessment, and migration readiness validation. Trigger for VM discovery, right-sizing analysis, compatibility checks, and pre-migration checklists.
---

# VMware Inventory Skill

## 1. Establish vCenter connectivity

### vSphere Client (HTML5)
- Access: `https://vcenter.domain.com/ui`
- Login with SSO administrator or assigned role.
- Navigate: Menu > VMs and Templates for full inventory tree.

### PowerCLI connection
```powershell
# Install VMware PowerCLI
Install-Module -Name VMware.PowerCLI -Scope CurrentUser -Force

# Ignore certificate warnings (lab environments)
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

# Connect to vCenter
Connect-VIServer -Server vcenter.domain.com -User admin@vsphere.local -Password '<password>'

# Verify connection
$global:DefaultVIServer
```

### govc CLI
```bash
# Install govc
curl -L -o govc.tar.gz https://github.com/vmware/govmomi/releases/latest/download/govc_$(uname -s)_$(uname -m).tar.gz
tar -xzf govc.tar.gz govc && chmod +x govc && sudo mv govc /usr/local/bin/

# Set environment variables
export GOVC_URL=vcenter.domain.com
export GOVC_USERNAME=admin@vsphere.local
export GOVC_PASSWORD='password'
export GOVC_INSECURE=true   # skip certificate verification

# Verify connectivity
govc about
govc ls
```

## 2. VM inventory collection methods

### RVTools
- Download from https://www.robware.net/rvtools/
- Run on a Windows machine with network access to vCenter.
- Connect: File > Connect, enter vCenter FQDN and credentials.
- Key export sheets:

| Sheet | Data captured |
|-------|--------------|
| vInfo | VM name, power state, CPUs, memory, provisioned/in-use disk, OS, Tools status, host, cluster, resource pool, folder, annotation |
| vCPU | CPU count, cores per socket, CPU reservation/limit, CPU ready %, CPU usage MHz |
| vMemory | Memory size, reservation, limit, active/consumed/ballooned/swapped memory |
| vDisk | VMDK paths, capacity, thin/thick provisioning, disk mode, controller type |
| vNetwork | NIC type, MAC address, port group, connected status, IP address |
| vHost | ESXi hostname, version/build, CPU model, physical cores, memory, uptime |
| vPartition | Guest OS disk partitions, capacity, free space |
| vSnapshot | VMs with snapshots, snapshot name, size, creation date |

- Export: File > Export all to xlsx, or individual tabs to CSV.
- Best practice: Run during business hours for representative performance data.

### AWS Application Discovery Service — Agentless Collector
- Download OVA from the AWS console (Migration Hub > Discover > Data Collectors).
- Deploy OVA in vCenter:
  1. Right-click datacenter or cluster > Deploy OVF Template.
  2. Select the downloaded OVA file.
  3. Configure network (must reach both vCenter and AWS endpoints on TCP 443).
  4. Power on the appliance.
- Initial setup via the collector VM console:
  1. Access `https://<collector-ip>` in browser.
  2. Configure vCenter connection (FQDN, credentials with read-only role).
  3. Configure AWS credentials (IAM user with `AWSApplicationDiscoveryAgentlessCollectionAccess` policy).
  4. Start data collection.
- Collection cycle: automatic every 60 minutes.
- Data collected: VM name, OS, CPU/RAM specs, disk, network, power state, performance metrics.
- Verify discovery:
```bash
aws discovery get-discovery-summary --region us-east-1
aws discovery list-configurations --configuration-type SERVER --region us-east-1
```

### PowerCLI inventory commands
```powershell
# Basic VM inventory
Get-VM | Select Name, PowerState, NumCpu, MemoryGB, ProvisionedSpaceGB | Export-Csv -Path vm_inventory.csv -NoTypeInformation

# Detailed VM inventory with OS and Tools status
Get-VM | Select Name, PowerState, NumCpu, MemoryGB, ProvisionedSpaceGB,
    @{N='GuestOS'; E={$_.Guest.OSFullName}},
    @{N='ToolsStatus'; E={$_.Guest.ExtensionData.ToolsStatus}},
    @{N='ToolsVersion'; E={$_.Guest.ToolsVersion}},
    @{N='IPAddress'; E={$_.Guest.IPAddress -join ','}},
    @{N='Host'; E={$_.VMHost.Name}},
    @{N='Cluster'; E={$_.VMHost.Parent.Name}},
    @{N='Folder'; E={$_.Folder.Name}},
    @{N='HardwareVersion'; E={$_.HardwareVersion}},
    @{N='BootType'; E={$_.ExtensionData.Config.Firmware}} |
  Export-Csv -Path vm_detailed_inventory.csv -NoTypeInformation

# Disk details per VM
Get-VM | ForEach-Object {
    $vm = $_
    Get-HardDisk -VM $vm | Select @{N='VMName'; E={$vm.Name}},
        Name, CapacityGB, StorageFormat, DiskType, Filename,
        @{N='Controller'; E={
            $ctrl = $_.ExtensionData.ControllerKey
            ($vm.ExtensionData.Config.Hardware.Device | Where-Object {$_.Key -eq $ctrl}).GetType().Name
        }}
} | Export-Csv -Path vm_disks.csv -NoTypeInformation

# Network details per VM
Get-VM | ForEach-Object {
    $vm = $_
    Get-NetworkAdapter -VM $vm | Select @{N='VMName'; E={$vm.Name}},
        Name, Type, NetworkName, MacAddress, ConnectionState
} | Export-Csv -Path vm_networks.csv -NoTypeInformation

# Snapshot inventory (must clean before migration)
Get-VM | Get-Snapshot | Select VM, Name, SizeGB, Created | Export-Csv -Path vm_snapshots.csv -NoTypeInformation

# Resource pool and folder structure
Get-ResourcePool | Select Name, CpuLimitMHz, MemLimitMB, NumCpuShares, NumMemShares
Get-Folder -Type VM | Select Name, @{N='Path'; E={$_.ExtensionData.Parent}}
```

### govc CLI inventory commands
```bash
# List all VMs in a datacenter
govc ls /datacenter/vm

# Detailed VM info (JSON output)
govc vm.info -json /datacenter/vm/*

# VM info as table
govc vm.info /datacenter/vm/* 2>/dev/null

# List all VMs with specific fields
govc ls -l -json /datacenter/vm | jq '.elements[] | {name: .Object.Name, path: .Path}'

# Get VM guest info (OS, IP, Tools)
govc guest.ls /datacenter/vm/*

# Disk info
govc device.ls -vm /datacenter/vm/myvm
govc device.info -vm /datacenter/vm/myvm disk-*

# Network info
govc device.info -vm /datacenter/vm/myvm ethernet-*

# Datastore usage
govc datastore.ls
govc datastore.info

# Cluster and host info
govc ls /datacenter/host
govc host.info /datacenter/host/cluster/*
```

## 3. Performance data analysis

### CPU utilization
```powershell
# Average CPU usage over last 30 days
Get-VM | ForEach-Object {
    $stats = Get-Stat -Entity $_ -Stat cpu.usage.average -Start (Get-Date).AddDays(-30) -IntervalMins 60
    [PSCustomObject]@{
        VM = $_.Name
        vCPUs = $_.NumCpu
        AvgCPU_Pct = [math]::Round(($stats | Measure-Object -Property Value -Average).Average, 2)
        MaxCPU_Pct = [math]::Round(($stats | Measure-Object -Property Value -Maximum).Maximum, 2)
        P95CPU_Pct = [math]::Round(($stats | Sort-Object Value | Select -Last ([math]::Ceiling($stats.Count * 0.05)) | Select -First 1).Value, 2)
    }
} | Export-Csv -Path cpu_analysis.csv -NoTypeInformation
```

Right-sizing guidance:
| Avg CPU % | Recommendation |
|-----------|---------------|
| < 10% | Over-provisioned — reduce vCPUs or use smaller instance type |
| 10-70% | Appropriately sized |
| > 70% sustained | Under-provisioned — consider larger instance type |

### Memory usage
```powershell
# Memory utilization over last 30 days
Get-VM | ForEach-Object {
    $stats = Get-Stat -Entity $_ -Stat mem.usage.average -Start (Get-Date).AddDays(-30) -IntervalMins 60
    [PSCustomObject]@{
        VM = $_.Name
        AllocatedGB = $_.MemoryGB
        AvgMem_Pct = [math]::Round(($stats | Measure-Object -Property Value -Average).Average, 2)
        MaxMem_Pct = [math]::Round(($stats | Measure-Object -Property Value -Maximum).Maximum, 2)
    }
} | Export-Csv -Path memory_analysis.csv -NoTypeInformation
```

Key: Compare allocated vs actual usage. VMs with < 20% average memory usage are candidates for right-sizing.

### Disk I/O
```powershell
# Disk I/O rates for EBS sizing
Get-VM | ForEach-Object {
    $read = Get-Stat -Entity $_ -Stat disk.read.average -Start (Get-Date).AddDays(-7) -IntervalMins 60
    $write = Get-Stat -Entity $_ -Stat disk.write.average -Start (Get-Date).AddDays(-7) -IntervalMins 60
    [PSCustomObject]@{
        VM = $_.Name
        AvgReadKBps = [math]::Round(($read | Measure-Object -Property Value -Average).Average, 2)
        MaxReadKBps = [math]::Round(($read | Measure-Object -Property Value -Maximum).Maximum, 2)
        AvgWriteKBps = [math]::Round(($write | Measure-Object -Property Value -Average).Average, 2)
        MaxWriteKBps = [math]::Round(($write | Measure-Object -Property Value -Maximum).Maximum, 2)
    }
} | Export-Csv -Path disk_io_analysis.csv -NoTypeInformation
```

EBS type mapping guidance:
| I/O pattern | Recommended EBS |
|-------------|----------------|
| Low (< 100 IOPS avg) | gp3 (baseline) |
| Moderate (100-3000 IOPS) | gp3 (provisioned IOPS) |
| High (3000-16000 IOPS) | io1/io2 |
| Throughput-heavy (sequential) | st1 |

### Network throughput
```powershell
# Network throughput for bandwidth planning
Get-VM | ForEach-Object {
    $rx = Get-Stat -Entity $_ -Stat net.received.average -Start (Get-Date).AddDays(-7) -IntervalMins 60
    $tx = Get-Stat -Entity $_ -Stat net.transmitted.average -Start (Get-Date).AddDays(-7) -IntervalMins 60
    [PSCustomObject]@{
        VM = $_.Name
        AvgRxKBps = [math]::Round(($rx | Measure-Object -Property Value -Average).Average, 2)
        MaxRxKBps = [math]::Round(($rx | Measure-Object -Property Value -Maximum).Maximum, 2)
        AvgTxKBps = [math]::Round(($tx | Measure-Object -Property Value -Average).Average, 2)
        MaxTxKBps = [math]::Round(($tx | Measure-Object -Property Value -Maximum).Maximum, 2)
    }
} | Export-Csv -Path network_analysis.csv -NoTypeInformation
```

## 4. Dependency mapping

### Network flow analysis from vCenter
```powershell
# Identify VMs on the same port group (likely dependencies)
Get-VirtualPortGroup | ForEach-Object {
    $pg = $_
    Get-VM -PortGroup $pg | Select @{N='PortGroup'; E={$pg.Name}},
        @{N='VLAN'; E={$pg.VLanId}}, Name,
        @{N='IPAddress'; E={$_.Guest.IPAddress -join ','}}
} | Export-Csv -Path portgroup_mapping.csv -NoTypeInformation

# Cross-reference with vSwitch
Get-VirtualSwitch | ForEach-Object {
    $vsw = $_
    Get-VirtualPortGroup -VirtualSwitch $vsw | Select @{N='vSwitch'; E={$vsw.Name}},
        Name, VLanId,
        @{N='VMCount'; E={(Get-VM -PortGroup $_).Count}}
}
```

### Application dependency grouping
Steps for manual dependency analysis:
1. Export RVTools vInfo and vNetwork sheets.
2. Group VMs by: same port group/VLAN, same cluster/resource pool, naming convention patterns.
3. Validate with application owners: which VMs form an application stack (web + app + db).
4. Document inter-VM communication ports and protocols.
5. Flag VMs that communicate across VLANs — these need security group rules in AWS.

### Port group and VLAN mapping
```powershell
# Complete VLAN to VM mapping
$report = @()
foreach ($pg in (Get-VirtualPortGroup)) {
    $vms = Get-VM -PortGroup $pg -ErrorAction SilentlyContinue
    foreach ($vm in $vms) {
        $nics = Get-NetworkAdapter -VM $vm | Where-Object { $_.NetworkName -eq $pg.Name }
        foreach ($nic in $nics) {
            $report += [PSCustomObject]@{
                PortGroup = $pg.Name
                VLAN = $pg.VLanId
                VMName = $vm.Name
                NIC = $nic.Name
                MACAddress = $nic.MacAddress
                IPAddress = ($vm.Guest.IPAddress | Where-Object { $_ -match '^\d' }) -join ','
                Connected = $nic.ConnectionState.Connected
            }
        }
    }
}
$report | Export-Csv -Path vlan_vm_mapping.csv -NoTypeInformation
```

## 5. Migration readiness assessment

### Supported operating systems

| OS Family | Supported Versions |
|-----------|--------------------|
| RHEL | 7.x, 8.x, 9.x |
| CentOS | 7.x, 8.x |
| Ubuntu | 16.04, 18.04, 20.04, 22.04 LTS |
| SLES | 12 SP5+, 15 SP1+ |
| Debian | 9, 10, 11, 12 |
| Oracle Linux | 7.x, 8.x |
| Fedora | 37, 38, 39 |
| Windows Server | 2012, 2012 R2, 2016, 2019, 2022 |
| Windows Desktop | 10, 11 (BYOL only) |

### Disk configuration requirements

| Check | Requirement |
|-------|------------|
| Partition table | MBR or GPT supported |
| Max disks per VM | 60 disks |
| Max volume size | 64 TB |
| Disk format | Thick or Thin provisioned |
| Root/boot disk | Must be on first controller |
| Dynamic disks (Windows) | Not supported — convert to basic |
| LVM (Linux) | Supported |
| Software RAID | Supported (md-raid) |

### Network configuration requirements

| Check | Requirement |
|-------|------------|
| Static IP | Supported; will need post-migration IP update or ENI config |
| DHCP | Supported; ensure AWS VPC DHCP options configured |
| Multiple NICs | Supported; up to 8 NICs depending on instance type |
| IPv6 | Supported in dual-stack VPC |
| Bonded NICs | Will be converted to single ENI; reconfigure in AWS |

### Boot mode requirements

| Boot Mode | Support |
|-----------|---------|
| BIOS (legacy) | Fully supported |
| UEFI | Supported; ensure target instance type supports UEFI |
| Secure Boot | Must be disabled before migration |

### VMware Tools status check
```powershell
# Check VMware Tools status across all VMs
Get-VM | Select Name, PowerState,
    @{N='ToolsStatus'; E={$_.Guest.ExtensionData.ToolsStatus}},
    @{N='ToolsVersion'; E={$_.Guest.ToolsVersion}},
    @{N='ToolsRunning'; E={$_.Guest.ExtensionData.ToolsRunningStatus}} |
  Where-Object { $_.ToolsStatus -ne 'toolsOk' } |
  Export-Csv -Path tools_issues.csv -NoTypeInformation
```

Tools status values:
- `toolsOk` — installed and current
- `toolsOld` — installed but outdated
- `toolsNotInstalled` — not installed
- `toolsNotRunning` — installed but not running

### Snapshot cleanup (required before migration)
```powershell
# Find all VMs with snapshots
Get-VM | Get-Snapshot | Select VM, Name, SizeGB, Created, IsCurrent | Format-Table

# Remove all snapshots for a VM
Get-VM -Name 'myvm' | Get-Snapshot | Remove-Snapshot -RemoveChildren -Confirm:$false

# Bulk remove all snapshots (caution)
Get-VM | Get-Snapshot | Remove-Snapshot -RemoveChildren -Confirm:$false
```

Snapshots MUST be removed before migration. MGN will report `UNSUPPORTED_VM_CONFIGURATION` if snapshots exist.

### Pre-migration readiness checklist
```powershell
# Comprehensive readiness check
$readiness = Get-VM | ForEach-Object {
    $vm = $_
    $snaps = Get-Snapshot -VM $vm -ErrorAction SilentlyContinue
    $disks = Get-HardDisk -VM $vm
    [PSCustomObject]@{
        VMName = $vm.Name
        PowerState = $vm.PowerState
        OS = $vm.Guest.OSFullName
        ToolsStatus = $vm.Guest.ExtensionData.ToolsStatus
        BootType = $vm.ExtensionData.Config.Firmware
        NumCPU = $vm.NumCpu
        MemoryGB = $vm.MemoryGB
        DiskCount = $disks.Count
        TotalDiskGB = [math]::Round(($disks | Measure-Object -Property CapacityGB -Sum).Sum, 2)
        MaxDiskGB = [math]::Round(($disks | Measure-Object -Property CapacityGB -Maximum).Maximum, 2)
        HasSnapshots = ($null -ne $snaps -and $snaps.Count -gt 0)
        SnapshotCount = if ($snaps) { $snaps.Count } else { 0 }
        NICCount = (Get-NetworkAdapter -VM $vm).Count
        HardwareVersion = $vm.HardwareVersion
        MigrationReady = (
            $vm.PowerState -eq 'PoweredOn' -and
            $vm.Guest.ExtensionData.ToolsStatus -in @('toolsOk','toolsOld') -and
            ($null -eq $snaps -or $snaps.Count -eq 0) -and
            $disks.Count -le 60 -and
            ($disks | Measure-Object -Property CapacityGB -Maximum).Maximum -le 65536
        )
    }
}
$readiness | Export-Csv -Path migration_readiness.csv -NoTypeInformation

# Summary
$readiness | Group-Object MigrationReady | Select Name, Count | Format-Table
```

## 6. ESXi host assessment

```bash
# ESXi version and build
esxcli system version get

# Hostname and domain
esxcli system hostname get

# Storage filesystem list (datastores)
esxcli storage filesystem list

# NFS mounts
esxcli storage nfs list

# Physical NIC list
esxcli network nic list

# Virtual switch list
esxcli network vswitch standard list

# Running VMs
esxcli vm process list

# CPU info
esxcli hardware cpu global get

# Memory info
esxcli hardware memory get

# PCI devices
esxcli hardware pci list

# System serial/model
esxcli hardware platform get
```

PowerCLI host assessment:
```powershell
# ESXi host inventory
Get-VMHost | Select Name,
    @{N='Version'; E={$_.Version}},
    @{N='Build'; E={$_.Build}},
    @{N='Manufacturer'; E={$_.Manufacturer}},
    @{N='Model'; E={$_.Model}},
    @{N='CPUModel'; E={$_.ProcessorType}},
    @{N='CPUSockets'; E={$_.ExtensionData.Hardware.CpuInfo.NumCpuPackages}},
    @{N='CoresPerSocket'; E={$_.ExtensionData.Hardware.CpuInfo.NumCpuCores / $_.ExtensionData.Hardware.CpuInfo.NumCpuPackages}},
    @{N='TotalCores'; E={$_.ExtensionData.Hardware.CpuInfo.NumCpuCores}},
    @{N='TotalThreads'; E={$_.ExtensionData.Hardware.CpuInfo.NumCpuThreads}},
    @{N='MemoryGB'; E={[math]::Round($_.MemoryTotalGB, 2)}},
    @{N='MemoryUsedGB'; E={[math]::Round($_.MemoryUsageGB, 2)}},
    @{N='VMCount'; E={($_ | Get-VM).Count}},
    @{N='UptimeDays'; E={[math]::Round(((Get-Date) - $_.ExtensionData.Runtime.BootTime).TotalDays, 1)}} |
  Export-Csv -Path esxi_hosts.csv -NoTypeInformation

# Datastore usage
Get-Datastore | Select Name, Type, CapacityGB, FreeSpaceGB,
    @{N='UsedGB'; E={[math]::Round($_.CapacityGB - $_.FreeSpaceGB, 2)}},
    @{N='UsedPct'; E={[math]::Round((($_.CapacityGB - $_.FreeSpaceGB) / $_.CapacityGB) * 100, 1)}} |
  Export-Csv -Path datastore_usage.csv -NoTypeInformation
```

## 7. Troubleshooting

### vCenter connectivity issues
| Symptom | Resolution |
|---------|-----------|
| Cannot connect with PowerCLI | Verify FQDN resolves; check TCP 443; try `-Protocol https` |
| govc: connection refused | Confirm `GOVC_URL` format; check firewall on port 443 |
| Certificate errors | PowerCLI: `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`; govc: `GOVC_INSECURE=true` |
| SSO login fails | Verify domain (e.g., `admin@vsphere.local`); check password expiration |
| Timeout on large environments | Increase timeout: `Set-PowerCLIConfiguration -WebOperationTimeoutSeconds 600` |

### Collector OVA deployment issues
| Symptom | Resolution |
|---------|-----------|
| OVA deploy fails | Check datastore space; verify OVA checksum; try deploying to a different host |
| Collector cannot reach vCenter | Verify DNS; check firewall between collector and vCenter on TCP 443 |
| Collector cannot reach AWS | Ensure outbound TCP 443 to AWS endpoints; check proxy settings |
| No data collected after 2 hours | Check vCenter credentials; verify read-only permissions; restart collector |
| Stale data | Collector runs every 60 min; force refresh from collector console |

### Missing VMs in inventory
| Symptom | Resolution |
|---------|-----------|
| VMs not appearing in RVTools | Refresh connection; check vCenter permissions include the datacenter/folder |
| VMs missing from agentless collector | Verify collector vCenter scope (all datacenters vs specific); check for permission filtering |
| Powered-off VMs missing | Some tools skip powered-off by default; use filters to include all power states |
| Template VMs missing | Templates are not VMs; convert to VM first if migration is needed |
| VMs in nested vCenter | Agentless collector only connects to one vCenter; connect to each separately |

## 8. Boundary with adjacent skills

- Use `$aws-transform` for AWS-side discovery, wave planning, network conversion, and server migration lifecycle.
- Use `$aws-mgn-operations` for MGN replication agent installation, replication monitoring, test/cutover execution, and troubleshooting replication issues.

For operating reference, read `references/operations.md`.
For official links, read `references/official-links.md`.
