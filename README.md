# AWS-VPC-Architecture-Bastion-Host-Private-EC2-NAT-Gateway
This project demonstrates a secure AWS VPC architecture using public and private subnets, a bastion host for controlled SSH access, and a NAT Gateway for outbound internet access from private resources.  The goal was to understand VPC networking, security groups, route tables, and secure access patterns in AWS.

<img width="569" height="445" alt="AWS VPC Architecture" src="https://github.com/user-attachments/assets/861e36ba-97cc-47f2-9f38-49d615189e0c" />

## Architecture Breakdown

- VPC with public and private subnets across availability zones
- Internet Gateway enables public internet access for the VPC
- Bastion Host deployed in the public subnet for secure SSH access
- Private EC2 instance with no direct internet exposure
- NAT Gateway in the public subnet provides outbound internet access for private instances
- Security Groups control inbound and outbound traffic between resources

- ## Traffic Flow

1. User connects to Bastion Host via SSH using its public IP through the Internet Gateway
2. Bastion Host acts as the secure entry point into the VPC
3. Bastion connects to the Private EC2 instance via SSH using internal IP
4. Private EC2 uses NAT Gateway for outbound internet traffic (updates, package installs)

## Security Design

- Bastion Host allows SSH access only from my IP address
- Private EC2 allows SSH access only from the Bastion Host security group
- Private EC2 has no public IP and cannot be accessed directly from the internet
- Security Groups enforce least-privilege access between components

- ## Key AWS Concepts Used

- VPC (Virtual Private Cloud)
- Subnets (Public and Private)
- Internet Gateway
- NAT Gateway with Elastic IP
- Security Groups
- Route Tables
- EC2 Instances

## What I Learned

- How VPC networking and routing works in AWS
- Difference between public and private subnets
- How bastion hosts provide controlled access to private infrastructure
- How NAT Gateway enables secure outbound internet access
- Importance of security groups in enforcing least-privilege access
- How route tables determine traffic flow within a VPC

## Improvements / Next Steps

- Replace Bastion Host with AWS Systems Manager (SSM Session Manager)
- Add a multi-tier architecture with a database layer
- Implement monitoring using CloudWatch

