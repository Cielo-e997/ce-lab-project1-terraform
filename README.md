# M4.09 – Recreate Project 1 with Terraform

## Overview

In this lab, the infrastructure from Project 1 was recreated using Terraform instead of manually configuring resources in the AWS console.  
The goal was to automate the deployment of a simple three-tier architecture and verify that the application works correctly behind a load balancer.

The infrastructure includes networking components, security groups, compute instances, and an Application Load Balancer.

---

## Architecture

The environment consists of:

- **VPC** with CIDR block `10.0.0.0/16`
- **6 subnets across 2 Availability Zones**
  - 2 public subnets (for the load balancer and NAT)
  - 2 application subnets
  - 2 data subnets
- **Internet Gateway** for public access
- **NAT Gateway** for outbound traffic from private subnets
- **Application Load Balancer (ALB)** deployed in the public subnets
- **3 EC2 instances** running in private application subnets
- **Security groups** controlling traffic between tiers

Traffic flow:

Internet → ALB → Application EC2 instances

---

## Deployment

Terraform was used to provision the entire environment.

### Initialize Terraform

```bash
terraform init
```

### Validate configuration

```bash
terraform validate
```

### Preview infrastructure changes

```bash
terraform plan
```

### Deploy infrastructure

```bash
terraform apply
```

---

## Application Test

After deployment, the application was accessed using the ALB DNS name.

Example:

```bash
ALB_URL=$(terraform output -raw alb_url)
curl $ALB_URL
```

The response shows which EC2 instance handled the request.

To verify load balancing across instances:

```bash
for i in {1..6}; do
  curl -s $ALB_URL | grep "Instance"
  sleep 1
done
```

The instance ID changes across requests, confirming that the load balancer distributes traffic correctly.

---

## Outputs

Terraform provides several useful outputs:

- **ALB DNS name**
- **Application URL**
- **Instance IDs**
- **Target group ARN**
- **VPC ID**

These values can be retrieved with:

```bash
terraform output
```

---

## Manual Deployment vs Terraform

Creating this infrastructure manually through the AWS console would require configuring multiple services step by step.

Terraform simplifies this by defining everything in code and deploying the environment automatically.

**Manual deployment**
- Time-consuming
- Higher chance of configuration mistakes
- Harder to reproduce environments

**Terraform deployment**
- Infrastructure defined as code
- Fast and repeatable
- Easy to version and share through Git

---

## Clean Up

To avoid unnecessary AWS charges, the infrastructure should be destroyed after completing the lab:

```bash
terraform destroy
```

This command removes all resources created by Terraform.
