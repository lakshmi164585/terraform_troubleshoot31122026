# AWS EC2 Instance Provisioning using Terraform

## Project Overview

This project demonstrates how to provision an Amazon EC2 instance on AWS using Terraform (Infrastructure as Code).

The infrastructure is deployed in the AWS Mumbai region (`ap-south-1`).

## Technologies Used

- AWS
- Terraform
- Amazon EC2
- Amazon Linux 2023
- Windows PowerShell

## Infrastructure Details

| Configuration | Value |
|---|---|
| Cloud Provider | AWS |
| Region | ap-south-1 (Mumbai) |
| Resource | EC2 Instance |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Instance Name | Terraform-EC2 |
| Environment | Practice |
| Managed By | Terraform |

## Project Structure

```text
project-01-ec2/
├── provider.tf
├── resource.tf
├── .gitignore
├── .terraform.lock.hcl
└── README.md
```

## Terraform Workflow

### 1. Initialize Terraform

```bash
terraform init
```

Initializes the working directory and downloads the required AWS provider.

### 2. Validate Configuration

```bash
terraform validate
```

Checks the Terraform configuration for syntax and configuration errors.

### 3. Generate Execution Plan

```bash
terraform plan
```

Previews the infrastructure changes Terraform intends to make.

### 4. Deploy Infrastructure

```bash
terraform apply
```

Creates the EC2 instance after reviewing and approving the execution plan.

### 5. Verify Infrastructure

```bash
terraform state list
```

Lists the resources managed by Terraform.

```bash
terraform state show aws_instance.my_ec2
```

Displays the EC2 resource details recorded in Terraform state.

### 6. Destroy Infrastructure

```bash
terraform destroy
```

Removes the infrastructure managed by this Terraform configuration after confirmation.

## Key Learnings

- Configured the AWS provider in Terraform.
- Provisioned an EC2 instance using Infrastructure as Code.
- Worked with Terraform initialization, validation, planning and applying.
- Understood Terraform state management.
- Troubleshot AWS authentication and IAM authorization errors.
- Learned how to interpret Terraform execution plans.

## Security Best Practices

- Never commit AWS access keys or secret keys.
- Do not upload Terraform state files to a public repository.
- Use AWS IAM permissions following the principle of least privilege.
- Store sensitive configuration outside source control.
- Review the Terraform plan before applying changes.

## Author

AWS DevOps Hands-on Practice Project