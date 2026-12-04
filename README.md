# Terraform AWS EC2 Deployment

A hands-on Infrastructure as Code project that provisions an AWS EC2 instance using Terraform. The project demonstrates configurable infrastructure, AWS security best practices, deployment outputs, and automated Terraform validation with GitHub Actions.

## 1. Project Overview and Architecture

### Features

- Deploy an EC2 instance using Terraform
- Configure AWS region, instance type, and root volume size
- Restrict SSH access to a specific IPv4 address (`/32`)
- Enforce IMDSv2 for EC2 instance metadata
- Use an encrypted EBS root volume
- Configure security group rules for SSH and HTTP
- Display deployment details through Terraform outputs
- Automatically validate Terraform configuration using GitHub Actions

### Architecture

The project deploys an EC2 instance into an existing AWS VPC and subnet.

![Architecture Diagram](docs/architecture.png)

### Deployment Screenshots

| Description | Screenshot |
|---|---|
| Terraform deployment output | `docs/screenshots/terraform-output.png` |
| Terraform running | `docs/screenshots/terraform-running.png` |
| Live website | `docs/screenshots/live-website.png` |

### Repository Structure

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

## 2. Prerequisites and Configuration

### Prerequisites

- An AWS account
- AWS CLI installed and configured
- Terraform installed
- An existing AWS VPC
- An existing public subnet
- An Internet Gateway attached to the VPC
- A route table with a route to the Internet Gateway
- An existing EC2 key pair

**Important:** This Terraform project provisions the EC2 instance and its security group. It uses an existing VPC, subnet, and key pair. It does not create the underlying network infrastructure.

### Configuration

| Variable | Description | Default |
|---|---|---|
| `aws_region` | AWS deployment region | `eu-north-1` |
| `ssh_cidr` | Allowed SSH source IPv4 address | Required |
| `ami_id` | EC2 Amazon Machine Image ID | Required |
| `subnet_id` | Existing subnet ID | Required |
| `key_name` | Existing EC2 key pair name | Required |
| `instance_type` | EC2 instance type | `t3.micro` |
| `root_volume_size` | Root EBS volume size in GB | `8` |
| `project_name` | Project resource tag | `terraform-learning` |

Create your configuration file:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Update `terraform.tfvars` with your actual AWS resource IDs and SSH IP address.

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

Replace the example values with valid values from your AWS account.

Do not commit `terraform.tfvars` or AWS credentials to GitHub.

## 3. Deployment and Web Server Setup

### Deployment

Initialize Terraform:

```bash
terraform init
```

Format the Terraform configuration:

```bash
terraform fmt -recursive
```

Validate the configuration:

```bash
terraform validate
```

Preview the infrastructure changes:

```bash
terraform plan
```

Deploy the infrastructure:

```bash
terraform apply
```

Review the proposed changes and confirm the deployment when prompted.

### Terraform Outputs

After deployment, Terraform provides useful infrastructure information.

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

Display a specific output:

```bash
terraform output public_ip
```

### Web Server Setup

The Terraform configuration provisions the EC2 infrastructure. Installing and configuring Apache is a separate manual step.

Connect to the instance:

```bash
ssh -i YOUR_KEY_FILE.pem ubuntu@YOUR_PUBLIC_IP
```

Update the package list:

```bash
sudo apt update
```

Install Apache:

```bash
sudo apt install apache2 -y
```

Check Apache status:

```bash
sudo systemctl status apache2
```

Open the instance public IP in a browser to verify the Apache default page.

## 4. Security, CI/CD, Troubleshooting and Cleanup

### Security Considerations

- **SSH restriction:** Port 22 is accessible only from the configured IPv4 `/32` address.
- **IMDSv2:** Instance metadata access requires session tokens.
- **Encrypted storage:** The EC2 root EBS volume uses encryption.
- **HTTP access:** Port 80 is publicly accessible for the web server demonstration.
- **Outbound traffic:** The security group allows outbound IPv4 traffic.

For production deployments, review the network rules and restrict access according to your application requirements.

### GitHub Actions CI

The repository includes a GitHub Actions workflow that automatically checks Terraform configuration.

The workflow runs on:

- Pull requests targeting `main`
- Pushes to the `main` branch

It performs these checks:

1. Terraform formatting check
2. Terraform initialization without a backend
3. Terraform configuration validation

Workflow location:

```text
.github/workflows/terraform-ci.yml
```

This helps identify formatting and configuration issues before changes are merged.

### Troubleshooting

During development, SSH connectivity issues were encountered because the VPC route table referenced a detached Internet Gateway.

The issue was resolved by attaching the existing Internet Gateway and verifying the route table configuration.

Useful troubleshooting commands:

```bash
terraform validate
terraform output
aws ec2 describe-instances --region eu-north-1
```

Also verify:

- The EC2 instance is running.
- The subnet has a route to an attached Internet Gateway.
- The security group allows SSH from your current public IP.
- The correct private key is being used.
- The network ACLs allow the required traffic.

### Cost Considerations

AWS resources may incur charges while running.

- Review EC2 instance pricing for your selected region.
- Check EBS storage costs.
- Stop or terminate resources when they are no longer needed.
- Review your AWS Billing Dashboard.

Actual costs depend on the AWS region, instance type, storage, and usage duration.

### Cleanup

To remove the infrastructure created by this project:

```bash
terraform destroy
```

Review the resources Terraform plans to remove and confirm when prompted.

This command removes resources managed by this Terraform configuration. It does not remove the existing VPC, subnet, Internet Gateway, route table, or key pair.

### Learning Outcomes

Through this project, I practiced:

- Infrastructure as Code with Terraform
- AWS EC2 provisioning
- Terraform variables and outputs
- AWS security groups
- EC2 IMDSv2 security
- EBS volume encryption
- Terraform formatting and validation
- GitHub Actions CI automation
- Infrastructure troubleshooting
- Deployment documentation

### Author

**Umar Arshad**

GitHub: https://github.com/umararshad0

Repository: https://github.com/umararshad0/terraform-aws-ec2-deployment