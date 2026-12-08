# UserHub V1 - Persistent Security Infrastructure

This Terraform directory manages the persistent security resources used by UserHub V1.

Unlike the temporary VM deployment infrastructure, these resources are retained between practice sessions.

## Infrastructure Managed Here

- **Azure Resource Group:** `UserHub-Security`
- **Azure Key Vault:** `userhub-secrets-ibmax001`
- **Application secrets:**
  - `DB-PASSWORD`
  - `JWT-SECRET`

## Purpose

Azure Key Vault securely stores application credentials used by UserHub.

During Azure VM deployment, the VM uses its system-assigned managed identity to retrieve the required secrets from this Key Vault.

Access is controlled using Azure Role-Based Access Control (RBAC).

## Terraform State

This directory maintains its own independent Terraform state.

Its state is kept separate from the temporary VM deployment infrastructure located in:

- `../`

This separation allows the VM infrastructure to be destroyed after practice sessions without affecting the persistent Key Vault.

## Terraform Commands

Initialize Terraform:

```powershell
terraform init
```

Review the proposed infrastructure changes:

```powershell
terraform plan
```

Apply changes when required:

```powershell
terraform apply
```

## Important

**Do not run `terraform destroy` in this directory during routine project cleanup.**

The Key Vault and its resource group must remain available for future UserHub deployments.