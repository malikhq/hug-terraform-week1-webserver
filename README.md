# HUG Lagos/Ibadan Terraform Challenge — Week 1
## Project 1: Deploy a Basic Web Server on AWS

This project provisions a simple Nginx web server on AWS using modular Terraform.
It was built for the **HashiCorp User Group (HUG) Lagos/Ibadan Terraform Challenge**.

**Author:** Abdulmalik Ibikunle

---

## What gets provisioned

| Resource | Module |
|---|---|
| Custom VPC | `modules/vpc` |
| Public Subnet | `modules/vpc` |
| Internet Gateway | `modules/vpc` |
| Route Table + Route + Association | `modules/vpc` |
| Security Group (SSH 22, HTTP 80) | `modules/security` |
| EC2 Instance (Amazon Linux 2023) | `modules/compute` |

The EC2 instance boots with a `user_data` script that installs and starts Nginx,
then serves a small HTML page showing my name and the challenge title.

## Project structure

```
hug-terraform-challenge/
├── main.tf                      # Root module — wires the child modules together
├── variables.tf                 # Root input variables
├── outputs.tf                   # Root outputs (public IP, URL, etc.)
├── providers.tf                 # AWS provider + required_providers
├── terraform.tfvars.example     # Sample variable values — copy to terraform.tfvars
├── scripts/
│   └── user_data.sh.tpl         # Bootstrap script (installs Nginx, writes index.html)
└── modules/
    ├── vpc/                     # VPC, subnet, IGW, route table
    ├── security/                # Security group (22, 80)
    └── compute/                 # EC2 instance + AMI lookup
```

## Prerequisites

- An AWS account with programmatic access (Access Key ID + Secret Access Key)
- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.5.0
- AWS CLI configured (`aws configure`) or environment variables set:
  ```bash
  export AWS_ACCESS_KEY_ID="your-access-key"
  export AWS_SECRET_ACCESS_KEY="your-secret-key"
  export AWS_DEFAULT_REGION="eu-west-1"
  ```
- (Optional) An existing EC2 key pair if you want SSH access to the instance

## Deployment steps

1. **Clone the repo**
   ```bash
   git clone https://github.com/malikhq/hug-terraform-challenge.git
   cd hug-terraform-challenge
   ```

2. **Set your variables**
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```
   Edit `terraform.tfvars` and set your own `full_name`, `aws_region`,
   `availability_zone`, and (recommended) restrict `allowed_ssh_cidr` to your
   own IP instead of `0.0.0.0/0`.

3. **Initialize Terraform** (downloads the AWS provider and wires up the modules)
   ```bash
   terraform init
   ```

4. **Review the plan**
   ```bash
   terraform plan
   ```

5. **Apply**
   ```bash
   terraform apply
   ```
   Type `yes` when prompted.

6. **Grab the output**
   Terraform will print the instance's public IP and a ready-to-click URL, e.g.:
   ```
   web_url = "http://54.x.x.x"
   ```
   Open that URL in your browser — you should see the web page with your name
   and "HUG Lagos/Ibadan Terraform Challenge".

   It can take 30–60 seconds after `apply` finishes for `user_data` to install
   and start Nginx, so give it a moment before refreshing.

7. **Tear down** (avoid ongoing AWS charges)
   ```bash
   terraform destroy
   ```

## Notes on design decisions

- **Amazon Linux 2023** is used as the base AMI (looked up dynamically via
  `data "aws_ami"`, so it always resolves to the latest AL2023 image in the
  chosen region) — it ships with `dnf` and is a supported, minimal, well
  patched image for a lightweight web server.
- The `user_data` script is templated (`templatefile`) so the instance's
  `full_name` and `project_name` are injected from Terraform variables rather
  than hardcoded into the script.
- Resources are split into three modules (`vpc`, `security`, `compute`) to
  keep networking, access control, and compute concerns independent and
  reusable — this mirrors how I'd structure infra for a real workload rather
  than a single flat `main.tf`.
- `allowed_ssh_cidr` defaults to `0.0.0.0/0` for challenge convenience but
  should be locked down to a specific IP/32 in any real deployment.

## Deliverables checklist

- [x] Terraform code (this repo)
- [x] README with deployment instructions
- [ ] Screenshot of the webpage — add to `screenshots/webpage.png` after `terraform apply`
- [ ] Screenshot of the AWS Console showing the running instance — add to `screenshots/console.png`
- [ ] LinkedIn post tagging HUG Lagos and HUG Ibadan (draft below)

---

## LinkedIn post draft

> Just wrapped up Week 1 of the **HUG Lagos/Ibadan Terraform Challenge** 🚀
>
> The brief: provision a basic web server on AWS using Infrastructure as Code —
> custom VPC, public subnet, IGW, route table, a security group scoped to SSH
> and HTTP, and an EC2 instance bootstrapped to serve a simple Nginx page.
>
> Instead of one flat `main.tf`, I split the work into three Terraform modules —
> `vpc`, `security`, and `compute` — so networking, access control, and compute
> are each independently testable and reusable. The instance's `user_data` is
> templated with `templatefile()` so the HTML page content comes from Terraform
> variables rather than being hardcoded into the bootstrap script.
>
> Small project, but it's a good forcing function to practice the things that
> matter on real infra: module boundaries, dependency ordering (VPC → subnet →
> IGW → route table → SG → instance), and keeping secrets/config out of code
> via variables.
>
> Repo: [link]
>
> Thanks to **HUG Lagos** and **HUG Ibadan** for putting this challenge
> together — looking forward to Week 2.
>
> #Terraform #IaC #DevOps #AWS #HashiCorp #HUGLagos #HUGIbadan

(Edit freely to match your voice before posting — swap in the repo link and
your screenshots.)
