# Terraform AWS EC2 Deployment

An Infrastructure as Code project that provisions and configures AWS EC2 infrastructure using Terraform. The implementation demonstrates reusable configuration, network access controls, encrypted storage, EC2 metadata security, deployment outputs, and automated Terraform validation through GitHub Actions.

## Problem Statement

Manually provisioning cloud infrastructure can lead to inconsistent configurations, difficult-to-reproduce deployments, and security settings that are easy to overlook.

Infrastructure changes also need a reliable validation process before deployment.

## Solution

This project uses Terraform to define and provision an AWS EC2 instance and its associated security group.

The configuration provides:

- Configurable AWS region and EC2 instance type.
- Existing VPC and subnet integration.
- SSH access restricted to a specified IPv4 address using `/32`.
- Public HTTP access for the web server demonstration.
- Enforced EC2 Instance Metadata Service Version 2 (IMDSv2).
- Encrypted EBS root volume.
- Configurable root volume size.
- Terraform outputs for deployed infrastructure details.
- GitHub Actions validation for Terraform configuration.

## Architecture

![Terraform AWS EC2 Deployment Architecture](docs/architecture.png)

The project deploys an EC2 instance into an existing AWS VPC and public subnet.

The subnet must have a route to an attached Internet Gateway to support public internet connectivity.

### Infrastructure Components

| Component | Responsibility |
|---|---|
| AWS VPC | Existing virtual network |
| Public Subnet | Existing subnet hosting the EC2 instance |
| Internet Gateway | Provides internet connectivity |
| Route Table | Routes internet-bound traffic through the Internet Gateway |
| EC2 Instance | Hosts the deployed web server |
| Security Group | Controls inbound and outbound instance traffic |
| EBS Root Volume | Provides encrypted persistent root storage |
| Terraform | Defines and manages provisioned infrastructure |
| GitHub Actions | Validates Terraform configuration |

## Deployment Screenshots

| Description | Screenshot |
|---|---|
| Terraform deployment output | ![Terraform deployment output](docs/screenshots/terraform-output.png) |
| Terraform running | ![Terraform running](docs/screenshots/terraform-running.png) |
| Live website | ![Live website](docs/screenshots/live-website.png) |

## Features

### Infrastructure Provisioning

- EC2 instance provisioning through Terraform.
- Configurable AWS region.
- Configurable AMI and instance type.
- Existing VPC and subnet integration.
- Existing EC2 key pair integration.
- Resource tagging through project configuration.

### Network Security

- SSH access restricted to a specific IPv4 address using `/32`.
- HTTP access through port 80.
- HTTPS access through port 443.
- Configurable security group rules.
- Outbound IPv4 traffic permitted by the configured security group.

Allowing inbound traffic on port 443 does not configure a TLS listener or install a certificate on the instance. Configure the web server with TLS and a valid certificate before serving HTTPS traffic.

### EC2 Security

- IMDSv2 enforced for instance metadata access.
- Encrypted EBS root volume.
- Configurable root volume size.

### Deployment Automation

- Terraform variables and outputs.
- Infrastructure change previews through `terraform plan`.
- Deployment through `terraform apply`.
- Infrastructure removal through `terraform destroy`.
- Automated formatting and validation through GitHub Actions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS EC2 | Compute infrastructure |
| AWS VPC | Network environment |
| AWS Security Groups | Instance traffic controls |
| Amazon EBS | Persistent block storage |
| AWS IAM | AWS identity and permissions |
| AWS CLI | AWS resource inspection |
| Apache HTTP Server | Web server demonstration |
| Git and GitHub | Version control |
| GitHub Actions | Terraform CI validation |

## Repository Structure

```text
terraform-aws-ec2-deployment/
├── .github/
│   └── workflows/
│       └── terraform-ci.yml
├── docs/
│   ├── architecture.png
│   └── screenshots/
│       ├── live-website.png
│       ├── terraform-output.png
│       └── terraform-running.png
├── .gitignore
├── .terraform.lock.hcl
├── main.tf
├── variables.tf
├── terraform.tfvars.example
└── README.md
```

## Prerequisites

Before deploying the infrastructure, ensure the following are available:

- An AWS account.
- AWS CLI installed and configured.
- Terraform installed.
- An existing AWS VPC.
- An existing public subnet.
- An Internet Gateway attached to the VPC.
- A route table with a route to the Internet Gateway.
- An existing EC2 key pair.

**Infrastructure scope:** Terraform provisions the EC2 instance and its security group. The VPC, subnet, Internet Gateway, route table, and key pair must already exist.

## Configuration

The project uses Terraform variables to make infrastructure settings configurable.

| Variable | Description | Default |
|---|---|---|
| `aws_region` | AWS deployment region | `eu-north-1` |
| `ssh_cidr` | Allowed SSH source IPv4 address | Required |
| `ami_id` | EC2 Amazon Machine Image ID | Required |
| `subnet_id` | Existing subnet ID | Required |
| `key_name` | Existing EC2 key pair name | Required |
| `instance_type` | EC2 instance type | `t3.micro` |
| `root_volume_size` | Root EBS volume size in GB | `8` |
| `root_volume_kms_key_arn` | Optional customer managed KMS key ARN for the root volume | `null` |
| `project_name` | Project resource tag | `terraform-learning` |

### Create the Configuration File

Copy the example variables file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Update `terraform.tfvars` with values from your AWS environment.

Example:

```hcl
aws_region       = "eu-north-1"
ssh_cidr         = "YOUR_PUBLIC_IP/32"
ami_id           = "ami-YOUR_AMI_ID"
subnet_id        = "subnet-YOUR_SUBNET_ID"
key_name         = "YOUR_KEY_PAIR_NAME"
instance_type    = "t3.micro"
root_volume_size = 8
project_name     = "terraform-learning"
```

Replace the example values with valid resource identifiers and configuration values.

Do not commit `terraform.tfvars`, private keys, or AWS credentials to GitHub.

## Terraform Deployment

### 1. Initialize Terraform

```bash
terraform init
```

This initializes the working directory and downloads the required provider plugins.

### 2. Format the Configuration

```bash
terraform fmt -recursive
```

### 3. Validate the Configuration

```bash
terraform validate
```

### 4. Review Infrastructure Changes

```bash
terraform plan
```

Review the proposed resource changes before deployment.

### 5. Provision the Infrastructure

```bash
terraform apply
```

Review the execution plan and confirm when prompted.

Terraform provisions the EC2 instance and security group defined in the configuration.

## Terraform Outputs

After a successful deployment, Terraform exposes infrastructure details through output values.

| Output | Description |
|---|---|
| `instance_id` | EC2 instance ID |
| `public_ip` | Public IPv4 address |
| `public_dns` | Public DNS hostname |
| `security_group_id` | Security group ID |
| `availability_zone` | EC2 availability zone |

Display all outputs:

```bash
terraform output
```

Retrieve a specific output:

```bash
terraform output public_ip
```

These outputs make it easier to identify the deployed instance and retrieve connection information without manually searching through the AWS console.

## Apache Web Server Configuration

Terraform provisions the EC2 infrastructure. Apache installation and configuration are performed separately on the instance.

### 1. Connect to EC2

For an Ubuntu-based AMI:

```bash
ssh -i YOUR_KEY_FILE.pem ubuntu@YOUR_PUBLIC_IP
```

The SSH username depends on the selected AMI.

### 2. Update the Package List

```bash
sudo apt update
```

### 3. Install Apache

```bash
sudo apt install apache2 -y
```

### 4. Verify Apache

```bash
sudo systemctl status apache2
```

Open the instance public IPv4 address in a browser to verify the Apache default page.

The security group must allow inbound HTTP traffic on port 80.

## Security Considerations

### SSH Access Restriction

SSH access is restricted to a configured IPv4 address using CIDR notation:

```text
YOUR_PUBLIC_IP/32
```

This limits SSH access to the specified source address instead of exposing port 22 to the entire internet.

### IMDSv2 Enforcement

The EC2 instance requires Instance Metadata Service Version 2.

IMDSv2 uses session-oriented metadata requests and provides an additional security control for instance metadata access.

### Encrypted EBS Storage

The EC2 root EBS volume is configured with encryption enabled.

To use a customer managed key, set `root_volume_kms_key_arn` to a key in the same region. The key policy must allow EC2 to use it for EBS. Changing the key on an existing deployment replaces the instance, so back up its data and review `terraform plan` first.

The root volume size is configurable through the `root_volume_size` variable.

### HTTP Access

Port 80 is publicly accessible for the Apache web server demonstration.

### Outbound Traffic

The security group permits outbound IPv4 traffic according to the Terraform configuration.

For production environments, review outbound access and restrict it where application requirements allow.

## GitHub Actions CI

The repository includes a GitHub Actions workflow that automatically validates Terraform configuration.

**Workflow location:**

```text
.github/workflows/terraform-ci.yml
```

### Workflow Triggers

- Pushes to the `main` branch.
- Pull requests targeting the `main` branch.

### Validation Steps

1. Checks Terraform formatting.
2. Initializes Terraform without configuring a remote backend.
3. Validates the Terraform configuration.

The CI workflow helps identify formatting and configuration issues before changes are merged.

It does not provision AWS resources or execute `terraform apply`.

## Troubleshooting

### SSH Connectivity Issues

During development, SSH connectivity issues occurred because the VPC route table referenced a detached Internet Gateway.

The issue was resolved by attaching the existing Internet Gateway and verifying the route table configuration.

This highlighted the importance of checking the complete network path rather than focusing only on EC2 security group rules.

### Useful Diagnostic Commands

Validate Terraform configuration:

```bash
terraform validate
```

Inspect Terraform outputs:

```bash
terraform output
```

Inspect EC2 instances:

```bash
aws ec2 describe-instances --region eu-north-1
```

### Network Troubleshooting Checklist

If SSH connectivity fails, verify:

- The EC2 instance is running.
- The subnet has a route to an attached Internet Gateway.
- The instance has a public IPv4 address.
- The security group allows SSH from your current public IP.
- The correct private key is being used.
- Network ACLs allow the required traffic.
- The operating system firewall is not blocking SSH.

## Cost Considerations

AWS resources may incur charges while they are provisioned or running.

Review the following before deployment:

- EC2 instance pricing for the selected region and instance type.
- EBS storage charges.
- Public IPv4 address charges where applicable.
- Any additional AWS resources used by the environment.

Actual costs depend on the AWS region, instance configuration, storage, and usage duration.

Review the AWS Billing Dashboard and remove resources when they are no longer required.

## Cleanup

To remove infrastructure managed by this Terraform configuration:

```bash
terraform destroy
```

Review the resources Terraform plans to remove and confirm when prompted.

This removes resources managed by the current Terraform configuration. It does not remove the existing VPC, subnet, Internet Gateway, route table, or EC2 key pair.

**Important:** Confirm that the Terraform state belongs to the intended environment before running destroy.

## Implementation Summary

This project brings together several infrastructure engineering practices:

- Infrastructure provisioning using Terraform.
- AWS EC2 configuration and deployment.
- Terraform variables and outputs.
- Security group configuration and restricted SSH access.
- EC2 IMDSv2 enforcement.
- Encrypted EBS root storage.
- AWS networking and connectivity troubleshooting.
- Apache installation and web server verification.
- Terraform formatting and validation.
- GitHub Actions CI automation.
- Infrastructure cleanup and cost awareness.

## Potential Enhancements

- Create the VPC and subnet through Terraform.
- Add remote Terraform state management with locking.
- Introduce separate development and production environments.
- Configure Apache automatically through EC2 user data.
- Add HTTPS using a trusted TLS certificate.
- Integrate AWS Systems Manager for instance administration.
- Add monitoring and alerting through Amazon CloudWatch.
- Extend CI with security scanning and Terraform plan review.

## Author

**Umar Arshad**

GitHub: [umararshad0](https://github.com/umararshad0)

Repository: [terraform-aws-ec2-deployment](https://github.com/umararshad0/terraform-aws-ec2-deployment)
