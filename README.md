# Day 1 — Terraform Foundations

> IaC fundamentals, Terraform CLI commands, and HCL syntax.

## 📚 Topics Covered

| # | Topic | Topic Folder |
|---|-------|--------------|
| 1 | Infrastructure as Code (IaC) Basics | [`/topics/01-iac-basics`](../topics/01-iac-basics) |
| 2 | Terraform Command Basics | [`/topics/02-command-basics`](../topics/02-command-basics) |
| 3 | HCL — Configuration Language Syntax | [`/topics/03-hcl-syntax`](../topics/03-hcl-syntax) |

## 🎯 Today's Learning Goal

Understand **why** IaC matters, learn the **5 core Terraform commands**, and get comfortable with **HCL syntax**.

## 💻 Today's Demo

A minimal working `main.tf` that creates an Azure resource group — touching all 3 of today's topics.

### File: `main.tf`

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.85"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "day01" {
  name     = "rg-terraform-day01"
  location = "East US"

  tags = {
    series = "30-days-of-terraform"
    day    = "01"
  }
}
```

### Run It

```bash
az login
az account set --subscription "<your-subscription-id>"

terraform init
terraform validate
terraform plan
terraform apply
# verify in Azure portal...
terraform destroy
```

## 🧠 Key Takeaways

- **Declarative > Imperative**: describe the end state, not the steps
- **`plan` before `apply`** — always
- **HCL grammar is just**: `block "label" "name" { argument = value }`
- **Always `destroy`** at the end of a learning session

## 📝 Full Notes

- 📖 [Medium article](./medium.md)
- 💼 [LinkedIn post](./linkedin.md)

## 🔗 Navigation

⬅️ [Master README](../README.md) | ➡️ [Day 2](../day-02)
