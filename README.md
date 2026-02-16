# **Terraform Refactoring Project - Infrastructure as Code**

## **Project 301: Advanced Terraform Concepts & Modular Refactoring**

## **📋 Project Overview**

This project demonstrates the refactoring of existing Terraform code into a modular, maintainable, and production-ready infrastructure. The implementation covers advanced Terraform concepts including remote state management with S3 backend, state locking with DynamoDB, modular architecture, dynamic blocks, map and lookup functions, and conditional expressions.

## **🎯 Project Objectives**

✅ **S3 Backend Configuration** - Remote state storage with versioning and encryption  
✅ **DynamoDB State Locking** - Prevent concurrent state modifications  
✅ **Modular Architecture** - 7 reusable modules for different infrastructure components  
✅ **Dynamic Blocks** - Refactored security groups with dynamic ingress rules  
✅ **Map & Lookup Functions** - Region-agnostic AMI selection  
✅ **Conditional Expressions** - Smart resource creation based on environment  
✅ **Complete Code Refactoring** - From monolithic to modular structure

## **📁 Project Structure**

```
Terraform_refactoring/
├── PBL/                          # Main Terraform configuration directory
│   ├── main.tf                   # Root module - calls all child modules
│   ├── providers.tf              # Provider and backend configuration
│   ├── variables.tf              # Root-level variables
│   ├── terraform.tfvars          # Variable values
│   ├── backend.tf                 # S3 backend resources
│   ├── outputs.tf                 # Root-level outputs
│   ├── user-data/                 # EC2 user data scripts
│   │   ├── bastion.sh
│   │   ├── nginx.sh
│   │   ├── tooling.sh
│   │   └── wordpress.sh
│   ├── modules/                   # Reusable Terraform modules
│   │   ├── network/               # VPC, subnets, IGW, NAT, route tables
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   └── variables.tf
│   │   ├── security/              # Security groups with dynamic blocks
│   │   │   ├── main.tf
│   │   │   ├── outpouts.tf
│   │   │   └── variables.tf
│   │   ├── compute/               # Launch templates with lookup function
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   └── variables.tf
│   │   ├── autoscaling/           # Auto Scaling Groups with conditionals
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   └── variables.tf
│   │   ├── alb/                   # Application Load Balancers
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   └── variables.tf
│   │   ├── efs/                   # Elastic File System with KMS
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   └── variables.tf
│   │   └── rds/                    # RDS MySQL database
│   │       ├── main.tf
│   │       ├── outputs.tf
│   │       └── variables.tf
│   └── backup/                     # Backup of original monolithic files
│       ├── alb.tf
│       ├── asg-bastion-nginx.tf
│       ├── asg-wordpress-tooling.tf
│       ├── efs.tf
│       ├── internet_gateway.tf
│       ├── natgateway.tf
│       ├── outputs.tf
│       ├── rds.tf
│       ├── roles.tf
│       ├── route_tables.tf
│       └── security.tf
├── screenshots/                    # Verification screenshots
│   ├── s3_bucket_console_terraform.tstate.png
│   ├── s3_bucket_terraform.tstate_versions_dashboard.png
│   └── dynamodb_table_console.png
└── README.md                       # Project documentation
```

## **🚀 Implementation Details**

### **Phase 1: S3 Backend with DynamoDB Locking**

#### **Backend Configuration** ([backend.tf](PBL/backend.tf))

```terraform
# S3 Bucket for Terraform State
resource "aws_s3_bucket" "terraform_state" {
  bucket = "brian-dev-terraform-state-unique-name"
  tags = {
    Name        = "terraform-state-bucket"
    Environment = "production"
    Managed-By  = "Terraform"
  }
}

# Bucket versioning
resource "aws_s3_bucket_versioning" "terraform_state_versioning" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Bucket encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state_encryption" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# DynamoDB Table for State Locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  tags = {
    Name        = "terraform-locks-table"
    Environment = "production"
    Managed-By  = "Terraform"
  }
}
```

**Screenshot 1**: S3 Bucket with Terraform State File  
![S3 Bucket Console](screenshots/s3_bucket_console_terraform.tstate.png)

**Screenshot 2**: S3 Bucket Versioning Showing State File History  
![S3 Bucket Versions](screenshots/s3_bucket_terraform.tstate_versions_dashboard.png)

**Screenshot 3**: DynamoDB Table for State Locking  
![DynamoDB Console](screenshots/dynamodb_table_console.png)

#### **Provider Configuration** ([providers.tf](PBL/providers.tf))

```terraform
terraform {
  required_version = ">= 1.0"

  backend "s3" {
    bucket         = "brian-dev-terraform-state-unique-name"
    key            = "terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

provider "aws" {
  region = var.region
  default_tags {
    tags = var.tags
  }
}
```

### **Phase 2: Modular Architecture**

#### **Network Module** ([modules/network/main.tf](PBL/modules/network/main.tf))

- Creates VPC with public and private subnets
- Implements Internet Gateway and NAT Gateway
- Configures route tables and associations
- Uses `cidrsubnet()` for dynamic CIDR allocation

#### **Security Module with Dynamic Blocks** ([modules/security/main.tf](PBL/modules/security/main.tf))

```terraform
# External ALB Security Group with dynamic ingress rules
resource "aws_security_group" "ext_alb_sg" {
  name        = "${var.name}-ext-alb-sg"
  description = "Security group for external ALB"
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.alb_security_group_rules
    content {
      description = ingress.value.description
      from_port   = ingress.value.from_port
      to_port     = ingress.value.to_port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(
    var.tags,
    {
      Name = "${var.name}-ext-alb-sg"
    },
  )
}
```

#### **Compute Module with Map & Lookup** ([modules/compute/main.tf](PBL/modules/compute/main.tf))

```terraform
# Determine AMI using lookup function
locals {
  ami_id = var.ami != null ? var.ami : lookup(var.amis_map, var.region, var.amis_map["us-east-1"])
}

# Bastion Launch Template
resource "aws_launch_template" "bastion" {
  name_prefix   = "${var.name}-bastion-"
  image_id      = local.ami_id
  instance_type = var.instance_type
  key_name      = var.key_name

  vpc_security_group_ids = [var.bastion_sg_id]
  iam_instance_profile {
    name = var.iam_instance_profile
  }
  user_data = filebase64("${path.module}/../../user-data/bastion.sh")

  tag_specifications {
    resource_type = "instance"
    tags = merge(
      var.tags,
      {
        Name = "${var.name}-bastion"
      }
    )
  }
}
```

#### **Autoscaling Module with Conditional Expressions** ([modules/autoscaling/main.tf](PBL/modules/autoscaling/main.tf))

```terraform
# Auto Scaling Group for WordPress with conditional count
resource "aws_autoscaling_group" "wordpress" {
  count = var.create_wordpress_asg ? 1 : 0

  name                = "${var.name}-wordpress-asg"
  vpc_zone_identifier = var.private_subnet_ids
  target_group_arns   = var.wordpress_target_group_arns

  # Conditional min/max based on environment
  min_size         = var.environment == "production" ? var.wordpress_min_size : 1
  max_size         = var.environment == "production" ? var.wordpress_max_size : 2
  desired_capacity = var.environment == "production" ? var.wordpress_desired_capacity : 1

  launch_template {
    id      = var.wordpress_launch_template_id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "${var.name}-wordpress-asg"
    propagate_at_launch = true
  }
}
```

#### **Root Module** ([main.tf](PBL/main.tf))

The root module orchestrates all child modules:

```terraform
module "network" {
  source = "./modules/network"
  # ... variables
}

module "security" {
  source = "./modules/security"
  vpc_id = module.network.vpc_id
  # ... variables
}

module "compute" {
  source = "./modules/compute"
  iam_instance_profile = aws_iam_instance_profile.ec2_instance_profile.name
  # ... variables
}

module "alb" {
  source = "./modules/alb"
  # ... variables
}

module "autoscaling" {
  source = "./modules/autoscaling"
  # ... variables
}

module "efs" {
  source = "./modules/efs"
  # ... variables
}

module "rds" {
  source = "./modules/rds"
  # ... variables
}
```

### **Phase 3: IAM Resources** ([main.tf](PBL/main.tf))

```terraform
# IAM Role for EC2 instances
resource "aws_iam_role" "ec2_instance_role" {
  name = "${var.name}-ec2-instance-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      }
    ]
  })
}

# IAM Instance Profile
resource "aws_iam_instance_profile" "ec2_instance_profile" {
  name = "${var.name}-ec2-instance-profile"
  role = aws_iam_role.ec2_instance_role.name
}
```

### **Phase 4: User Data Scripts** ([user-data/](PBL/user-data/))

- **[bastion.sh](PBL/user-data/bastion.sh)** - Configures bastion host for secure access
- **[nginx.sh](PBL/user-data/nginx.sh)** - Sets up Nginx as reverse proxy
- **[wordpress.sh](PBL/user-data/wordpress.sh)** - Installs WordPress with Apache/PHP
- **[tooling.sh](PBL/user-data/tooling.sh)** - Deploys tooling application

## **📊 Resource Inventory**

| Component   | Resource Type       | Count   | Purpose                               |
| ----------- | ------------------- | ------- | ------------------------------------- |
| Network     | VPC                 | 1       | Virtual Private Cloud                 |
| Network     | Public Subnets      | 2       | Internet-facing resources             |
| Network     | Private Subnets     | 4       | Internal resources                    |
| Network     | Internet Gateway    | 1       | Internet access                       |
| Network     | NAT Gateway         | 1       | Outbound internet for private subnets |
| Network     | Route Tables        | 2       | Network routing                       |
| Security    | Security Groups     | 7       | Network security                      |
| IAM         | Roles & Policies    | 3       | EC2 permissions                       |
| Compute     | Launch Templates    | 4       | Instance configurations               |
| Autoscaling | Auto Scaling Groups | 4       | Scalable compute                      |
| ALB         | Load Balancers      | 2       | Traffic distribution                  |
| ALB         | Target Groups       | 3       | Load balancing targets                |
| Storage     | EFS                 | 1       | Shared file storage                   |
| Storage     | KMS Key             | 1       | Encryption                            |
| Database    | RDS MySQL           | 1       | Managed database                      |
| **TOTAL**   |                     | **~68** |                                       |

## **🔧 Key Terraform Concepts Implemented**

### **1. Remote State Management**

- S3 backend with versioning for state history
- DynamoDB state locking to prevent corruption
- Server-side encryption for sensitive data

### **2. Dynamic Blocks**

```terraform
dynamic "ingress" {
  for_each = var.alb_security_group_rules
  content {
    description = ingress.value.description
    from_port   = ingress.value.from_port
    to_port     = ingress.value.to_port
    protocol    = ingress.value.protocol
    cidr_blocks = ingress.value.cidr_blocks
  }
}
```

### **3. Map & Lookup Functions**

```terraform
variable "amis" {
  type = map(string)
  default = {
    us-east-1 = "ami-0c7217cdde317cfec"
    us-west-1 = "ami-0f562d4b341f5b5d8"
  }
}

# Usage
ami = lookup(var.amis, var.region, var.amis["us-east-1"])
```

### **4. Conditional Expressions**

```terraform
count = var.create_wordpress_asg ? 1 : 0
min_size = var.environment == "production" ? 2 : 1
```

### **5. Merge Function for Tags**

```terraform
tags = merge(
  var.tags,
  {
    Name = "${var.name}-resource-name"
  }
)
```

## **🚀 Deployment Instructions**

### **Prerequisites**

1. AWS Account with appropriate permissions
2. Terraform CLI (v1.0+) installed
3. AWS CLI configured with access credentials
4. SSH key pair created in AWS

### **Step-by-Step Deployment**

```bash
# 1. Clone the repository
git clone <repository-url>
cd Terraform_refactoring/PBL

# 2. Configure variables
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values

# 3. Initialize Terraform with backend migration
terraform init -migrate-state

# 4. Format and validate code
terraform fmt -recursive
terraform validate

# 5. Review the plan
terraform plan

# 6. Apply the infrastructure
terraform apply

# 7. View outputs
terraform output
```

### **Cleanup**

```bash
# Destroy all resources
terraform destroy

# Remove local state files
rm -f terraform.tfstate terraform.tfstate.backup
rm -rf .terraform/
```

## **📸 Screenshots**

### **Backend Configuration**

| Screenshot                                                                    | Description                                     |
| ----------------------------------------------------------------------------- | ----------------------------------------------- |
| ![S3 Bucket](screenshots/s3_bucket_console_terraform.tstate.png)              | S3 bucket with Terraform state file             |
| ![S3 Versions](screenshots/s3_bucket_terraform.tstate_versions_dashboard.png) | S3 bucket versioning showing state file history |
| ![DynamoDB](screenshots/dynamodb_table_console.png)                           | DynamoDB table for state locking                |

## **🎓 Learning Outcomes**

### **Networking Concepts**

- CIDR notation and subnet calculation with `cidrsubnet()`
- NAT Gateway vs Internet Gateway use cases
- Route table associations for traffic control

### **Terraform Advanced Features**

- **Dynamic Blocks**: Reduce code duplication in security groups
- **Lookup Function**: Region-agnostic AMI selection
- **Conditional Expressions**: Environment-aware configurations
- **Merge Function**: Consistent tagging across resources

### **Infrastructure Best Practices**

- **Modularity**: Reusable, testable components
- **State Management**: Remote state with locking for team collaboration
- **Security**: Encrypted state files, IAM roles, security groups

## **📈 Improvements from Monolithic Code**

| Aspect                 | Before (Monolithic)    | After (Modular)                   |
| ---------------------- | ---------------------- | --------------------------------- |
| **Code Organization**  | 10+ files in root      | 7 modules with clear separation   |
| **Reusability**        | Low - code duplication | High - modules can be reused      |
| **Maintainability**    | Difficult to update    | Easy to modify individual modules |
| **Readability**        | Hard to navigate       | Clear structure with dependencies |
| **Team Collaboration** | State conflicts        | Remote state with locking         |
| **Scalability**        | Hard to add resources  | Easy to extend modules            |

## **📚 References**

1. [Terraform S3 Backend Documentation](https://www.terraform.io/docs/language/settings/backends/s3.html)
2. [Terraform Dynamic Blocks](https://www.terraform.io/docs/language/expressions/dynamic-blocks.html)
3. [Terraform Functions](https://www.terraform.io/docs/language/functions/index.html)
4. [Terraform Modules](https://www.terraform.io/docs/language/modules/index.html)

## **👨‍💻 Author**

**Brian Kipkirui Munyat**  
DevOps/Cloud Engineering  
Email: briankipkiruimunyat@gmail.com

---

## **📝 Appendix: Key File Links**

| File                                                           | Description                         |
| -------------------------------------------------------------- | ----------------------------------- |
| [main.tf](PBL/main.tf)                                         | Root module configuration           |
| [providers.tf](PBL/providers.tf)                               | Provider and backend settings       |
| [variables.tf](PBL/variables.tf)                               | Root variables                      |
| [terraform.tfvars](PBL/terraform.tfvars)                       | Variable values                     |
| [backend.tf](PBL/backend.tf)                                   | S3 and DynamoDB resources           |
| [outputs.tf](PBL/outputs.tf)                                   | Root outputs                        |
| [modules/network/main.tf](PBL/modules/network/main.tf)         | Network module                      |
| [modules/security/main.tf](PBL/modules/security/main.tf)       | Security module with dynamic blocks |
| [modules/compute/main.tf](PBL/modules/compute/main.tf)         | Compute module with lookup          |
| [modules/autoscaling/main.tf](PBL/modules/autoscaling/main.tf) | Autoscaling with conditionals       |
| [modules/alb/main.tf](PBL/modules/alb/main.tf)                 | Load balancer module                |
| [modules/efs/main.tf](PBL/modules/efs/main.tf)                 | EFS storage module                  |
| [modules/rds/main.tf](PBL/modules/rds/main.tf)                 | RDS database module                 |

---

_Last Updated: February 2026_  
_Terraform Version: 1.14.3_  
_AWS Provider Version: 6.28.0_
