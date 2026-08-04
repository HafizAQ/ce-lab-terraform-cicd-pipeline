# Lab M5.02 — Terraform CI/CD Pipeline

## Student Submission

**Repository:** [HafizAQ/ce-lab-terraform-cicd-pipeline](https://github.com/HafizAQ/ce-lab-terraform-cicd-pipeline)
**Activity type:** Individual
**Cloud provider:** AWS
**Terraform backend:** Amazon S3
**Deployment environment:** GitHub Environment `production`

---

## 1. Solution Overview

This lab implements a pull-request-based Terraform delivery pipeline with two separate GitHub Actions workflows:

1. **Continuous Integration (CI)** runs for pull requests targeting `main`.

   - Checks Terraform formatting.
   - Initializes the S3 backend.
   - Validates the configuration.
   - Generates a Terraform plan.
   - Publishes the plan result as a pull request comment.
2. **Continuous Deployment (CD)** runs only after code is merged or pushed to `main`.

   - Initializes Terraform.
   - Creates a deployment plan.
   - Applies the infrastructure automatically with `-auto-approve`.
   - Uses the protected GitHub Environment named `production`.

### Pipeline Architecture

```text
Feature branch
      │
      ▼
Pull Request ──► Terraform CI
                 ├── terraform fmt
                 ├── terraform init
                 ├── terraform validate
                 ├── terraform plan
                 └── PR plan comment
                          │
                          ▼
                    Review and merge
                          │
                          ▼
main branch ─────► Terraform CD
                   ├── production environment
                   ├── wait timer / approval gate
                   ├── terraform init
                   ├── terraform plan
                   └── terraform apply -auto-approve
                              │
                              ▼
                             AWS
```

---

## 2. Project Structure

The Terraform project and workflow directories were created as follows:

```bash
mkdir -p ~/Ironhack/Week5/LM5_02/m5-02-cicd/.github/workflows
cd ~/Ironhack/Week5/LM5_02/m5-02-cicd

touch main.tf variables.tf outputs.tf backend.tf terraform.tfvars .gitignore
touch .github/workflows/ci.yml .github/workflows/cd.yml
```

The final structure is:

```text
m5-02-cicd/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── .gitignore
├── backend.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars
└── variables.tf
└── screenshots
```

The `.gitignore` file prevents Terraform state, plans, local cache data, and the dependency lock file from being committed:

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfplan
.terraform.lock.hcl
```

> Note: In production repositories, teams often commit `.terraform.lock.hcl` to ensure repeatable provider versions. It was ignored here because the lab instructions explicitly requested it.

### Evidence

![Project structure](</home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/01-created-the project-structure.png>)

---

## 3. Remote State Backend

An S3 bucket was created for Terraform remote state:

```bash
aws s3api create-bucket \
  --bucket ce-bootcamp-tfstate-hafiz \
  --region us-east-1
```

Bucket versioning was enabled:

```bash
aws s3api put-bucket-versioning \
  --bucket ce-bootcamp-tfstate-hafiz \
  --versioning-configuration Status=Enabled
```

A DynamoDB table was also created as part of the lab setup:

```bash
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

The final `backend.tf` configuration is:

```hcl
terraform {
  backend "s3" {
    bucket       = "ce-bootcamp-tfstate-hafiz"
    key          = "m5-02-cicd/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
    encrypt      = true
  }
}
```

### Important Terraform Version Requirement

The S3 backend argument:

```hcl
use_lockfile = true
```

is not supported by Terraform `1.9.8`. The first workflow run failed during `terraform init` with:

```text
Error: Unsupported argument

on backend.tf line 7, in terraform:
7: use_lockfile = true

An argument named "use_lockfile" is not expected here.
```

The workflows were therefore corrected to use Terraform `1.13.1`, matching the lab specification:

```yaml
env:
  TF_VERSION: "1.13.1"
```

This change must be applied in both:

```text
.github/workflows/ci.yml
.github/workflows/cd.yml
```

> `use_lockfile` provides native S3 state locking. The created DynamoDB table is retained as lab evidence, but the shown backend uses S3 lockfiles rather than the legacy `dynamodb_table` backend argument.

### Evidence

![Remote backend resources](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/02-configured-the-remote-backend.png)

---

## 4. Terraform Infrastructure Configuration

### `variables.tf`

```hcl
variable "project_name" {
  description = "Project identifier"
  type        = string
  default     = "cicd-lab"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.1.0.0/16"
}

variable "public_subnet_cidrs" {
  description = "Public subnet CIDR blocks"
  type        = list(string)
  default     = ["10.1.1.0/24", "10.1.2.0/24"]
}

variable "private_subnet_cidrs" {
  description = "Private subnet CIDR blocks"
  type        = list(string)
  default     = ["10.1.11.0/24", "10.1.12.0/24"]
}
```

### `main.tf`

```hcl
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.project_name}-${var.environment}-vpc"
    Environment = var.environment
    ManagedBy   = "terraform"
    Pipeline    = "github-actions"
    CostCenter  = "engineering"
  }
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-public-${count.index + 1}"
    Tier = "Public"
  }
}

resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "${var.project_name}-private-${count.index + 1}"
    Tier = "Private"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project_name}-igw"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.project_name}-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  count          = length(var.public_subnet_cidrs)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}
```

### `outputs.tf`

```hcl
output "vpc_id" {
  description = "VPC identifier"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "VPC CIDR block"
  value       = aws_vpc.main.cidr_block
}

output "public_subnet_ids" {
  description = "Public subnet identifiers"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "Private subnet identifiers"
  value       = aws_subnet.private[*].id
}
```

### Infrastructure Created

| Resource            | Configuration                              |
| ------------------- | ------------------------------------------ |
| VPC                 | `10.1.0.0/16`                            |
| Public subnets      | `10.1.1.0/24`, `10.1.2.0/24`           |
| Private subnets     | `10.1.11.0/24`, `10.1.12.0/24`         |
| Availability Zones  | First two available AZs in`us-east-1`    |
| Internet Gateway    | Attached to the VPC                        |
| Public route        | `0.0.0.0/0` through the Internet Gateway |
| State storage       | Versioned and encrypted S3 backend         |
| Locking             | Native S3 lockfile                         |
| Cost allocation tag | `CostCenter = "engineering"`             |

### Evidence

![Terraform configuration](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/03-written-the-terraform-configuration.png)

---

## 5. Terraform CI Workflow

The CI workflow is stored in `.github/workflows/ci.yml`.

```yaml
name: Terraform CI

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read
  pull-requests: write

env:
  TF_VERSION: "1.13.1"
  AWS_REGION: "us-east-1"

jobs:
  terraform-ci:
    name: Format · Validate · Plan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Format Check
        id: fmt
        run: terraform fmt -check -recursive

      - name: Terraform Init
        run: terraform init
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Terraform Validate
        id: validate
        run: terraform validate -no-color

      - name: Terraform Plan
        id: plan
        run: terraform plan -input=false -no-color -out=tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Post Plan to PR
        uses: actions/github-script@v7
        if: github.event_name == 'pull_request'
        with:
          script: |
            const plan = `${{ steps.plan.outputs.stdout }}`;
            const truncated = plan.length > 60000
              ? plan.substring(0, 60000) + "\n\n... (truncated)"
              : plan;

            const body = `### Terraform Plan Result
            \`\`\`hcl
            ${truncated}
            \`\`\`
            *Pushed by @${{ github.actor }} · Workflow: \`${{ github.workflow }}\`*`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: body
            });
```

### CI Behaviour

- Trigger: pull requests targeting `main`.
- Repository content permission: read-only.
- Pull request permission: write, required to post the plan comment.
- Plan is generated without interactive input.
- The saved plan file is named `tfplan`.
- Very large plan comments are truncated before posting.

### Evidence

The supplied screenshot captures the initial workflow configuration before the Terraform version correction. The final workflow must use `TF_VERSION: "1.13.1"`.

![Terraform CI workflow](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/04-Built-the-ci-workflow.png)

---

## 6. Terraform CD Workflow

The CD workflow is stored in `.github/workflows/cd.yml`.

```yaml
name: Terraform CD

on:
  push:
    branches:
      - main

permissions:
  contents: read

env:
  TF_VERSION: "1.13.1"
  AWS_REGION: "us-east-1"

jobs:
  terraform-apply:
    name: Deploy Infrastructure
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Init
        run: terraform init
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Terraform Plan
        run: terraform plan -input=false -no-color
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Terraform Apply
        run: terraform apply -auto-approve -input=false -no-color
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### CD Behaviour

- Trigger: push to `main`.
- The job is associated with the `production` GitHub Environment.
- Deployment protection rules are evaluated before the job starts.
- Terraform apply runs non-interactively with `-auto-approve`.
- The workflow does not run directly on feature branch pushes.

### Evidence

The supplied screenshot captures the initial workflow configuration before the Terraform version correction. The final workflow must use `TF_VERSION: "1.13.1"`.

![Terraform CD workflow](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/05-Built-the-cd-workflow.png)

---

## 7. Repository and GitHub Secrets

The repository was created and the project was pushed with GitHub CLI:

```bash
gh repo create ce-lab-terraform-cicd-pipeline \
  --public \
  --source=. \
  --push
```

Repository:

```text
https://github.com/HafizAQ/ce-lab-terraform-cicd-pipeline
```

AWS credentials were configured as GitHub Actions secrets:

```bash
gh secret set AWS_ACCESS_KEY_ID --body "$AWS_ACCESS_KEY_ID"
gh secret set AWS_SECRET_ACCESS_KEY --body "$AWS_SECRET_ACCESS_KEY"
```

The workflow references them securely:

```yaml
AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

Secrets are masked by GitHub Actions and are not committed to the repository.

### Evidence

![Repository and secrets](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/06-created-the-repository-and-configured-secrets.png)

---

## 8. GitHub Production Environment

The `production` environment was configured through GitHub CLI:

```bash
gh api repos/HafizAQ/ce-lab-terraform-cicd-pipeline/environments/production \
  --method PUT \
  --field wait_timer=5
```

The API response confirmed:

```json
{
  "name": "production",
  "can_admins_bypass": true,
  "protection_rules": [
    {
      "type": "wait_timer",
      "wait_timer": 5
    }
  ]
}
```

This environment is referenced by the deployment job:

```yaml
environment: production
```

The five-minute timer acts as a deployment safety gate and creates an auditable deployment record.

### Evidence

![Production environment](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/07-configured-the-github-environment.png)

---

## 9. Full CI/CD Test

A feature branch was created:

```bash
git checkout -b feature/add-cost-center-tag
```

The following VPC tag was added:

```hcl
CostCenter = "engineering"
```

The change was committed and pushed:

```bash
git add .
git commit -m "Add CostCenter tag to VPC"
git push -u origin feature/add-cost-center-tag
```

A pull request was opened:

```bash
gh pr create \
  --title "Add CostCenter tag to VPC" \
  --body "Adds cost allocation tag to the VPC resource for FinOps tracking."
```

Created pull request:

```text
https://github.com/HafizAQ/ce-lab-terraform-cicd-pipeline/pull/1
```

### Observed Flow

1. The feature branch triggered the **Terraform CI** workflow through pull request `#1`.
2. Terraform formatting, initialization, validation, and planning completed.
3. The pull request was merged to `main`.
4. The merge triggered the **Terraform CD** workflow.
5. The `production` environment wait timer was applied.
6. Terraform completed the deployment successfully.

The GitHub Actions page shows both workflows with successful status:

- **Terraform CI:** `Add CostCenter tag to VPC`
- **Terraform CD:** `Add CostCenter tag to VPC (#1)`

### Evidence

![Successful CI and CD workflows](/home/hquddus/Ironhack/Week5/LM5_02/m5-02-cicd/screenshots/08-tested-the-full-ci-cd-flow.png)

---

## 10. Troubleshooting Record

### Error Encountered

The first pull request check failed at `terraform init`:

```text
Error: Unsupported argument

on backend.tf line 7, in terraform:
7: use_lockfile = true

An argument named "use_lockfile" is not expected here.
```

### Root Cause

Both workflow screenshots initially showed:

```yaml
TF_VERSION: "1.9.8"
```

That Terraform version does not recognize the S3 backend's `use_lockfile` argument.

### Resolution

Both workflow files were updated to:

```yaml
TF_VERSION: "1.13.1"
```

The Terraform configuration was also aligned with the backend feature:

```hcl
required_version = ">= 1.10.0"
```

The correction was committed to the pull request branch and pushed:

```bash
git add .github/workflows/ci.yml .github/workflows/cd.yml main.tf
git commit -m "Upgrade Terraform for S3 state locking"
git push
```

The existing pull request updated automatically and GitHub Actions reran successfully.

---

## 11. Validation Against Success Criteria

| Success criterion                       | Result | Evidence                            |
| --------------------------------------- | -----: | ----------------------------------- |
| CI workflow triggers on pull requests   | Passed | Terraform CI run on PR`#1`        |
| Terraform formatting is checked         | Passed | `terraform fmt -check -recursive` |
| Terraform configuration is validated    | Passed | `terraform validate -no-color`    |
| Terraform plan is generated             | Passed | `terraform plan -out=tfplan`      |
| Plan is configured to post to PR        | Passed | `actions/github-script@v7` step   |
| CD workflow triggers only on`main`    | Passed | `push.branches: main`             |
| Apply uses`-auto-approve`             | Passed | CD apply command                    |
| GitHub`production` environment exists | Passed | Environment API output              |
| Deployment protection configured        | Passed | Five-minute wait timer              |
| CI and CD complete successfully         | Passed | Both workflow runs are green        |

---

## 12. Security and Operational Notes

- AWS access keys are stored only as encrypted GitHub repository secrets.
- Terraform state is stored remotely in S3 rather than in the Git repository.
- S3 bucket versioning protects against accidental state overwrites.
- Backend encryption is enabled.
- State locking prevents concurrent Terraform operations.
- Feature changes are reviewed through pull requests before deployment.
- The production environment creates a deployment gate and audit trail.
- In a production organization, GitHub OIDC with an AWS IAM role should be preferred over long-lived access keys.

---

## 13. Final Result

The completed repository contains:

- Terraform code for a VPC.
- Two public subnets.
- Two private subnets.
- An Internet Gateway.
- A public route table.
- An encrypted and versioned S3 state backend.
- Separate CI and CD GitHub Actions workflows.
- Pull-request plan generation and comment logic.
- Automatic apply after merge to `main`.
- A protected `production` GitHub Environment.
- A successful end-to-end test using the `CostCenter` tag change.

The solution satisfies the core learning objectives of Lab M5.02 and demonstrates a complete Terraform pull-request and deployment workflow.
