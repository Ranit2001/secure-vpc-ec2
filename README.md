# Secure VPC Setup with EC2 Instances

## Project Overview

Designed and configured a secure AWS VPC using the **AWS Management Console**, with public and private subnets, routing, network security, EC2 instances, IAM roles, and SSH-based access.

The project demonstrates how public-facing and private resources can be separated and securely connected within an AWS VPC.

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Network ACLs (NACLs)
- Security Groups
- Amazon EC2
- IAM Roles and Policies
- EC2 Key Pairs

## Architecture

```text
                         Internet
                            |
                    Internet Gateway
                            |
                    +-------+-------+
                    |               |
              Public Subnet     Private Subnet
                    |               |
              Public EC2       Private EC2
                    |               |
                    +------ VPC ----+
                            |
                       NAT Gateway
                            |
                  Outbound Internet Access
```

## Implementation Steps

### 1. Create the VPC

- Open the **AWS Management Console**.
- Navigate to **VPC**.
- Create a new VPC with a custom IPv4 CIDR block.
- Example:

```text
VPC CIDR: 10.0.0.0/16
```

### 2. Create Public and Private Subnets

Create two subnets inside the VPC:

```text
Public Subnet
CIDR: 10.0.1.0/24

Private Subnet
CIDR: 10.0.2.0/24
```

Place the subnets in the required Availability Zone(s).

Enable **Auto-assign public IPv4 address** for the public subnet when required.

### 3. Create an Internet Gateway

- Create an Internet Gateway.
- Attach it to the VPC.
- The Internet Gateway provides internet connectivity for resources in the public subnet.

### 4. Configure the Public Route Table

Create a route table for the public subnet.

Add:

```text
Destination: 0.0.0.0/0
Target: Internet Gateway
```

Associate the route table with the public subnet.

This makes the subnet a **public subnet**.

### 5. Create the NAT Gateway

- Create a NAT Gateway inside the public subnet.
- Allocate an Elastic IP address.
- Use the NAT Gateway to provide outbound internet access to resources in the private subnet.

> NAT Gateway can incur AWS charges, so it should be deleted after completing the lab if it is no longer required.

### 6. Configure the Private Route Table

Create a route table for the private subnet.

Add:

```text
Destination: 0.0.0.0/0
Target: NAT Gateway
```

Associate the route table with the private subnet.

The private EC2 instance can now initiate outbound internet connections without having a public IP address.

### 7. Configure Network ACLs

Create/configure NACLs for the public and private subnets.

Configure inbound and outbound rules according to the required traffic.

NACLs operate at the **subnet level** and are **stateless**, meaning inbound and outbound traffic must be explicitly allowed.

### 8. Configure Security Groups

Create separate Security Groups for the EC2 instances.

For the public EC2 instance, allow only the required ports, for example:

```text
SSH  - TCP 22
HTTP - TCP 80
```

SSH access should ideally be restricted to the administrator's IP address rather than:

```text
0.0.0.0/0
```

For the private EC2 instance, allow required traffic only from trusted resources, such as the public EC2 instance or other internal resources.

Security Groups are **instance-level** and **stateful**.

### 9. Create an EC2 Key Pair

- Navigate to **EC2 → Key Pairs**.
- Create a key pair.
- Download and securely store the private key.

The private key should **never be uploaded to GitHub**.

### 10. Launch the Public EC2 Instance

Launch an EC2 instance with:

- The created VPC
- Public subnet
- Public EC2 Security Group
- EC2 key pair
- Public IPv4 address enabled

This instance can be accessed from the internet through the Internet Gateway.

### 11. Launch the Private EC2 Instance

Launch another EC2 instance with:

- The same VPC
- Private subnet
- Private EC2 Security Group
- The required IAM role
- No public IP address

The private instance is isolated from direct internet access.

### 12. Configure IAM Role

Create an IAM role for EC2 and attach only the permissions required by the project.

Attach the IAM role to the EC2 instance through an **IAM instance profile**.

Avoid using AWS access keys directly on EC2 instances when an IAM role can be used instead.

### 13. Test SSH Access

SSH into the public EC2 instance using the downloaded private key.

Example:

```bash
ssh -i <private-key.pem> ec2-user@<public-ip>
```

From the public EC2 instance, test connectivity to the private EC2 instance using its private IP.

```bash
ssh ec2-user@<private-ip>
```

The exact username depends on the operating system/AMI used.

### 14. Validate Network Connectivity

Verify:

- Public EC2 can access the internet.
- Private EC2 has no direct public internet access.
- Private EC2 can reach the internet through the NAT Gateway when configured.
- Public EC2 can communicate with the private EC2 when permitted by Security Groups and NACLs.
- Security Groups allow only the required ports.
- NACL rules permit the expected traffic.
- Route tables point traffic to the correct gateways.

## Key Concepts Learned

- VPC and CIDR planning
- Public vs Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Network ACLs vs Security Groups
- EC2 networking
- IAM Roles and Policies
- SSH Key Pair authentication
- Private resource isolation
- AWS network routing and security

## Project Outcome

Successfully designed and configured a secure AWS network architecture separating public and private resources, with controlled routing, instance-level and subnet-level security, IAM-based permissions, and SSH-based administrative access.

