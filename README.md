# AWS Three-Tier Architecture Using Terraform

## Project Overview

This project demonstrates the implementation of a scalable and secure three-tier architecture on AWS using Terraform (Infrastructure as Code).

The infrastructure is divided into three layers:

- **Presentation Tier:** Public EC2 instances hosting the frontend application.
- **Application Tier:** Private EC2 instances hosting the backend application.
- **Database Tier:** Amazon RDS MySQL deployed in private subnets.

Terraform is used to automate AWS infrastructure provisioning and management.

## Architecture Diagram
architecture.png

## Network Configuration

**Region:** us-west-1

**VPC CIDR:** `10.0.0.0/16`

Subnet - CIDR 

| Public Subnet 1 - 10.0.1.0/24 |
| Public Subnet 2 - 10.0.2.0/24 |
| Private App Subnet 1 - 10.0.3.0/24 |
| Private App Subnet 2 - 10.0.4.0/24 |
| Private DB Subnet 1 - 10.0.5.0/24 |
| Private DB Subnet 2 - 10.0.6.0/24 |

The six subnets are distributed across two Availability Zones.

## Architecture Workflow

1. Users access the application through the Public Application Load Balancer.
2. The public load balancer distributes traffic to frontend EC2 instances.
3. Frontend instances communicate with the Internal Application Load Balancer.
4. The internal load balancer distributes requests to private backend EC2 instances.
5. Backend instances communicate with Amazon RDS MySQL on port 3306.
6. The NAT Gateway provides outbound internet connectivity to private resources.

## Auto Scaling Configuration

| Setting | Public ASG | Private ASG |
| Minimum capacity | 2 | 2 |
| Desired capacity | 2 | 2 |
| Maximum capacity | 4 | 4 |

Both Auto Scaling Groups use EC2 Launch Templates and span two Availability Zones.

## Terraform Project Structure

3-tier-architecture/
│
├── provider.tf
├── variables.tf
├── vpc.tf
├── subnets.tf
├── internet-gateway.tf
├── nat-gateway.tf
├── route-tables.tf
├── security-groups.tf
├── load-balancers.tf
├── ec2.tf
├── autoscaling.tf
├── rds.tf
├── output.tf
├── README.md
└── architecture.png

## Terraform Commands

Initialize Terraform:
terraform init
Format Terraform files:
terraform fmt
Validate configuration:
terraform validate
Review the execution plan:
terraform plan
Deploy infrastructure:
terraform apply
View outputs:
terraform output


## Security Implementation

- Public and private subnet separation.
- Private EC2 instances without public IP addresses.
- RDS database deployed privately.
- Security groups restrict communication between tiers.
- Database port 3306 is accessible from the private application security group.
- SSH is not exposed to the public internet.

## Key Learning Outcomes

- Practical AWS VPC networking.
- Terraform Infrastructure as Code.
- EC2 Launch Templates and Auto Scaling Groups.
- Public and Internal Application Load Balancers.
- NAT Gateway and route table configuration.
- Security group configuration.
- Amazon RDS MySQL integration.

## Author

**DevOps & AWS Cloud Learning Project**

Technologies: AWS | Terraform | Linux | Ubuntu | Apache2 | MySQL


