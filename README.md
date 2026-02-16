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

## **🔍 Why Remote State Management?**

Before diving into the implementation, it's crucial to understand **why** we need remote state management with S3 and DynamoDB:

### **Problems with Local State Files**

| Problem                     | Description                              | Impact                                          |
| --------------------------- | ---------------------------------------- | ----------------------------------------------- |
| **Single Point of Failure** | State file stored locally on one machine | If laptop crashes, state is lost                |
| **Team Collaboration**      | State file cannot be shared              | Team members work with different state versions |
| **State Corruption**        | No backup or version history             | Mistakes cannot be rolled back                  |
| **Concurrent Operations**   | No locking mechanism                     | Multiple users can corrupt state simultaneously |
| **Security**                | Sensitive data in plain text             | Passwords and secrets exposed locally           |

### **How Remote State Solves These Problems**

| Solution              | Implementation                      | Benefit                                       |
| --------------------- | ----------------------------------- | --------------------------------------------- |
| **Central Storage**   | S3 bucket stores state file         | Accessible by entire team, durable storage    |
| **State Versioning**  | S3 versioning enabled               | Rollback to any previous state version        |
| **State Locking**     | DynamoDB table with LockID          | Prevents concurrent modifications             |
| **Encryption**        | S3 server-side encryption           | Protects sensitive data at rest               |
| **Disaster Recovery** | Cross-region replication (optional) | Infrastructure state survives region failures |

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

## **🚀 Implementation Process**

### **Phase 1: Setting Up Remote State Management with S3 and DynamoDB**

#### **Why S3 for State Storage?**

Amazon S3 was chosen as the backend for several critical reasons:

| Reason                       | Explanation                                                |
| ---------------------------- | ---------------------------------------------------------- |
| **Durability**               | 99.999999999% durability (11 9's) - virtually no data loss |
| **Versioning**               | Automatic versioning tracks all state changes              |
| **Encryption**               | Server-side encryption protects sensitive data             |
| **Access Control**           | IAM policies and bucket policies control access            |
| **Cross-Region Replication** | Can replicate state to another region for DR               |
| **Cost-Effective**           | Low cost per GB stored                                     |

#### **Why DynamoDB for State Locking?**

DynamoDB was selected for state locking because:

| Reason                | Explanation                                           |
| --------------------- | ----------------------------------------------------- |
| **Consistency**       | Strongly consistent reads ensure accurate lock status |
| **Atomic Operations** | Conditional writes prevent race conditions            |
| **Serverless**        | PAY_PER_REQUEST billing - no idle cost                |
| **Low Latency**       | Millisecond response times for lock operations        |
| **TTL Support**       | Automatic cleanup of expired locks                    |
| **Global Tables**     | Can support distributed teams across regions          |

#### **Step 1: Create the Backend Resources** ([backend.tf](PBL/backend.tf))

The first step was creating the infrastructure that will store our Terraform state:

```terraform
# S3 Bucket for Terraform State
resource "aws_s3_bucket" "terraform_state" {
  bucket = "brian-dev-terraform-state-unique-name"  # Must be globally unique
  tags = {
    Name        = "terraform-state-bucket"
    Environment = "production"
    Managed-By  = "Terraform"
  }
}

# WHY: Enable versioning to track all state changes and allow rollbacks
resource "aws_s3_bucket_versioning" "terraform_state_versioning" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"  # Tracks every state change
  }
}

# WHY: Encrypt state file to protect sensitive data (passwords, keys, etc.)
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state_encryption" {
  bucket = aws_s3_bucket.terraform_state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"  # AES-256 encryption at rest
    }
  }
}

# WHY: Block public access - state files contain secrets!
resource "aws_s3_bucket_public_access_block" "terraform_state_block" {
  bucket = aws_s3_bucket.terraform_state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# WHY: DynamoDB table for state locking to prevent concurrent modifications
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"  # Serverless, pay only when used
  hash_key     = "LockID"            # Partition key for lock records

  attribute {
    name = "LockID"
    type = "S"  # String type for LockID
  }

  # WHY: Point-in-time recovery protects against accidental deletion
  point_in_time_recovery {
    enabled = true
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
_Caption: S3 bucket created to store Terraform state file remotely_

**Screenshot 2**: S3 Bucket Versioning Showing State File History  
![S3 Bucket Versions](screenshots/s3_bucket_terraform.tstate_versions_dashboard.png)
_Caption: S3 versioning enabled - notice multiple versions of terraform.tfstate showing complete history_

**Screenshot 3**: DynamoDB Table for State Locking  
![DynamoDB Console](screenshots/dynamodb_table_console.png)
_Caption: DynamoDB table "terraform-locks" with LockID as partition key for state locking_

#### **Step 2: Apply Backend Resources First**

```bash
# Apply only the backend resources first (before configuring backend)
terraform apply -target=aws_s3_bucket.terraform_state -target=aws_dynamodb_table.terraform_locks -auto-approve
```

**Why apply separately?** Terraform needs these resources to exist before it can configure them as a backend.

#### **Step 3: Configure the Backend in providers.tf** ([providers.tf](PBL/providers.tf))

```terraform
terraform {
  required_version = ">= 1.0"

  # WHY: Configure S3 as the remote backend for state storage
  backend "s3" {
    bucket         = "brian-dev-terraform-state-unique-name"  # Must match bucket created above
    key            = "terraform.tfstate"                      # Path within bucket
    region         = "us-east-1"                               # Bucket region
    dynamodb_table = "terraform-locks"                         # Locking table
    encrypt        = true                                       # Encrypt state file

    # WHY: These settings ensure state integrity
    # - bucket: Where state is stored
    # - key: Organizes state files (useful for multiple projects)
    # - dynamodb_table: Prevents concurrent operations
    # - encrypt: Protects sensitive data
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

#### **Step 4: Migrate State to S3**

```bash
# WHY: -migrate-state copies existing local state to S3
terraform init -migrate-state
```

**What happens during migration:**

1. Terraform reads local `terraform.tfstate`
2. Acquires a lock in DynamoDB
3. Uploads state to S3
4. Updates local configuration to use remote backend
5. Releases the lock

**Screenshot 4**: Terraform init migration prompt

```
Initializing the backend...
Do you want to copy existing state to the new backend?
  Pre-existing state was found while migrating the previous "local" backend to the
  newly configured "s3" backend. Enter "yes" to copy this state to the new "s3" backend.

  Enter a value: yes
```

#### **Step 5: Verify State Locking in Action**

**Screenshot 5**: Testing DynamoDB Locking

```bash
# Terminal 1 - Start a long-running operation
terraform plan

# Terminal 2 - Attempt another operation while first is running
terraform plan
```

**Expected output in Terminal 2:**

```
╷
│ Error: Error acquiring the state lock
│
│ Error message: ConditionalCheckFailedException: The conditional request failed
│
│ Lock Info:
│   ID:        12345678-1234-1234-1234-123456789012
│   Path:      brian-dev-terraform-state-unique-name/terraform.tfstate
│   Operation: OperationTypePlan
│   Who:       brian@DESKTOP
│   Version:   1.14.3
│   Created:   2026-02-16 12:00:00
```

**Why this is important:**

- Prevents two team members from running Terraform simultaneously
- Avoids state corruption from concurrent writes
- Shows who has the lock and what operation they're performing

### **Phase 2: Understanding the Modular Structure**

After establishing remote state management, we refactored the monolithic code into modules. Each module serves a specific purpose:

| Module          | Purpose            | Key Features                                 |
| --------------- | ------------------ | -------------------------------------------- |
| **network**     | VPC infrastructure | Subnets, IGW, NAT, route tables              |
| **security**    | Network security   | Security groups with dynamic blocks          |
| **compute**     | EC2 configurations | Launch templates with lookup function        |
| **autoscaling** | Scaling groups     | Conditional expressions, SNS notifications   |
| **alb**         | Load balancing     | External/internal ALBs, target groups        |
| **efs**         | Shared storage     | KMS encryption, mount targets, access points |
| **rds**         | Database           | MySQL, subnet groups, encryption             |

### **Phase 3: Network Module** ([modules/network/main.tf](PBL/modules/network/main.tf))

The network module creates all networking infrastructure:

```terraform
# Get list of availability zones dynamically
data "aws_availability_zones" "available" {
  state = "available"
}

# Create VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = var.enable_dns_support
  enable_dns_hostnames = var.enable_dns_hostnames

  tags = merge(
    var.tags,
    {
      Name = format("%s-VPC", var.name)
    },
  )
}

# WHY: Dynamic subnet creation using cidrsubnet()
# This automatically calculates CIDR blocks without manual calculation
resource "aws_subnet" "public" {
  count                   = var.preferred_number_of_public_subnets
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 4, count.index)
  map_public_ip_on_launch = true
  availability_zone       = var.azs[count.index]

  tags = merge(
    var.tags,
    {
      Name = format("%s-PublicSubnet-%s", var.name, count.index)
    },
  )
}
```

### **Phase 4: Security Module with Dynamic Blocks** ([modules/security/main.tf](PBL/modules/security/main.tf))

The security module showcases dynamic blocks to reduce code duplication:

```terraform
# WHY: Dynamic blocks eliminate repetitive ingress rule definitions
# Instead of writing each ingress rule separately, we define them as variables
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

### **Phase 5: Compute Module with Map & Lookup** ([modules/compute/main.tf](PBL/modules/compute/main.tf))

The compute module uses map and lookup functions for region-agnostic AMI selection:

```terraform
# WHY: Map variable stores AMI IDs for different regions
variable "amis" {
  type = map(string)
  default = {
    us-east-1 = "ami-0c7217cdde317cfec"  # Ubuntu 20.04 in Virginia
    us-west-1 = "ami-0f562d4b341f5b5d8"  # Ubuntu 20.04 in N. California
    eu-central-1 = "ami-0b0af3577fe5e3532"  # Ubuntu 20.04 in Frankfurt
  }
}

# WHY: Lookup function dynamically selects AMI based on region
# This makes the code portable across regions without changes
locals {
  ami_id = var.ami != null ? var.ami : lookup(var.amis_map, var.region, var.amis_map["us-east-1"])
}

# Launch Template using dynamic AMI
resource "aws_launch_template" "bastion" {
  name_prefix   = "${var.name}-bastion-"
  image_id      = local.ami_id  # Dynamically selected AMI
  instance_type = var.instance_type
  key_name      = var.key_name

  vpc_security_group_ids = [var.bastion_sg_id]
  iam_instance_profile {
    name = var.iam_instance_profile
  }
  user_data = filebase64("${path.module}/../../user-data/bastion.sh")
}
```

### **Phase 6: Autoscaling Module with Conditional Expressions** ([modules/autoscaling/main.tf](PBL/modules/autoscaling/main.tf))

```terraform
# WHY: Conditional expressions allow environment-specific configurations
# Production gets more instances, dev/staging get fewer
resource "aws_autoscaling_group" "wordpress" {
  count = var.create_wordpress_asg ? 1 : 0  # Conditional creation

  name                = "${var.name}-wordpress-asg"
  vpc_zone_identifier = var.private_subnet_ids
  target_group_arns   = var.wordpress_target_group_arns

  # Conditional sizing based on environment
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

### **Phase 7: Root Module Integration** ([main.tf](PBL/main.tf))

The root module orchestrates all child modules:

```terraform
# WHY: Modules promote reusability and separation of concerns
# Each team member can work on different modules simultaneously

module "network" {
  source = "./modules/network"
  # ... network configuration
}

module "security" {
  source = "./modules/security"
  vpc_id = module.network.vpc_id  # Reference outputs from network module
  # ... security configuration
}

module "compute" {
  source = "./modules/compute"
  # ... compute configuration
  depends_on = [module.security]  # Explicit dependency
}

# IAM resources in root module (shared across modules)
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

resource "aws_iam_instance_profile" "ec2_instance_profile" {
  name = "${var.name}-ec2-instance-profile"
  role = aws_iam_role.ec2_instance_role.name
}
```

## **📊 Resource Inventory**

| Component       | Resource Type       | Count   | Purpose                               |
| --------------- | ------------------- | ------- | ------------------------------------- |
| **Backend**     | S3 Bucket           | 1       | Remote state storage                  |
| **Backend**     | DynamoDB Table      | 1       | State locking                         |
| **Network**     | VPC                 | 1       | Virtual Private Cloud                 |
| **Network**     | Public Subnets      | 2       | Internet-facing resources             |
| **Network**     | Private Subnets     | 4       | Internal resources                    |
| **Network**     | Internet Gateway    | 1       | Internet access                       |
| **Network**     | NAT Gateway         | 1       | Outbound internet for private subnets |
| **Network**     | Route Tables        | 2       | Network routing                       |
| **Network**     | Elastic IP          | 1       | NAT Gateway IP                        |
| **Security**    | Security Groups     | 7       | Network security                      |
| **IAM**         | Roles & Policies    | 3       | EC2 permissions                       |
| **Compute**     | Launch Templates    | 4       | Instance configurations               |
| **Autoscaling** | Auto Scaling Groups | 4       | Scalable compute                      |
| **Autoscaling** | SNS Topic           | 1       | Scaling notifications                 |
| **ALB**         | Load Balancers      | 2       | Traffic distribution                  |
| **ALB**         | Target Groups       | 3       | Load balancing targets                |
| **ALB**         | Listeners           | 2       | Request routing                       |
| **Storage**     | KMS Key             | 1       | Encryption                            |
| **Storage**     | EFS                 | 1       | Shared file storage                   |
| **Storage**     | EFS Mount Targets   | 2       | EFS access points                     |
| **Storage**     | EFS Access Points   | 2       | Application-specific EFS paths        |
| **Database**    | RDS MySQL           | 1       | Managed database                      |
| **Database**    | DB Subnet Group     | 1       | RDS subnet placement                  |
| **TOTAL**       |                     | **~68** |                                       |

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
# Edit terraform.tfvars with your values:
# - region: your AWS region
# - keypair: your SSH key name
# - master-username/password: RDS credentials

# 3. First, create backend resources (S3 & DynamoDB)
terraform apply -target=aws_s3_bucket.terraform_state -target=aws_dynamodb_table.terraform_locks -auto-approve

# 4. Initialize Terraform with backend migration
terraform init -migrate-state

# 5. Format and validate code
terraform fmt -recursive
terraform validate

# 6. Review the plan
terraform plan

# 7. Apply the infrastructure
terraform apply

# 8. View outputs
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

## **📸 Screenshots with Explanations**

### **Backend Configuration Screenshots**

| Screenshot                                                                    | Description                                                                                                                           | Why It Matters                                                                                                                               |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ![S3 Bucket](screenshots/s3_bucket_console_terraform.tstate.png)              | **S3 Bucket with State File**<br>Shows the S3 bucket `brian-dev-terraform-state-unique-name` containing the `terraform.tfstate` file. | This confirms remote state is working. The state file is no longer local but stored centrally in AWS, accessible to the entire team.         |
| ![S3 Versions](screenshots/s3_bucket_terraform.tstate_versions_dashboard.png) | **S3 Versioning History**<br>Multiple versions of terraform.tfstate are visible, each representing a state change.                    | Versioning enables rollback to any previous infrastructure state. If a change breaks something, we can revert to a working state.            |
| ![DynamoDB](screenshots/dynamodb_table_console.png)                           | **DynamoDB Locking Table**<br>The `terraform-locks` table with LockID partition key.                                                  | This table prevents concurrent Terraform operations. When someone runs Terraform, a lock entry appears here, blocking others until complete. |

## **⚠️ Challenges & Solutions**

### **Challenge 1: State Migration**

**Issue**: Terraform version mismatch between lock file and configuration
**Solution**: Used `terraform init -upgrade` to align provider versions

### **Challenge 2: Module Dependencies**

**Issue**: Modules referencing outputs from other modules before creation
**Solution**: Proper module ordering and output references with explicit `depends_on` where needed

### **Challenge 3: Security Group Circular Dependencies**

**Issue**: Security groups referencing each other causing dependency cycles
**Solution**: Used `aws_security_group_rule` resources to break circular dependencies

## **🎓 Learning Outcomes**

### **Remote State Management**

- **Centralization**: All team members work with the same state
- **History**: Versioning provides audit trail and rollback capability
- **Safety**: Locking prevents corruption from concurrent operations
- **Security**: Encryption protects sensitive data in state files

### **Networking Concepts**

- **CIDR Calculation**: `cidrsubnet()` automatically calculates subnet ranges
- **NAT vs Internet Gateway**: NAT for outbound-only access, IGW for bidirectional
- **Route Tables**: Control traffic flow between subnets and internet

### **Terraform Advanced Features**

- **Dynamic Blocks**: Reduce code duplication in security groups
- **Lookup Function**: Region-agnostic AMI selection
- **Conditional Expressions**: Environment-aware configurations
- **Merge Function**: Consistent tagging across all resources
- **Count vs For_Each**: When to use each for resource creation

### **Infrastructure Best Practices**

- **Modularity**: Reusable, testable components
- **Separation of Concerns**: Each module has a single responsibility
- **Explicit Dependencies**: Clear resource creation order
- **Tagging Strategy**: Consistent tags for cost tracking and management

## **📈 Improvements from Monolithic Code**

| Aspect                 | Before (Monolithic)     | After (Modular)                     | Benefit                      |
| ---------------------- | ----------------------- | ----------------------------------- | ---------------------------- |
| **Code Organization**  | 10+ files in root       | 7 modules with clear separation     | Easy to navigate             |
| **Reusability**        | Low - code duplication  | High - modules can be reused        | Save time on future projects |
| **Maintainability**    | Difficult to update     | Easy to modify individual modules   | Lower maintenance cost       |
| **Readability**        | Hard to understand flow | Clear dependencies and structure    | Faster onboarding            |
| **Team Collaboration** | State conflicts         | Remote state with locking           | Parallel work possible       |
| **Scalability**        | Hard to add resources   | Easy to extend modules              | Future-proof                 |
| **Testing**            | Difficult to test       | Modules can be tested independently | Higher quality               |

## **📚 References**

1. [Terraform S3 Backend Documentation](https://www.terraform.io/docs/language/settings/backends/s3.html)
2. [Terraform State Locking](https://www.terraform.io/docs/language/state/locking.html)
3. [Terraform Dynamic Blocks](https://www.terraform.io/docs/language/expressions/dynamic-blocks.html)
4. [Terraform Functions](https://www.terraform.io/docs/language/functions/index.html)
5. [Terraform Modules](https://www.terraform.io/docs/language/modules/index.html)
6. [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## **👨‍💻 Author**

**Brian Kipkirui Munyat**  
DevOps/Cloud Engineering Student  
Email: briankipkiruimunyat@gmail.com

---

## **📝 Appendix: Key File Links**

| File                                                           | Description                 | Key Concepts Demonstrated                  |
| -------------------------------------------------------------- | --------------------------- | ------------------------------------------ |
| [backend.tf](PBL/backend.tf)                                   | S3 and DynamoDB resources   | Remote state, locking, encryption          |
| [providers.tf](PBL/providers.tf)                               | Provider and backend config | Backend configuration, provider versioning |
| [main.tf](PBL/main.tf)                                         | Root module configuration   | Module orchestration, IAM resources        |
| [variables.tf](PBL/variables.tf)                               | Root variables              | Variable declarations, type constraints    |
| [terraform.tfvars](PBL/terraform.tfvars)                       | Variable values             | Environment-specific configuration         |
| [modules/network/main.tf](PBL/modules/network/main.tf)         | Network module              | VPC, subnets, CIDR calculation             |
| [modules/security/main.tf](PBL/modules/security/main.tf)       | Security module             | Dynamic blocks, security group rules       |
| [modules/compute/main.tf](PBL/modules/compute/main.tf)         | Compute module              | Map/lookup functions, launch templates     |
| [modules/autoscaling/main.tf](PBL/modules/autoscaling/main.tf) | Autoscaling module          | Conditional expressions, SNS               |
| [modules/alb/main.tf](PBL/modules/alb/main.tf)                 | ALB module                  | Load balancers, target groups              |
| [modules/efs/main.tf](PBL/modules/efs/main.tf)                 | EFS module                  | KMS encryption, mount targets              |
| [modules/rds/main.tf](PBL/modules/rds/main.tf)                 | RDS module                  | Database, subnet groups                    |
| [user-data/bastion.sh](PBL/user-data/bastion.sh)               | Bastion bootstrap           | EC2 user data scripts                      |
| [user-data/nginx.sh](PBL/user-data/nginx.sh)                   | Nginx bootstrap             | Reverse proxy configuration                |
| [user-data/wordpress.sh](PBL/user-data/wordpress.sh)           | WordPress bootstrap         | Web server setup                           |
| [user-data/tooling.sh](PBL/user-data/tooling.sh)               | Tooling bootstrap           | Application deployment                     |

---

## **🎯 Summary**

This project successfully demonstrates the transformation of monolithic Terraform code into a production-ready, modular infrastructure with:

✅ **Enterprise-grade state management** using S3 and DynamoDB  
✅ **Team collaboration features** with state locking and versioning  
✅ **Reusable modules** for all infrastructure components  
✅ **Advanced Terraform patterns** including dynamic blocks, lookup functions, and conditionals  
✅ **Comprehensive security** with encryption, IAM roles, and security groups  
✅ **Scalable architecture** with Auto Scaling Groups and load balancers

The infrastructure is now:

- **Maintainable**: Each component is isolated in its own module
- **Collaborative**: Multiple team members can work simultaneously
- **Auditable**: Complete state history in S3 with versioning
- **Secure**: Encrypted state files and proper IAM roles
- **Cost-effective**: PAY_PER_REQUEST for DynamoDB, proper resource sizing

---

_Last Updated: February 16, 2026_  
_Terraform Version: 1.14.3_  
_AWS Provider Version: 6.28.0_
