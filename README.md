# Multi-AZ Web Infrastructure on AWS

Production-style Terraform deployment of a web server infrastructure across multiple AWS availability zones, featuring RHEL 8 instances running Apache httpd.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  AWS Region (us-east-2)                                  │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  VPC (10.0.0.0/16)                                  │ │
│  │                                                     │ │
│  │  ┌─────────────────────┐  ┌──────────────────────┐  │ │
│  │  │  Public Subnet 1    │  │  Public Subnet 2     │  │ │
│  │  │  10.0.1.0/24        │  │  10.0.2.0/24         │  │ │
│  │  │  (us-east-2a)       │  │  (us-east-2b)        │  │ │
│  │  │                     │  │                      │  │ │
│  │  │  ┌───────────────┐  │  │                      │  │ │
│  │  │  │ RHEL 8 (x2)   │  │  │                      │  │ │
│  │  │  │ Apache httpd   │  │  │                      │  │ │
│  │  │  └───────────────┘  │  │                      │  │ │
│  │  └─────────────────────┘  └──────────────────────┘  │ │
│  │              ▲                      ▲                │ │
│  │              SSH(22) + HTTP(80)                      │ │
│  │                        │                             │ │
│  │                Internet Gateway                      │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

## Features
- **Multi-AZ design** — Two public subnets across `us-east-2a` and `us-east-2b` for availability
- **RHEL 8 instances** — Dynamic AMI lookup for Red Hat Enterprise Linux 8
- **Apache httpd** — Installed and enabled via user data bootstrap script
- **Split Terraform files** — Organized by resource type for clarity
- **Security group** — SSH (22) and HTTP (80) ingress with full egress

## Project Structure
```
terraform-multi-az-web-infra/
├── project1_vpc_ec2_sg/
│   ├── main.tf               # Provider, VPC, Internet Gateway
│   ├── subnets.tf            # 2x public subnets, route table, associations
│   ├── security_groups.tf    # SG: SSH + HTTP ingress
│   └── ec2.tf                # 2x RHEL 8 EC2 instances with Apache
├── .gitignore
├── README.md
└── LICENSE
```

## Quick Start

```bash
# Clone
git clone https://github.com/Metsam237/terraform-multi-az-web-infra.git
cd terraform-multi-az-web-infra/project1_vpc_ec2_sg

# Configure AWS
aws configure

# Deploy
terraform init
terraform apply -auto-approve

# Clean up
terraform destroy -auto-approve
```

## What I Learned
- Multi-AZ subnet design for production readiness
- Splitting Terraform code by resource type (networking, compute, security)
- Working with RHEL AMIs and user data scripts
- Managing Terraform state for real deployed infrastructure

## Built With
- **Terraform** — Infrastructure as code
- **AWS** — VPC, EC2, Security Groups, Multi-AZ Subnets
- **RHEL 8** — Enterprise Linux with Apache httpd

## License
MIT License

---
Built by [Metsam237](https://github.com/Metsam237)
