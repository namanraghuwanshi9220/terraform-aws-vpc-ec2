# Terraform - AWS VPC + EC2

Provisions a two-tier VPC (public + private subnets across two AZs), a hardened
security group and an EC2 instance running Nginx.

## Architecture

```
                        Internet
                            |
                     [ Internet Gateway ]
                            |
        +-------------------+-------------------+
        |                                       |
  ap-south-1a                              ap-south-1b
  public  10.0.1.0/24                      public  10.0.2.0/24
  private 10.0.11.0/24                     private 10.0.12.0/24
        |                                       |
   [ EC2 + Nginx ]                        (reserved)
        |
   SG: 80/443 open, 22 restricted to allowed_ssh_cidr
```

## What this demonstrates

- VPC with DNS hostnames enabled and an internet gateway
- Public and private subnets spread across availability zones using `count` + `data.aws_availability_zones`
- Route table and explicit subnet associations
- Security group split into individual ingress/egress rules (no inline blocks)
- IMDSv2 enforced on the instance (`http_tokens = "required"`)
- Encrypted gp3 root volume
- `default_tags` so every resource is tagged consistently
- Variables with validation-friendly types, plus a `terraform.tfvars.example`

## Usage

```bash
cp terraform.tfvars.example terraform.tfvars
# edit allowed_ssh_cidr with your public IP
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Grab the public IP:

```bash
terraform output instance_public_ip
```

Destroy everything when done:

```bash
terraform destroy
```

## Notes

- No NAT gateway is created to keep the lab free-tier friendly. Add one plus a
  private route table if private subnets need outbound internet.
- State is local. For team use, move it to S3 with DynamoDB locking.

## Files

| File | Purpose |
|---|---|
| `versions.tf` | Terraform/provider constraints, default tags |
| `variables.tf` | Inputs |
| `vpc.tf` | VPC, subnets, IGW, route tables |
| `security-group.tf` | Security group and rules |
| `ec2.tf` | AMI lookup, instance, user data |
| `outputs.tf` | Useful values |
