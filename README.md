# AWS Three-Tier Web Application Architecture

## Project Overview

This project demonstrates the design and configuration of a secure Three-Tier Web Application Architecture using Amazon Web Services (AWS).

The infrastructure is divided into three layers:

- Web Tier – Public Subnets
- Application Tier – Private Subnets
- Database Tier – Private Subnets

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Amazon EC2
- Amazon Aurora MySQL
- AWS IAM
- AWS Systems Manager (SSM)

## Network Configuration

| Configuration | Details |
|---|---|
| VPC Name | ThreeTier-VPC |
| CIDR Block | 10.0.0.0/16 |
| AWS Region | us-east-1 |
| Availability Zones | us-east-1a, us-east-1b |
| Total Subnets | 6 |

## Subnet Architecture

| Tier | Subnet Type | Count |
|---|---|---|
| Web | Public | 2 |
| Application | Private | 2 |
| Database | Private | 2 |

## Security Configuration

### Web Tier
- HTTP – Port 80
- HTTPS – Port 443

### Application Tier
- Custom TCP – Port 4000
- Source: Web Tier Security Group

### Database Tier
- MySQL – Port 3306
- Source: Application Tier Security Group

## Private EC2 Access Using SSM

An Application EC2 instance was deployed in a private subnet without a public IP address.

AWS Systems Manager Session Manager was configured using an IAM Role with the AmazonSSMManagedInstanceCore policy.

This provides secure server access without exposing SSH port 22 to the Internet.

## Key Learnings

- AWS VPC Networking
- Public and Private Subnets
- Route Table Configuration
- Internet Gateway and NAT Gateway
- Security Groups
- Aurora MySQL
- IAM Roles
- AWS Systems Manager

## Project Status

VPC, networking, security configuration, database setup, and private EC2 Session Manager access were configured.

## Author

Sanjay Deshmukh

GitHub: [Msd1995](https://github.com/Msd1995)


## Project Screenshots

### VPC
![VPC](Screenshots/vpc.png)

### Subnets
![Subnets](Screenshots/subnets.png)

### Route Tables
![Route Tables](Screenshots/route-tables.png)

### Internet Gateway
![Internet Gateway](Screenshots/internet-gateway.png)

### NAT Gateway
![NAT Gateway](Screenshots/nat-gateway.png)

### Security Groups
![Web Security Groups](Screenshots/Web%20security-groups.png)

![App Security Groups](Screenshots/App%20security-groups.png)

### EC2 Instance
![EC2](Screenshots/ec2-instance.png)

### Aurora Database
![Aurora](Screenshots/aurora-database.png)

### SSM Session Manager
![SSM](Screenshots/ssm-session-manager.png)
