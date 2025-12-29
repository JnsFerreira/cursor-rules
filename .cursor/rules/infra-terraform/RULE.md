# Terraform Infrastructure as Code Rules

## Core Principles

Terraform enables infrastructure as code (IaC). Follow these best practices to create maintainable, reliable, and secure infrastructure.

## Code Organization

### Modularize Your Code

Break down Terraform configurations into reusable modules:

```
terraform/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── ec2-instance/
│   └── rds-database/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   └── production/
└── README.md
```

### Module Structure

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = var.enable_dns_hostnames
  enable_dns_support   = var.enable_dns_support

  tags = merge(
    var.tags,
    {
      Name = var.vpc_name
    }
  )
}

# modules/vpc/variables.tf
variable "cidr_block" {
  description = "CIDR block for VPC"
  type        = string
}

variable "vpc_name" {
  description = "Name tag for VPC"
  type        = string
}

variable "tags" {
  description = "Additional tags"
  type        = map(string)
  default     = {}
}

# modules/vpc/outputs.tf
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "CIDR block of the VPC"
  value       = aws_vpc.main.cidr_block
}
```

## Naming Conventions

### Consistent Naming

Use consistent naming conventions across all resources:

```hcl
# Good: Consistent naming pattern
resource "aws_s3_bucket" "app_data" {
  bucket = "${var.project_name}-${var.environment}-data"
}

resource "aws_db_instance" "app_database" {
  identifier = "${var.project_name}-${var.environment}-db"
}

# Naming pattern: {project}-{environment}-{resource-type}-{instance}
# Examples:
# - myapp-prod-web-server-01
# - myapp-dev-database-primary
# - myapp-staging-cache-redis
```

### Resource Naming

- Use lowercase letters and hyphens
- Include environment in name
- Be descriptive but concise
- Follow provider conventions

## State Management

### Remote State

Always use remote state for team collaboration:

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "environments/production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

**Best Practices:**
- Store state in remote backend (S3, Azure Storage, GCS)
- Enable state locking (DynamoDB, Azure Blob, GCS)
- Encrypt state at rest
- Use separate state files per environment
- Never commit state files to version control

### State Locking

Prevent concurrent modifications:

```hcl
# Use DynamoDB for state locking (AWS)
terraform {
  backend "s3" {
    dynamodb_table = "terraform-state-lock"
    # ...
  }
}
```

## Variables and Outputs

### Variable Organization

```hcl
# variables.tf
variable "environment" {
  description = "Environment name (dev, staging, prod)"
  type        = string
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 1
  
  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}

variable "tags" {
  description = "Resource tags"
  type        = map(string)
  default     = {}
}
```

### Outputs

```hcl
# outputs.tf
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
  sensitive   = false
}

output "database_endpoint" {
  description = "Database endpoint"
  value       = aws_db_instance.main.endpoint
  sensitive   = true  # Mark sensitive outputs
}
```

## Security

### Secrets Management

**Never hardcode secrets:**

```hcl
# Bad: Hardcoded secrets
resource "aws_db_instance" "main" {
  username = "admin"
  password = "SuperSecret123!"  # ❌ NEVER DO THIS
}

# Good: Use variables or secrets manager
variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}

resource "aws_db_instance" "main" {
  username = var.db_username
  password = var.db_password  # Pass via tfvars or environment variable
}

# Better: Use secrets manager
data "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = "db-credentials"
}

locals {
  db_credentials = jsondecode(data.aws_secretsmanager_secret_version.db_credentials.secret_string)
}

resource "aws_db_instance" "main" {
  username = local.db_credentials.username
  password = local.db_credentials.password
}
```

### Least Privilege

```hcl
# Good: Minimal IAM permissions
resource "aws_iam_role" "lambda_role" {
  name = "lambda-execution-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "lambda_policy" {
  role = aws_iam_role.lambda_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ]
      Resource = "arn:aws:logs:*:*:*"
    }]
  })
}
```

## Workspaces

### Environment Management

Use workspaces or separate directories for environments:

```hcl
# Option 1: Workspaces
terraform workspace select dev
terraform apply

# Option 2: Separate directories (Recommended)
# environments/dev/main.tf
module "vpc" {
  source = "../../modules/vpc"
  
  environment = "dev"
  cidr_block  = "10.0.0.0/16"
}

# environments/prod/main.tf
module "vpc" {
  source = "../../modules/vpc"
  
  environment = "prod"
  cidr_block  = "10.1.0.0/16"
}
```

## Data Sources

### Use Data Sources

```hcl
# Good: Use data sources for existing resources
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["existing-vpc"]
  }
}

resource "aws_subnet" "main" {
  vpc_id = data.aws_vpc.existing.id
  # ...
}
```

## Resource Dependencies

### Explicit Dependencies

```hcl
# Good: Explicit dependencies
resource "aws_security_group" "web" {
  # ...
}

resource "aws_instance" "web" {
  depends_on = [aws_security_group.web]
  
  vpc_security_group_ids = [aws_security_group.web.id]
  # ...
}
```

### Implicit Dependencies

Terraform detects most dependencies automatically:

```hcl
# Terraform automatically detects dependency
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "main" {
  vpc_id = aws_vpc.main.id  # Implicit dependency
  # ...
}
```

## Tagging

### Consistent Tagging

```hcl
# locals.tf
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
    Owner       = var.owner
    CostCenter  = var.cost_center
  }
}

# Use in resources
resource "aws_instance" "web" {
  # ...
  
  tags = merge(
    local.common_tags,
    {
      Name = "${var.project_name}-${var.environment}-web"
      Role = "web-server"
    }
  )
}
```

## Testing

### Validate Before Apply

```bash
# Always validate before applying
terraform fmt -check
terraform validate
terraform plan

# Review plan carefully before applying
terraform apply
```

### Terratest

Use Terratest for automated testing:

```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
)

func TestTerraformExample(t *testing.T) {
    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../examples/complete",
    })

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)
    
    // Add assertions
}
```

## Version Constraints

### Provider Versions

Pin provider versions:

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    null = {
      source  = "hashicorp/null"
      version = "~> 3.0"
    }
  }
}
```

## CI/CD Integration

### GitOps Workflow

1. **Version Control**: All infrastructure code in Git
2. **Pull Requests**: Review all changes
3. **Automated Testing**: Run `terraform validate` and `terraform plan`
4. **Approval Gates**: Require approval for production
5. **Automated Apply**: Apply after approval (or manual)

```yaml
# .github/workflows/terraform.yml
name: Terraform

on:
  pull_request:
    paths:
      - 'terraform/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
      - run: terraform fmt -check
      - run: terraform init
      - run: terraform validate
      - run: terraform plan
```

## Best Practices Summary

### Do's ✅
- Use modules for reusability
- Store state remotely with locking
- Use consistent naming conventions
- Tag all resources
- Pin provider versions
- Validate before applying
- Use variables for configuration
- Keep secrets out of code
- Use workspaces or separate directories for environments
- Document modules and complex configurations

### Don'ts ❌
- Don't commit state files
- Don't hardcode secrets
- Don't use `terraform apply` without reviewing plan
- Don't skip validation
- Don't ignore version constraints
- Don't create resources without tags
- Don't mix environments in same state
- Don't use `-auto-approve` in production
- Don't ignore dependency updates
- Don't skip code reviews

## Final Thoughts

> "Infrastructure as Code is not just about automation, it's about reliability, repeatability, and collaboration."

Remember:
- **Modules** enable reusability
- **State management** enables collaboration
- **Security** is not optional
- **Testing** prevents production issues
- **Documentation** helps your team

Build infrastructure that is reliable, maintainable, and secure.
