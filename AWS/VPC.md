# AWS VPC Commands – Complete Command Collection

## 1. VPC Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-vpcs` | List all VPCs |
| 2 | `aws ec2 create-vpc --cidr-block 10.0.0.0/16` | Create VPC |
| 3 | `aws ec2 describe-vpcs --vpc-ids vpc-123456` | Get specific VPC details |
| 4 | `aws ec2 delete-vpc --vpc-id vpc-123456` | Delete VPC |
| 5 | `aws ec2 describe-vpc-attribute --vpc-id vpc-123456 --attribute enableDnsSupport` | Check DNS support |
| 6 | `aws ec2 describe-vpc-attribute --vpc-id vpc-123456 --attribute enableDnsHostnames` | Check DNS hostnames |

**Practical Example:**

Command:

```bash
aws ec2 describe-vpcs --output table
```

**Purpose:** Display all VPCs in table format.

**Expected Output:** VPC ID, CIDR block, state and default VPC information.

**Practical Use:** Check existing VPCs before deploying infrastructure.

---

## 2. Subnet Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-subnets` | List all subnets |
| 2 | `aws ec2 create-subnet --vpc-id vpc-123456 --cidr-block 10.0.1.0/24 --availability-zone ap-south-1a` | Create subnet |
| 3 | `aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-123456` | List VPC subnets |
| 4 | `aws ec2 describe-subnets --subnet-ids subnet-123456` | Get subnet details |
| 5 | `aws ec2 delete-subnet --subnet-id subnet-123456` | Delete subnet |
| 6 | `aws ec2 modify-subnet-attribute --subnet-id subnet-123456 --map-public-ip-on-launch` | Enable public IP assignment |

**Practical Example:**

Command:

```bash
aws ec2 describe-subnets \
--query 'Subnets[*].[SubnetId,VpcId,CidrBlock,AvailabilityZone]' \
--output table
```

**Purpose:** Display subnet ID, VPC ID, CIDR and availability zone.

**Expected Output:** Subnet details in table format.

**Practical Use:** Verify public and private subnet configurations.

---

## 3. Internet Gateway (IGW) Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-internet-gateways` | List IGWs |
| 2 | `aws ec2 create-internet-gateway` | Create IGW |
| 3 | `aws ec2 attach-internet-gateway --internet-gateway-id igw-123456 --vpc-id vpc-123456` | Attach IGW to VPC |
| 4 | `aws ec2 detach-internet-gateway --internet-gateway-id igw-123456 --vpc-id vpc-123456` | Detach IGW |
| 5 | `aws ec2 delete-internet-gateway --internet-gateway-id igw-123456` | Delete IGW |

**Practical Example:**

```bash
aws ec2 describe-internet-gateways --output table
```

**Purpose:** Display all Internet Gateways.

**Expected Output:** Internet Gateway IDs and attachment information.

**Practical Use:** Verify whether an Internet Gateway is attached to the correct VPC.

---

## 4. Route Table Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-route-tables` | List route tables |
| 2 | `aws ec2 create-route-table --vpc-id vpc-123456` | Create route table |
| 3 | `aws ec2 describe-route-tables --route-table-ids rtb-123456` | Get route table details |
| 4 | `aws ec2 associate-route-table --route-table-id rtb-123456 --subnet-id subnet-123456` | Associate subnet |
| 5 | `aws ec2 disassociate-route-table --association-id rtbassoc-123456` | Disassociate subnet |
| 6 | `aws ec2 create-route --route-table-id rtb-123456 --destination-cidr-block 0.0.0.0/0 --gateway-id igw-123456` | Create Internet route |
| 7 | `aws ec2 delete-route --route-table-id rtb-123456 --destination-cidr-block 0.0.0.0/0` | Delete route |
| 8 | `aws ec2 delete-route-table --route-table-id rtb-123456` | Delete route table |

**Practical Example:**

```bash
aws ec2 describe-route-tables \
--query 'RouteTables[*].[RouteTableId,VpcId]' \
--output table
```

**Purpose:** Display route table IDs and associated VPC IDs.

**Expected Output:** Route table information.

**Practical Use:** Troubleshoot routing issues between public and private subnets.

---

## 5. NAT Gateway Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-nat-gateways` | List NAT Gateways |
| 2 | `aws ec2 create-nat-gateway --subnet-id subnet-123456 --allocation-id eipalloc-123456` | Create NAT Gateway |
| 3 | `aws ec2 describe-nat-gateways --nat-gateway-ids nat-123456` | Get NAT details |
| 4 | `aws ec2 delete-nat-gateway --nat-gateway-id nat-123456` | Delete NAT Gateway |

**Practical Example:**

```bash
aws ec2 describe-nat-gateways \
--query 'NatGateways[*].[NatGatewayId,State,VpcId,SubnetId]' \
--output table
```

**Purpose:** Display NAT Gateway ID, state, VPC and subnet.

**Expected Output:** NAT Gateway details in table format.

**Practical Use:** Verify NAT Gateway status when private EC2 instances cannot access the internet.

---

## 6. Security Group Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-security-groups` | List security groups |
| 2 | `aws ec2 create-security-group --group-name WebSG --description "Web Security Group" --vpc-id vpc-123456` | Create security group |
| 3 | `aws ec2 authorize-security-group-ingress --group-id sg-123456 --protocol tcp --port 80 --cidr 0.0.0.0/0` | Allow inbound HTTP |
| 4 | `aws ec2 authorize-security-group-ingress --group-id sg-123456 --protocol tcp --port 22 --cidr YOUR_PUBLIC_IP/32` | Allow SSH from your IP |
| 5 | `aws ec2 describe-security-groups --group-ids sg-123456` | Get SG details |
| 6 | `aws ec2 revoke-security-group-ingress --group-id sg-123456 --protocol tcp --port 80 --cidr 0.0.0.0/0` | Remove inbound rule |
| 7 | `aws ec2 delete-security-group --group-id sg-123456` | Delete security group |

**Practical Example:**

```bash
aws ec2 describe-security-groups --output table
```

**Purpose:** Display available security groups.

**Expected Output:** Security group IDs, names and descriptions.

**Practical Use:** Check inbound and outbound rules during EC2 connectivity troubleshooting.

---

## 7. Network ACL Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-network-acls` | List NACLs |
| 2 | `aws ec2 create-network-acl --vpc-id vpc-123456` | Create NACL |
| 3 | `aws ec2 describe-network-acls --network-acl-ids acl-123456` | Get NACL details |
| 4 | `aws ec2 create-network-acl-entry --network-acl-id acl-123456 --rule-number 100 --protocol 6 --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action allow --egress false` | Add inbound HTTP rule |
| 5 | `aws ec2 delete-network-acl-entry --network-acl-id acl-123456 --rule-number 100 --egress false` | Delete NACL rule |
| 6 | `aws ec2 delete-network-acl --network-acl-id acl-123456` | Delete NACL |

**Practical Example:**

```bash
aws ec2 describe-network-acls --output table
```

**Purpose:** Display Network ACL configurations.

**Expected Output:** NACL IDs, associated subnets and rule information.

**Practical Use:** Control inbound and outbound traffic at subnet level.

---

## 8. VPC Endpoint Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-vpc-endpoints` | List VPC endpoints |
| 2 | `aws ec2 create-vpc-endpoint --vpc-id vpc-123456 --service-name com.amazonaws.ap-south-1.s3 --route-table-ids rtb-123456` | Create S3 Gateway Endpoint |
| 3 | `aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-123456` | Get endpoint details |
| 4 | `aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-123456` | Delete endpoint |

**Practical Example:**

```bash
aws ec2 describe-vpc-endpoints --output table
```

**Purpose:** Display all VPC endpoints.

**Expected Output:** Endpoint ID, service name, endpoint type and state.

**Practical Use:** Verify private connectivity to AWS services.

---

## 9. VPC Flow Logs Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-flow-logs` | List flow logs |
| 2 | `aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-123456 --traffic-type ALL --log-destination-type cloud-watch-logs --log-group-name VPCFlowLogs --deliver-logs-permission-arn arn:aws:iam::123456789012:role/FlowLogsRole` | Create VPC Flow Logs |
| 3 | `aws ec2 delete-flow-logs --flow-log-ids fl-123456` | Delete flow logs |

**Practical Example:**

```bash
aws ec2 describe-flow-logs --output table
```

**Purpose:** Display configured VPC Flow Logs.

**Expected Output:** Flow log IDs, resource IDs and delivery status.

**Practical Use:** Monitor network traffic and troubleshoot rejected or accepted network connections.

---

# 10. VPC Troubleshooting Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `aws ec2 describe-vpcs` | Verify VPC |
| 2 | `aws ec2 describe-subnets` | Verify subnets |
| 3 | `aws ec2 describe-route-tables` | Check routing |
| 4 | `aws ec2 describe-security-groups` | Check firewall rules |
| 5 | `aws ec2 describe-network-acls` | Check NACL rules |
| 6 | `aws ec2 describe-nat-gateways` | Check NAT status |
| 7 | `aws ec2 describe-internet-gateways` | Check IGW attachment |
| 8 | `aws ec2 describe-vpc-endpoints` | Check endpoints |
| 9 | `aws ec2 describe-flow-logs` | Check flow logs |

# 11. VPC Quick Revision Chart

| AWS Component | Command | Use |
|---|---|---|
| VPC | `describe-vpcs` | Check VPC |
| Subnet | `describe-subnets` | Check subnet |
| IGW | `describe-internet-gateways` | Check Internet Gateway |
| Route Table | `describe-route-tables` | Check routes |
| NAT Gateway | `describe-nat-gateways` | Check NAT |
| Security Group | `describe-security-groups` | Check firewall |
| NACL | `describe-network-acls` | Check network ACL |
| VPC Endpoint | `describe-vpc-endpoints` | Check endpoints |
| Flow Logs | `describe-flow-logs` | Check network logs |



