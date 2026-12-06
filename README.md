# Azure Terraform Landing Zone

[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Learning%20Project-blue)](#current-scope)

A modular Terraform learning project for organizing Azure infrastructure into reusable resource-level modules and environment configurations.

## Repository layout

```text
.
├── .github/
├── enviornments/
│   └── prod/
│       └── Terraform production environment configuration
└── resource_module ye saare bachhe hai/
    ├── azurerm_application_gateway/
    ├── azurerm_application_vm/
    ├── azurerm_database_vm/
    ├── azurerm_internal_load_balancer/
    ├── azurerm_network_interface/
    ├── azurerm_public_ip/
    ├── azurerm_resource_group/
    ├── azurerm_subnet/
    └── azurerm_virtual_network/
```

The existing folder names are preserved to avoid breaking relative module paths. A future cleanup can normalize the spelling and naming conventions after module references are updated together.

## Design intent

- Keep Azure resources encapsulated in child modules.
- Separate environment configuration from reusable resource definitions.
- Pass environment-specific values through Terraform variables.
- Keep secrets and state files outside source control.
- Review plans before applying changes to a subscription.

## Prerequisites

- Terraform CLI
- Azure CLI
- An Azure subscription with least-privilege deployment permissions
- A configured authentication method (managed identity or workload identity federation recommended)

## Validate the production environment

The environment directory currently uses the spelling `enviornments/prod`:

```bash
cd enviornments/prod
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
```

Run `terraform apply` only after reviewing the plan and confirming the target subscription.

## Security checklist

- Never commit service-principal secrets, passwords, private SSH keys or populated `.tfvars` files.
- Use an Azure Storage backend with restricted access for shared state.
- Apply NSG rules using least privilege.
- Avoid public management ports; prefer Azure Bastion or just-in-time access.
- Pin provider versions and commit the dependency lock file.
- Run Checkov and TFLint during pull-request validation.

## Current scope

This repository contains reusable module folders and a production environment configuration. Treat it as a learning/reference implementation until each module and the complete environment have been validated in a disposable Azure subscription. Folder names alone do not imply that every resource is currently wired into the root module.

## License

See [LICENSE](LICENSE).

## Security notice

A previously committed production tfvars file contained static VM administrator passwords. The tracked file has been removed and replaced with a sanitized `terraform.tfvars.example`. Because Git history may still contain the old values, rotate every password that may have been used by deployed VMs and consider a repository history rewrite before making this repository public. Keep populated tfvars files out of Git and use protected pipeline secrets or a secret manager.

## Validate locally

Run from `enviornments/prod`:

```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
terraform plan
```

Create a local `terraform.tfvars` from the example only after supplying unique credentials securely. Review the plan and confirm the target subscription before any apply.

## IaC scan status

The Terraform CI workflow runs Checkov as a non-blocking baseline. Review and remediate any reported findings before using this learning project in a production subscription. The automatic production apply workflow has been removed; deployment remains a deliberate manual process until OIDC, protected approvals and state controls are configured.
