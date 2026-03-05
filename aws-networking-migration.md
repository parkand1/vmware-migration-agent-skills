# AWS Networking Migration Skill

Expert guidance for converting VMware network topologies to AWS VPC architectures during VMware-to-AWS migration using AWS Transform (Application Migration Service).

---

## 1. VMware Network Topology Analysis

Before designing the AWS network, perform a thorough inventory of the existing VMware environment.

### VMware Constructs to Catalog

**Standard vSwitches (vSS)**
- Port groups and their VLAN assignments
- NIC teaming policies (active/standby, load balancing)
- Traffic shaping settings (ingress/egress bandwidth limits)
- Security policies (promiscuous mode, MAC changes, forged transmits)

**Distributed vSwitches (dvS)**
- Distributed port groups and VLAN trunking configuration
- Private VLANs (primary, isolated, community)
- Network I/O Control (NIOC) resource pools and shares
- Port mirroring sessions
- NetFlow/IPFIX export configuration
- LACP uplink configuration

**VLANs**
- VLAN IDs and their purpose (management, vMotion, storage, VM traffic)
- Inter-VLAN routing configuration on physical switches or router-on-a-stick
- VLAN-to-subnet IP mapping (e.g., VLAN 100 = 10.1.100.0/24)

**Firewall and Routing**
- NSX-T or NSX-V micro-segmentation rules
- Distributed Firewall (DFW) rule sets
- Edge Services Gateway (ESG) firewall rules and NAT configuration
- Static routes and dynamic routing (OSPF, BGP) on ESGs
- Physical firewall rules governing VM traffic

### Discovery Commands (VMware)

```powershell
# PowerCLI: List all standard vSwitches and port groups
Get-VMHost | Get-VirtualSwitch -Standard | Format-Table VMHost, Name, Nic
Get-VMHost | Get-VirtualPortGroup | Format-Table VMHost, VirtualSwitch, Name, VLanId

# PowerCLI: List distributed vSwitches and port groups
Get-VDSwitch | Format-Table Name, NumPorts, Vendor, Version
Get-VDPortgroup | Format-Table Name, VDSwitch, VlanConfiguration, PortBinding

# PowerCLI: Export VM-to-network mapping
Get-VM | Get-NetworkAdapter | Select-Object Parent, Name, NetworkName, Type, MacAddress | Export-Csv vm-network-map.csv

# PowerCLI: List NSX-T firewall rules (if NSX Manager available)
# Use NSX-T REST API: GET /policy/api/v1/infra/domains/default/security-policies
```

---

## 2. VMware-to-AWS Network Mapping

### Core Mapping Table

| VMware Construct | AWS Equivalent | Notes |
|---|---|---|
| vCenter Datacenter | AWS Region | Geographic boundary |
| Cluster | Availability Zone(s) | Fault domain mapping |
| Distributed vSwitch (dvS) | VPC | Logical network boundary |
| Standard vSwitch (vSS) | VPC (simpler) | Single-host scope maps to simpler VPC |
| VLAN / Port Group | Subnet | Layer 2 segment becomes Layer 3 subnet |
| VLAN Trunk | Multiple Subnets in VPC | Each VLAN becomes a distinct subnet |
| Private VLAN (isolated) | Separate Subnet + restrictive Security Group | No direct PVLAN equivalent |
| Private VLAN (community) | Shared Subnet + permissive Security Group | Intra-community communication |
| NSX DFW Rules | Security Groups | Stateful instance-level firewall |
| ESG Firewall Rules | Network ACLs | Stateless subnet-level firewall |
| ESG NAT | NAT Gateway / Elastic IP | Outbound NAT or 1:1 NAT |
| ESG Load Balancer | ALB / NLB / ELB | Application or network load balancing |
| ESG Router | VPC Route Table | Per-subnet routing decisions |
| Inter-VLAN Router | VPC Route Table + Subnets | Routing between subnets is automatic in VPC |
| Physical Firewall (perimeter) | Network ACL + Security Group + AWS WAF | Defense-in-depth layers |
| NSX Logical Router (Tier-0) | Transit Gateway | Inter-VPC and external routing |
| NSX Logical Router (Tier-1) | VPC Router (implicit) | Per-VPC routing |
| vMotion Network | N/A (managed by AWS) | No equivalent needed |
| Storage Network (NFS/iSCSI) | EBS / EFS / FSx (no dedicated network) | Storage is API-driven, not network-driven |
| Management Network | Management VPC or Subnet | Bastion hosts, Systems Manager |

### Key Differences to Communicate to Teams

1. **No Layer 2 adjacency**: AWS VPC is Layer 3. VMs that relied on Layer 2 broadcast within a VLAN will need application-level changes or placement in the same subnet.
2. **Implicit routing**: All subnets within a VPC can route to each other by default via the VPC router (local route). There is no need to configure inter-VLAN routing.
3. **Stateful vs. stateless**: Security Groups are stateful (return traffic auto-allowed). Network ACLs are stateless (must explicitly allow return traffic).
4. **No promiscuous mode**: AWS does not support promiscuous mode. Applications relying on network sniffing need VPC Traffic Mirroring.
5. **MAC address management**: AWS assigns MAC addresses to ENIs. Applications that depend on specific MAC addresses need reconfiguration.

---

## 3. AWS VPC Design Patterns for Migration

### Pattern 1: Single VPC (Small Environments, < 50 VMs)

Best for small VMware environments with a single cluster and simple networking.

```
Region: us-east-1
VPC: 10.0.0.0/16 (65,536 IPs)
  AZ-a:
    Public Subnet:  10.0.1.0/24  (web tier)
    Private Subnet: 10.0.2.0/24  (app tier)
    Data Subnet:    10.0.3.0/24  (database tier)
  AZ-b:
    Public Subnet:  10.0.11.0/24
    Private Subnet: 10.0.12.0/24
    Data Subnet:    10.0.13.0/24
  AZ-c:
    Public Subnet:  10.0.21.0/24
    Private Subnet: 10.0.22.0/24
    Data Subnet:    10.0.23.0/24
```

**When to use**: Proof-of-concept, dev/test environments, small production with < 50 VMs.

### Pattern 2: Multi-VPC (Medium Environments, 50-500 VMs)

Separate VPCs per environment or application tier. Use VPC peering for communication.

```
Production VPC:    10.1.0.0/16
Staging VPC:       10.2.0.0/16
Development VPC:   10.3.0.0/16
Shared Services:   10.4.0.0/16  (DNS, AD, monitoring)

VPC Peering:
  Production  <--> Shared Services
  Staging     <--> Shared Services
  Development <--> Shared Services
```

**When to use**: Multiple VMware clusters, environment isolation needed, moderate complexity.

### Pattern 3: Hub-and-Spoke with Transit Gateway (Large Environments, 500+ VMs)

Central Transit Gateway connects all VPCs and on-premises networks.

```
Transit Gateway (tgw-xxx)
  |
  +-- Hub VPC (Shared Services): 10.0.0.0/16
  |     +-- DNS resolvers (Route 53 Resolver)
  |     +-- Active Directory
  |     +-- Monitoring / logging
  |     +-- NAT Gateways (centralized egress)
  |
  +-- Spoke VPC (Production):    10.1.0.0/16
  +-- Spoke VPC (Staging):       10.2.0.0/16
  +-- Spoke VPC (Development):   10.3.0.0/16
  +-- Spoke VPC (DMZ):           10.4.0.0/16
  |
  +-- VPN / Direct Connect to on-premises VMware environment
```

**When to use**: Enterprise migrations, multiple business units, hybrid connectivity required during cutover, centralized security inspection.

### Choosing the Right Pattern

| Factor | Single VPC | Multi-VPC Peering | Hub-and-Spoke TGW |
|---|---|---|---|
| Number of VMs | < 50 | 50 - 500 | 500+ |
| Environment isolation | Tags/Subnets | VPC boundary | VPC boundary + TGW routes |
| On-prem connectivity | Site-to-Site VPN | VPN per VPC or shared | Centralized via TGW |
| Cost | Lowest | Moderate | Higher (TGW hourly + data) |
| Operational complexity | Low | Medium | Higher (but scalable) |
| Blast radius | Largest | Medium | Smallest per VPC |

---

## 4. Transit Gateway Configuration

### Architecture for VMware Migration

During migration, the Transit Gateway provides connectivity between:
- Migrated workloads in AWS VPCs
- On-premises VMware environment (via VPN or Direct Connect)
- Shared services (DNS, AD, monitoring)

### Transit Gateway Route Tables

Create separate route tables for network segmentation:

```
TGW Route Table: "production-rt"
  Routes:
    10.1.0.0/16 -> Production VPC attachment
    10.0.0.0/16 -> Shared Services VPC attachment
    192.168.0.0/16 -> VPN attachment (on-premises)
    0.0.0.0/0 -> Inspection VPC attachment (optional)

TGW Route Table: "development-rt"
  Routes:
    10.3.0.0/16 -> Development VPC attachment
    10.0.0.0/16 -> Shared Services VPC attachment
    (No route to production - isolated)

TGW Route Table: "on-premises-rt"
  Routes:
    10.0.0.0/8 -> Propagated from all VPC attachments
    (Allows on-prem to reach any migrated VPC)
```

### Transit Gateway Setup Steps

```bash
# 1. Create Transit Gateway
aws ec2 create-transit-gateway \
  --description "Migration TGW" \
  --options "AmazonSideAsn=64512,AutoAcceptSharedAttachments=enable,DefaultRouteTableAssociation=disable,DefaultRouteTablePropagation=disable,DnsSupport=enable,VpnEcmpSupport=enable"

# 2. Create TGW route tables
aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-0123456789abcdef0 \
  --tags Key=Name,Value=production-rt

aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-0123456789abcdef0 \
  --tags Key=Name,Value=shared-services-rt

# 3. Attach VPCs to Transit Gateway
aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id tgw-0123456789abcdef0 \
  --vpc-id vpc-prod123 \
  --subnet-ids subnet-a1 subnet-b1 subnet-c1 \
  --tags Key=Name,Value=production-attachment

# 4. Associate attachments with route tables
aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id tgw-rtb-prod456 \
  --transit-gateway-attachment-id tgw-attach-prod789

# 5. Propagate routes
aws ec2 enable-transit-gateway-route-table-propagation \
  --transit-gateway-route-table-id tgw-rtb-prod456 \
  --transit-gateway-attachment-id tgw-attach-shared789

# 6. Add static routes (e.g., default route to inspection VPC)
aws ec2 create-transit-gateway-route \
  --transit-gateway-route-table-id tgw-rtb-prod456 \
  --destination-cidr-block 0.0.0.0/0 \
  --transit-gateway-attachment-id tgw-attach-inspection789
```

---

## 5. Subnet Planning and CIDR Allocation

### CIDR Planning Principles

1. **Never overlap with on-premises CIDRs**: Document all existing on-premises IP ranges before allocating AWS CIDRs. Overlapping CIDRs prevent VPN/Direct Connect routing.
2. **Size for growth**: Use /16 VPCs even if current needs are smaller. Expanding CIDRs later is possible but adds complexity.
3. **Reserve space**: Allocate only a portion of your overall range initially. Keep blocks reserved for future VPCs.
4. **AWS reserves 5 IPs per subnet**: First four and last IP in every subnet are reserved by AWS (network address, VPC router, DNS, future use, broadcast).
5. **Consistent scheme**: Use a predictable pattern (e.g., second octet = environment, third octet = AZ + tier).

### Example CIDR Allocation Scheme

```
Master Range: 10.0.0.0/8

On-Premises (do NOT use):
  10.100.0.0/16 - VMware management
  10.101.0.0/16 - VMware production VMs
  10.102.0.0/16 - VMware development VMs

AWS Allocation:
  10.0.0.0/16  - Shared Services VPC
  10.1.0.0/16  - Production VPC
  10.2.0.0/16  - Staging VPC
  10.3.0.0/16  - Development VPC
  10.4.0.0/16  - DMZ / Edge VPC
  10.5.0.0/16  - (reserved for future)
  10.6.0.0/16  - (reserved for future)
  ...
  10.10.0.0/16 - DR Region VPC
```

### Subnet Sizing Guidelines

| Tier | Recommended Size | Usable IPs | Use Case |
|---|---|---|---|
| /24 | 256 total, 251 usable | 251 | Standard workload subnets |
| /22 | 1024 total, 1019 usable | 1019 | Large application tiers, EKS node subnets |
| /20 | 4096 total, 4091 usable | 4091 | Very large deployments, container workloads |
| /28 | 16 total, 11 usable | 11 | Minimum size. Firewall endpoints, TGW subnets |

### Subnet Layout Per VPC (Production Example)

```
VPC: 10.1.0.0/16

AZ us-east-1a (10.1.0.0/18):
  10.1.0.0/24   - Public (ALB, NAT GW, bastion)
  10.1.1.0/24   - Private App Tier 1
  10.1.2.0/24   - Private App Tier 2
  10.1.3.0/24   - Private Database
  10.1.4.0/28   - TGW Attachment
  10.1.5.0/28   - Firewall Endpoint

AZ us-east-1b (10.1.64.0/18):
  10.1.64.0/24  - Public
  10.1.65.0/24  - Private App Tier 1
  10.1.66.0/24  - Private App Tier 2
  10.1.67.0/24  - Private Database
  10.1.68.0/28  - TGW Attachment
  10.1.69.0/28  - Firewall Endpoint

AZ us-east-1c (10.1.128.0/18):
  10.1.128.0/24 - Public
  10.1.129.0/24 - Private App Tier 1
  10.1.130.0/24 - Private App Tier 2
  10.1.131.0/24 - Private Database
  10.1.132.0/28 - TGW Attachment
  10.1.133.0/28 - Firewall Endpoint

Reserved (10.1.192.0/18): Future expansion
```

---

## 6. Security Group Design from VMware Port Group Rules

### Mapping Strategy

1. **Identify application communication patterns** from VMware firewall rules (NSX DFW, ESG, or physical firewall).
2. **Group by role**: Create one Security Group per application role (web, app, db, management).
3. **Use Security Group references**: Instead of IP-based rules, reference other Security Groups for intra-VPC traffic. This is more maintainable than IP-based rules and survives IP changes during migration.
4. **Layer with Network ACLs**: Use NACLs for coarse subnet-level controls; use Security Groups for fine-grained instance-level controls.

### Example: 3-Tier Application Migration

**VMware NSX DFW Rules (source)**:
```
Web VMs (VLAN 100) -> App VMs (VLAN 200): TCP 8080, 8443
App VMs (VLAN 200) -> DB VMs (VLAN 300): TCP 3306
Any -> Web VMs (VLAN 100): TCP 80, 443
DB VMs (VLAN 300) -> deny all inbound except App VMs
```

**AWS Security Groups (target)**:

```
sg-web:
  Inbound:
    TCP 80   from 0.0.0.0/0        (HTTP)
    TCP 443  from 0.0.0.0/0        (HTTPS)
    TCP 22   from sg-bastion        (SSH management)
  Outbound:
    TCP 8080 to sg-app              (App tier)
    TCP 8443 to sg-app              (App tier TLS)
    TCP 443  to 0.0.0.0/0          (External APIs)

sg-app:
  Inbound:
    TCP 8080 from sg-web            (From web tier)
    TCP 8443 from sg-web            (From web tier TLS)
    TCP 22   from sg-bastion        (SSH management)
  Outbound:
    TCP 3306 to sg-db               (Database)
    TCP 443  to 0.0.0.0/0          (External APIs)

sg-db:
  Inbound:
    TCP 3306 from sg-app            (MySQL from app tier)
    TCP 22   from sg-bastion        (SSH management)
  Outbound:
    (Restrict to minimum needed)

sg-bastion:
  Inbound:
    TCP 22 from <admin-cidr>/32     (SSH from admin IP)
  Outbound:
    TCP 22 to sg-web, sg-app, sg-db (SSH to all tiers)
```

### Security Group Best Practices

- **Maximum 5 Security Groups per ENI** (default). Request quota increase if needed.
- **Limit rules per SG**: Default 60 inbound + 60 outbound per SG. Keep rules concise.
- **Use prefix lists** for frequently referenced CIDR blocks (e.g., on-premises ranges).
- **Tag consistently**: Name, Environment, Application, MigratedFrom (VMware port group name).
- **Avoid 0.0.0.0/0 in inbound rules** except for public-facing services (ALB, web servers).
- **Log denied traffic**: Enable VPC Flow Logs and filter for REJECT actions.

---

## 7. Network ACL Configuration

Network ACLs provide a stateless firewall at the subnet level. They complement Security Groups.

### Default NACL Strategy for Migration

For most migrations, use NACLs for broad subnet-level controls and Security Groups for instance-level rules.

```
Public Subnet NACL:
  Inbound:
    100  Allow TCP 80    from 0.0.0.0/0      (HTTP)
    110  Allow TCP 443   from 0.0.0.0/0      (HTTPS)
    120  Allow TCP 1024-65535 from 0.0.0.0/0  (Ephemeral return traffic)
    130  Allow TCP 22    from <admin-cidr>     (SSH)
    *    Deny all
  Outbound:
    100  Allow TCP 0-65535 to 0.0.0.0/0       (All TCP out)
    *    Deny all

Private Subnet NACL:
  Inbound:
    100  Allow TCP 0-65535 from 10.0.0.0/8    (All TCP from VPC/on-prem)
    110  Allow TCP 1024-65535 from 0.0.0.0/0  (Return traffic from internet via NAT)
    *    Deny all
  Outbound:
    100  Allow TCP 0-65535 to 0.0.0.0/0       (All TCP out)
    *    Deny all

Database Subnet NACL:
  Inbound:
    100  Allow TCP 3306 from 10.1.1.0/24      (MySQL from app subnet)
    110  Allow TCP 3306 from 10.1.65.0/24     (MySQL from app subnet AZ-b)
    120  Allow TCP 3306 from 10.1.129.0/24    (MySQL from app subnet AZ-c)
    130  Allow TCP 1024-65535 from 10.0.0.0/8 (Ephemeral return)
    *    Deny all
  Outbound:
    100  Allow TCP 1024-65535 to 10.0.0.0/8   (Return traffic)
    *    Deny all
```

### NACL Rules Numbering Convention

- **100-199**: Application traffic rules
- **200-299**: Management traffic rules
- **300-399**: Monitoring and logging traffic
- **900-999**: Explicit deny rules (before the implicit deny)
- Leave gaps of 10 between rules to allow insertion without renumbering.

---

## 8. Route Table Design

### Route Table Types

**Public Route Table** (associated with public subnets):
```
Destination        Target             Notes
10.1.0.0/16        local              VPC local routing
0.0.0.0/0          igw-xxx            Internet Gateway
10.0.0.0/16        tgw-xxx            Shared Services via TGW
10.100.0.0/16      tgw-xxx            On-premises via TGW
```

**Private Route Table** (associated with private/app subnets):
```
Destination        Target             Notes
10.1.0.0/16        local              VPC local routing
0.0.0.0/0          nat-gw-xxx         NAT Gateway (internet via NAT)
10.0.0.0/16        tgw-xxx            Shared Services via TGW
10.100.0.0/16      tgw-xxx            On-premises via TGW
```

**Database Route Table** (associated with database subnets):
```
Destination        Target             Notes
10.1.0.0/16        local              VPC local routing
10.0.0.0/16        tgw-xxx            Shared Services via TGW (for DNS, AD)
(No default route - no internet access)
```

**Transit Gateway Subnet Route Table** (associated with TGW attachment subnets):
```
Destination        Target             Notes
10.1.0.0/16        local              VPC local routing
0.0.0.0/0          nat-gw-xxx         Return traffic via NAT (if centralized egress)
```

### Route Table Best Practices

- **One route table per tier per AZ** for maximum control (public-a, private-a, db-a, etc.).
- **Use the most specific route**: AWS uses longest prefix match. A /24 route takes priority over /16.
- **Avoid asymmetric routing**: Ensure return traffic follows the same path (especially with TGW and NAT Gateways).
- **NAT Gateway per AZ**: Place NAT Gateway in each AZ and point that AZ's private route table to the local NAT Gateway for high availability.

---

## 9. IaC Template Review Workflow

AWS Transform and other migration tools generate IaC templates (CloudFormation, CDK, Terraform) for the target AWS environment. Review these templates for network correctness.

### Review Checklist

**VPC and Subnet Review**:
- [ ] VPC CIDR does not overlap with on-premises or other VPCs
- [ ] Subnets span at least 2 AZs for high availability
- [ ] Subnet sizes accommodate current instance count + 30% growth
- [ ] Public subnets have Internet Gateway route
- [ ] Private subnets have NAT Gateway route
- [ ] Database subnets have no internet route (isolated)
- [ ] DNS hostnames and DNS resolution enabled on VPC

**Security Group Review**:
- [ ] No overly permissive rules (0.0.0.0/0 on non-public ports)
- [ ] Security Groups reference other SGs instead of hardcoded IPs where possible
- [ ] Management access (SSH/RDP) restricted to bastion or Systems Manager
- [ ] Outbound rules are restrictive (not allow-all)
- [ ] Rules match documented VMware firewall policies

**Route Table Review**:
- [ ] Public subnets associated with public route table (IGW route)
- [ ] Private subnets associated with private route table (NAT GW route)
- [ ] TGW routes present for cross-VPC and on-premises connectivity
- [ ] No default route (0.0.0.0/0) on database subnets
- [ ] Route table associations match the correct subnets

**Transit Gateway Review** (if applicable):
- [ ] TGW attachments use dedicated small subnets (/28)
- [ ] TGW route tables configured with correct associations and propagations
- [ ] Appliance mode enabled if using inspection VPC
- [ ] Route tables prevent unintended spoke-to-spoke communication

**Terraform-Specific Checks**:
```hcl
# Verify VPC module usage
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  # Check these values:
  cidr                 = "10.1.0.0/16"         # No overlap?
  azs                  = ["us-east-1a", "us-east-1b", "us-east-1c"]  # Multi-AZ?
  private_subnets      = ["10.1.1.0/24", "10.1.65.0/24", "10.1.129.0/24"]
  public_subnets       = ["10.1.0.0/24", "10.1.64.0/24", "10.1.128.0/24"]
  enable_nat_gateway   = true                   # NAT for private subnets?
  single_nat_gateway   = false                  # One per AZ for HA?
  enable_dns_hostnames = true                   # Required for many services
  enable_dns_support   = true
}
```

**CloudFormation-Specific Checks**:
```yaml
# Verify VPC resource
Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: "10.1.0.0/16"
      EnableDnsHostnames: true   # Must be true
      EnableDnsSupport: true     # Must be true

  # Verify subnet AZ distribution
  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      AvailabilityZone: !Select [0, !GetAZs ""]
      CidrBlock: "10.1.1.0/24"
      MapPublicIpOnLaunch: false  # Must be false for private
```

---

## 10. DNS Cutover Planning (Route 53)

### DNS Migration Strategy

**Phase 1: Set Up Route 53 Hosted Zones**
```bash
# Create private hosted zone associated with VPC
aws route53 create-hosted-zone \
  --name internal.example.com \
  --caller-reference $(date +%s) \
  --vpc VPCRegion=us-east-1,VPCId=vpc-xxx \
  --hosted-zone-config PrivateZone=true

# Create public hosted zone (if migrating public DNS)
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference $(date +%s)
```

**Phase 2: Configure Route 53 Resolver for Hybrid DNS**
```bash
# Create inbound resolver endpoint (on-prem -> AWS DNS)
aws route53resolver create-resolver-endpoint \
  --creator-request-id inbound-$(date +%s) \
  --direction INBOUND \
  --security-group-ids sg-dns123 \
  --ip-addresses SubnetId=subnet-a1,Ip=10.1.4.10 SubnetId=subnet-b1,Ip=10.1.68.10 \
  --name "OnPrem-to-AWS"

# Create outbound resolver endpoint (AWS -> on-prem DNS)
aws route53resolver create-resolver-endpoint \
  --creator-request-id outbound-$(date +%s) \
  --direction OUTBOUND \
  --security-group-ids sg-dns123 \
  --ip-addresses SubnetId=subnet-a1 SubnetId=subnet-b1 \
  --name "AWS-to-OnPrem"

# Create forwarding rule for on-prem domains
aws route53resolver create-resolver-rule \
  --creator-request-id fwd-$(date +%s) \
  --domain-name vmware.internal.example.com \
  --rule-type FORWARD \
  --resolver-endpoint-id rslvr-out-xxx \
  --target-ips Ip=10.100.1.10,Port=53 Ip=10.100.1.11,Port=53 \
  --name "Forward-to-OnPrem-DNS"
```

**Phase 3: Gradual DNS Cutover**
1. Lower TTLs on existing DNS records to 60 seconds (do this 48 hours before cutover).
2. Migrate workloads in waves; update DNS records to point to new AWS IPs.
3. Use Route 53 weighted routing to gradually shift traffic (90/10, then 50/50, then 0/100).
4. After validation, raise TTLs back to normal (300-3600 seconds).
5. Decommission old DNS servers after all records migrated and TTLs expired.

### DNS Record Types to Migrate

| Record Type | VMware/On-Prem | AWS Equivalent |
|---|---|---|
| A records (VM IPs) | Internal DNS server | Route 53 Private Hosted Zone |
| CNAME records | Internal DNS server | Route 53 (or ALB DNS name) |
| SRV records (AD, LDAP) | Active Directory DNS | Route 53 or AWS Managed AD |
| PTR records (reverse DNS) | Internal DNS server | Route 53 reverse zone |
| MX records | Mail server DNS | Route 53 Public Hosted Zone |

---

## 11. VPN and Direct Connect for Hybrid Connectivity

### During Migration: Hybrid Connectivity Architecture

Migration requires connectivity between the on-premises VMware environment and AWS for:
- Data replication (AWS MGN agent traffic)
- Application communication (migrated VMs talking to not-yet-migrated VMs)
- DNS resolution (hybrid DNS)
- Management and monitoring

### Option 1: Site-to-Site VPN (Quick Setup)

```bash
# 1. Create Customer Gateway (your on-prem VPN device)
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip <on-prem-vpn-public-ip> \
  --bgp-asn 65000 \
  --tags Key=Name,Value=OnPrem-CGW

# 2. Create VPN Gateway and attach to TGW (or VPC)
# For TGW-based architecture:
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id cgw-xxx \
  --transit-gateway-id tgw-xxx \
  --options "TunnelOptions=[{PreSharedKey=<key1>},{PreSharedKey=<key2>}]" \
  --tags Key=Name,Value=OnPrem-VPN

# 3. Download VPN configuration for on-prem device
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-xxx \
  --query 'VpnConnections[0].CustomerGatewayConfiguration'
```

**VPN bandwidth**: Each VPN tunnel supports up to 1.25 Gbps. Use ECMP with multiple VPN connections on Transit Gateway for higher throughput.

### Option 2: AWS Direct Connect (Production Migrations)

For production migrations with large data volumes, Direct Connect provides:
- Dedicated bandwidth (1 Gbps, 10 Gbps, or 100 Gbps)
- Consistent latency (no internet path)
- Lower data transfer costs

```bash
# 1. Create Direct Connect Gateway
aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name "Migration-DXGW" \
  --amazon-side-asn 64512

# 2. Associate with Transit Gateway
aws directconnect create-transit-gateway-association \
  --direct-connect-gateway-id dx-gw-xxx \
  --gateway-id tgw-xxx \
  --add-allowed-prefixes-to-direct-connect-gateway cidr=10.0.0.0/8

# 3. Create Private Virtual Interface
aws directconnect create-private-virtual-interface \
  --connection-id dxcon-xxx \
  --new-private-virtual-interface \
    virtualInterfaceName=Migration-VIF,vlan=100,asn=65000,directConnectGatewayId=dx-gw-xxx
```

### Hybrid Connectivity During Migration Phases

| Phase | Connectivity | Purpose |
|---|---|---|
| Pre-migration | VPN (minimal) | MGN agent replication, testing |
| Active migration | Direct Connect + VPN (backup) | High-bandwidth replication, app communication |
| Cutover | Direct Connect + VPN | Full hybrid operation |
| Post-migration | Direct Connect (optional) or remove | Steady-state or full cloud |

---

## 12. Network Validation and Testing

### Pre-Migration Validation

```bash
# 1. Verify VPC configuration
aws ec2 describe-vpcs --vpc-ids vpc-xxx \
  --query 'Vpcs[0].{CIDR:CidrBlock,DNS:EnableDnsHostnames,State:State}'

# 2. Verify subnet configuration
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-xxx \
  --query 'Subnets[*].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,Public:MapPublicIpOnLaunch}' \
  --output table

# 3. Verify route tables
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-xxx \
  --query 'RouteTables[*].{ID:RouteTableId,Routes:Routes[*].{Dest:DestinationCidrBlock,Target:GatewayId||NatGatewayId||TransitGatewayId}}' \
  --output json

# 4. Verify security groups
aws ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-xxx \
  --query 'SecurityGroups[*].{Name:GroupName,ID:GroupId,IngressCount:length(IpPermissions),EgressCount:length(IpPermissionsEgress)}' \
  --output table

# 5. Verify Transit Gateway attachments
aws ec2 describe-transit-gateway-attachments \
  --filters Name=transit-gateway-id,Values=tgw-xxx \
  --query 'TransitGatewayAttachments[*].{ID:TransitGatewayAttachmentId,Type:ResourceType,State:State}' \
  --output table
```

### Post-Migration Network Testing

```bash
# 1. VPC Reachability Analyzer - test path between two resources
aws ec2 create-network-insights-path \
  --source eni-source123 \
  --destination eni-dest456 \
  --protocol TCP \
  --destination-port 3306 \
  --tags Key=Name,Value=app-to-db-path

aws ec2 start-network-insights-analysis \
  --network-insights-path-id nip-xxx

aws ec2 describe-network-insights-analyses \
  --network-insights-analysis-ids nia-xxx \
  --query 'NetworkInsightsAnalyses[0].{Reachable:NetworkPathFound,Explanations:Explanations}'

# 2. Enable VPC Flow Logs for troubleshooting
aws ec2 create-flow-log \
  --resource-type VPC \
  --resource-ids vpc-xxx \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flow-logs/vpc-xxx \
  --deliver-logs-permission-arn arn:aws:iam::xxx:role/flow-logs-role

# 3. Test connectivity from within instances
# SSH to instance and test:
#   ping <target-ip>                   (ICMP)
#   nc -zv <target-ip> <port>          (TCP port check)
#   curl -I http://<target-ip>:8080    (HTTP check)
#   nslookup <hostname>                (DNS resolution)
#   traceroute <target-ip>             (Path analysis)

# 4. Verify DNS resolution
aws route53resolver list-resolver-endpoints \
  --query 'ResolverEndpoints[*].{Name:Name,Direction:Direction,Status:Status}' \
  --output table

# 5. Check VPN tunnel status
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-xxx \
  --query 'VpnConnections[0].VgwTelemetry[*].{Tunnel:OutsideIpAddress,Status:Status,StatusMessage:StatusMessage}' \
  --output table
```

### Network Validation Checklist

- [ ] All subnets can reach their intended targets (use Reachability Analyzer)
- [ ] Web tier instances can be reached from the internet (if public-facing)
- [ ] App tier instances can reach database tier on correct ports
- [ ] Database tier has no unintended internet access
- [ ] On-premises systems can reach migrated workloads via VPN/DX
- [ ] DNS resolution works for both AWS and on-premises hostnames
- [ ] VPC Flow Logs are enabled and capturing traffic
- [ ] NAT Gateway is functional (private instances can reach internet)
- [ ] Transit Gateway routes are correct and traffic flows between VPCs
- [ ] Load balancer health checks pass for migrated applications

---

## 13. Key CLI Commands Reference

### VPC Operations

```bash
# Create VPC
aws ec2 create-vpc --cidr-block 10.1.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=Production}]'

# Create subnet
aws ec2 create-subnet --vpc-id vpc-xxx --cidr-block 10.1.1.0/24 --availability-zone us-east-1a

# Create Internet Gateway
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id igw-xxx --vpc-id vpc-xxx

# Create NAT Gateway
aws ec2 allocate-address --domain vpc
aws ec2 create-nat-gateway --subnet-id subnet-public-xxx --allocation-id eipalloc-xxx

# Create route table and routes
aws ec2 create-route-table --vpc-id vpc-xxx
aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --gateway-id igw-xxx
aws ec2 associate-route-table --route-table-id rtb-xxx --subnet-id subnet-xxx
```

### Security Group Operations

```bash
# Create security group
aws ec2 create-security-group --group-name web-sg --description "Web tier SG" --vpc-id vpc-xxx

# Add inbound rules
aws ec2 authorize-security-group-ingress --group-id sg-xxx \
  --ip-permissions '[{"IpProtocol":"tcp","FromPort":443,"ToPort":443,"IpRanges":[{"CidrIp":"0.0.0.0/0","Description":"HTTPS"}]}]'

# Add rule referencing another security group
aws ec2 authorize-security-group-ingress --group-id sg-app \
  --ip-permissions '[{"IpProtocol":"tcp","FromPort":8080,"ToPort":8080,"UserIdGroupPairs":[{"GroupId":"sg-web","Description":"From web tier"}]}]'

# Describe security group rules
aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-xxx --output table
```

### Transit Gateway Operations

```bash
# Describe TGW route tables
aws ec2 describe-transit-gateway-route-tables --filters Name=transit-gateway-id,Values=tgw-xxx

# Search TGW routes
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-xxx \
  --filters Name=type,Values=static,propagated

# Get TGW attachment details
aws ec2 describe-transit-gateway-vpc-attachments --filters Name=transit-gateway-id,Values=tgw-xxx
```

---

## 14. Troubleshooting

### Connectivity Failures

**Symptom**: Instance cannot reach another instance in the same VPC.

```
Checklist:
1. Security Group inbound rules on destination allow traffic from source
2. Security Group outbound rules on source allow traffic to destination
3. Network ACL on both subnets allows the traffic (both directions - stateless!)
4. Route table has local route for VPC CIDR (auto-created, should not be deleted)
5. Instance has correct subnet placement
6. ENI has correct Security Group attachment
```

**Symptom**: Instance cannot reach the internet.

```
Checklist:
1. Instance is in a private subnet with NAT Gateway route?
   - Check route table: 0.0.0.0/0 -> nat-gw-xxx
   - Check NAT Gateway status: aws ec2 describe-nat-gateways
   - Check NAT Gateway is in a public subnet with IGW route
2. Instance is in a public subnet?
   - Check route table: 0.0.0.0/0 -> igw-xxx
   - Check instance has public IP or Elastic IP
   - Check MapPublicIpOnLaunch on subnet
3. Security Group outbound allows the traffic (TCP 443 to 0.0.0.0/0)
4. Network ACL outbound allows the traffic AND inbound allows ephemeral return ports
```

**Symptom**: On-premises cannot reach AWS instances (VPN/DX).

```
Checklist:
1. VPN tunnel status: aws ec2 describe-vpn-connections
   - Both tunnels should be UP
   - Check BGP session status
2. Transit Gateway route table has route to on-premises CIDR
3. VPC route table has route to on-premises CIDR via TGW
4. Security Groups allow traffic from on-premises CIDR
5. Network ACLs allow traffic from on-premises CIDR
6. On-premises firewall allows traffic to AWS CIDR
7. On-premises routing table has route to AWS CIDR via VPN tunnel
8. Check for overlapping CIDRs between AWS and on-premises
```

### Routing Issues

**Symptom**: Asymmetric routing with Transit Gateway.

```
Cause: Traffic enters via one path but returns via another.
Fix:
1. Enable Appliance Mode on TGW VPC attachment (if using inspection VPC)
2. Ensure NAT Gateway and TGW attachment are in the same AZ
3. Use per-AZ route tables pointing to local-AZ NAT Gateway
```

**Symptom**: Traffic not flowing between TGW-connected VPCs.

```
Checklist:
1. TGW route table associations: Is each attachment associated with the correct RT?
2. TGW route table propagations: Are routes propagated from the target VPC?
3. VPC subnet route tables: Do they have routes pointing to TGW for the target CIDR?
4. TGW attachment subnets: Are they in the correct AZs?
5. Security Groups: Do they allow traffic from the source VPC CIDR?
```

### Security Group Conflicts

**Symptom**: Application works on-premises but fails in AWS.

```
Diagnostic steps:
1. Compare VMware firewall rules with AWS Security Group rules
2. Check for ports that were implicitly allowed on-premises but need explicit SG rules
3. Look for UDP traffic (common oversight - DNS UDP 53, NTP UDP 123)
4. Check for ICMP rules (ping) - must be explicitly allowed in SG
5. Verify ephemeral port ranges if using Network ACLs
6. Enable VPC Flow Logs and look for REJECT entries:
   aws logs filter-log-events \
     --log-group-name /aws/vpc/flow-logs/vpc-xxx \
     --filter-pattern "REJECT"
```

**Symptom**: Security Group rule limit reached.

```
Fix:
1. Consolidate rules using CIDR aggregation (e.g., replace multiple /32s with a /24)
2. Use prefix lists for common CIDR sets
3. Use Security Group references instead of individual IPs
4. Request quota increase: aws service-quotas request-service-quota-increase \
     --service-code vpc \
     --quota-code L-0EA8095F \
     --desired-value 120
```
