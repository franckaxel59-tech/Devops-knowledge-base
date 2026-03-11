# 🧪 Terraform — Labs pratiques

> Ces labs utilisent le provider `local` et `random` (pas besoin de compte cloud) puis migrent vers AWS.

## Lab 01 — Premiers pas Terraform (sans cloud)

**Objectif :** comprendre le workflow init/plan/apply/destroy.

```bash
mkdir terraform-lab01 && cd terraform-lab01
```

**main.tf**
```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

resource "random_id" "app_id" {
  byte_length = 4
}

resource "local_file" "config" {
  filename = "${path.module}/output/config.txt"
  content  = <<-EOT
    App ID: ${random_id.app_id.hex}
    Generated: ${timestamp()}
    Environment: ${var.environment}
  EOT
}

variable "environment" {
  default = "dev"
}

output "app_id" {
  value = random_id.app_id.hex
}

output "config_path" {
  value = local_file.config.filename
}
```

```bash
# Workflow complet
terraform init          # Télécharge les providers
terraform fmt           # Formate le code
terraform validate      # Valide la syntaxe
terraform plan          # Voir ce qui va être créé
terraform apply         # Créer (tapez "yes")

# Vérifier
cat output/config.txt
cat terraform.tfstate   # Voir le state

# Modifier et réappliquer
# Changer var.environment = "prod" dans main.tf
terraform plan          # Voir ce qui va changer
terraform apply         # Appliquer

# Nettoyer
terraform destroy
```

---

## Lab 02 — Variables, Outputs, Locals

```bash
mkdir terraform-lab02 && cd terraform-lab02
```

**variables.tf**
```hcl
variable "project_name" {
  description = "Nom du projet"
  type        = string
}

variable "environment" {
  description = "Environnement"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Doit être dev, staging ou prod."
  }
}

variable "replicas" {
  description = "Nombre de replicas"
  type        = number
  default     = 1
}

variable "tags" {
  description = "Tags supplémentaires"
  type        = map(string)
  default     = {}
}
```

**locals.tf**
```hcl
locals {
  # Nom composé
  full_name = "${var.project_name}-${var.environment}"

  # Tags fusionnés
  common_tags = merge(var.tags, {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "terraform"
  })

  # Conditionnels
  is_production = var.environment == "prod"
  instance_type = local.is_production ? "t3.large" : "t3.micro"
}
```

**main.tf**
```hcl
resource "local_file" "env_config" {
  for_each = toset(["app", "db", "cache"])

  filename = "${path.module}/configs/${each.key}-${var.environment}.conf"
  content  = <<-EOT
    SERVICE=${each.key}
    ENVIRONMENT=${var.environment}
    FULL_NAME=${local.full_name}
    IS_PROD=${local.is_production}
  EOT
}
```

**outputs.tf**
```hcl
output "full_name" {
  value = local.full_name
}

output "config_files" {
  value = { for k, v in local_file.env_config : k => v.filename }
}

output "common_tags" {
  value = local.common_tags
}
```

**dev.tfvars**
```hcl
project_name = "monapp"
environment  = "dev"
replicas     = 1
tags = {
  Owner = "devops-team"
}
```

```bash
terraform init
terraform apply -var-file="dev.tfvars"
terraform output
terraform output config_files
```

---

## Lab 03 — Modules

**Objectif :** créer un module réutilisable.

```
terraform-lab03/
├── main.tf
├── variables.tf
└── modules/
    └── app_config/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

**modules/app_config/variables.tf**
```hcl
variable "app_name" {
  type = string
}
variable "environment" {
  type = string
}
variable "port" {
  type    = number
  default = 8080
}
variable "log_level" {
  type    = string
  default = "info"
}
```

**modules/app_config/main.tf**
```hcl
resource "local_file" "config" {
  filename = "${path.module}/../../output/${var.app_name}-${var.environment}.conf"
  content  = <<-EOT
    APP_NAME=${var.app_name}
    ENVIRONMENT=${var.environment}
    PORT=${var.port}
    LOG_LEVEL=${var.log_level}
  EOT
}
```

**modules/app_config/outputs.tf**
```hcl
output "config_path" {
  value = local_file.config.filename
}
```

**main.tf (racine)**
```hcl
module "api_dev" {
  source      = "./modules/app_config"
  app_name    = "api"
  environment = "dev"
  port        = 3000
  log_level   = "debug"
}

module "api_prod" {
  source      = "./modules/app_config"
  app_name    = "api"
  environment = "prod"
  port        = 3000
  log_level   = "warn"
}

module "frontend" {
  source      = "./modules/app_config"
  app_name    = "frontend"
  environment = "dev"
  port        = 80
}

output "all_configs" {
  value = {
    api_dev  = module.api_dev.config_path
    api_prod = module.api_prod.config_path
    frontend = module.frontend.config_path
  }
}
```

```bash
terraform init     # Initialise aussi les modules
terraform plan
terraform apply
```

---

## Lab 04 — State et Import

```bash
# Voir l'état actuel
terraform state list
terraform state show local_file.config

# Tester le drift : supprimer un fichier manuellement
rm output/api-dev.conf

# Plan détecte le drift
terraform plan    # → va recréer le fichier

# Refresher le state
terraform refresh

# Simuler un import (ressource créée hors Terraform)
# 1. Créer la ressource manuellement
echo "manual" > output/manual.conf

# 2. Déclarer la ressource dans Terraform
# resource "local_file" "manual" {
#   filename = "${path.module}/output/manual.conf"
#   content  = "manual"
# }

# 3. Importer
terraform import local_file.manual output/manual.conf

# 4. Vérifier
terraform state show local_file.manual
terraform plan    # Doit montrer "No changes"
```

---

## 🏆 Projet final Terraform

Crée une infrastructure complète sur AWS (Free Tier) :

```hcl
# Architecture cible :
# VPC → Subnet public + privé → EC2 (nginx) → RDS PostgreSQL
```

Avec :
- Module VPC réutilisable
- Variables pour dev/prod
- State sur S3 + DynamoDB locking
- Outputs utiles (IPs, endpoints)
- Fichiers .tfvars séparés par environnement
- Tags sur toutes les ressources

---

*Suivant : [Monitoring →](../../monitoring/)*
