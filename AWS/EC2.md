# AWS EC2 Commands

## 1. List EC2 Instances

This command is used to list all EC2 instances in the AWS account.

```bash
aws ec2 describe-instances
```

Example: Display EC2 instance ID, state, and instance type in table format.

```bash
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType]' --output table
```

Practical Use: Used to check EC2 instances during infrastructure monitoring and troubleshooting.

Interview Question: How do you list all EC2 instances using AWS CLI?

Answer: I use the describe-instances command to list EC2 instances and check their details.

---

## 2. Start EC2 Instance

This command is used to start a stopped EC2 instance.

```bash
aws ec2 start-instances --instance-ids i-123456
```

Practical Use: Used to start development and testing servers when required.

Interview Question: How do you start an EC2 instance?

Answer: I use the start-instances command with the instance ID.

---

## 3. Stop EC2 Instance

This command is used to stop a running EC2 instance.

```bash
aws ec2 stop-instances --instance-ids i-123456
```

Practical Use: Used to stop unused EC2 instances and reduce AWS costs.

Interview Question: How do you stop an EC2 instance?

Answer: I use the stop-instances command with the instance ID.

---

## 4. Reboot EC2 Instance

This command is used to restart a running EC2 instance.

```bash
aws ec2 reboot-instances --instance-ids i-123456
```

Practical Use: Used when troubleshooting operating system or application issues.

Interview Question: What is the difference between stop and reboot?

Answer: Stop shuts down the instance, while reboot restarts the instance.

---

## 5. Check EC2 Instance Status

This command is used to check EC2 instance health.

```bash
aws ec2 describe-instance-status --include-all-instances
```

Practical Use: Used to troubleshoot EC2 health issues.

Interview Question: How do you check EC2 instance health?

Answer: I use describe-instance-status to check system and instance status checks.

---

## 6. List Available AMIs

This command is used to list Amazon Machine Images.

```bash
aws ec2 describe-images --owners self
```

Practical Use: Used to find AMIs when launching new EC2 instances.

Interview Question: What is an AMI?

Answer: AMI stands for Amazon Machine Image. It is a template used to launch EC2 instances.

---

## 7. List Security Groups

This command is used to list security groups in AWS.

```bash
aws ec2 describe-security-groups
```

Practical Use: Used to check security groups during network troubleshooting.

Interview Question: What is a Security Group?

Answer: A Security Group acts as a virtual firewall that controls inbound and outbound traffic.

---

## 8. List Key Pairs

This command is used to list EC2 key pairs.

```bash
aws ec2 describe-key-pairs
```

Practical Use: Used to identify available key pairs for SSH access.

Interview Question: Why do we use key pairs in EC2?

Answer: Key pairs are used for secure SSH authentication to EC2 instances.

---

## 9. List EBS Volumes

This command is used to list EBS storage volumes.

```bash
aws ec2 describe-volumes
```

Practical Use: Used to monitor storage volumes attached to EC2 instances.

Interview Question: What is EBS?

Answer: EBS stands for Elastic Block Store. It provides persistent block storage for EC2 instances.

---

## 10. List AWS Regions

This command is used to list available AWS regions.

```bash
aws ec2 describe-regions
```

Practical Use: Used when deploying infrastructure in different geographical locations.

Interview Question: What is an AWS Region?

Answer: An AWS Region is a geographical location where AWS provides cloud services.

---

## Important EC2 Commands for Interview Revision

| Command | Purpose |
|---|---|
| describe-instances | List EC2 instances |
| start-instances | Start EC2 |
| stop-instances | Stop EC2 |
| reboot-instances | Restart EC2 |
| describe-instance-status | Check instance health |
| describe-images | List AMIs |
| describe-security-groups | List security groups |
| describe-key-pairs | List key pairs |
| describe-volumes | List EBS volumes |
| describe-regions | List AWS regions |
