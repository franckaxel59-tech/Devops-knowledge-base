# 🏗️ Terraform — Théorie complète

## Table des matières
1. [C'est quoi Terraform ?](#1-cest-quoi-terraform-)
2. [Concepts fondamentaux](#2-concepts-fondamentaux)
3. [Syntaxe HCL](#3-syntaxe-hcl)
4. [Providers](#4-providers)
5. [Resources](#5-resources)
6. [Variables et Outputs](#6-variables-et-outputs)
7. [State](#7-le-state)
8. [Modules](#8-modules)
9. [Workflow Terraform](#9-workflow-terraform)
10. [Bonnes pratiques](#10-bonnes-pratiques)

---

## 1. C'est quoi Terraform ?

Terraform est un outil d'**Infrastructure as Code (IaC)** créé par HashiCorp. Il permet de provisionner et gérer une infrastructure (cloud, on-prem, SaaS) via des fichiers de configuration déclaratifs.

### Sans IaC vs Avec Terraform

```
Sans IaC                           Avec Terraform
──────────────────────────────────────────────────────
Clic dans la console AWS           → Code versionné dans Git
Configuration manuelle             → Reproductible à l'infini
"Snowflake servers"                → Infrastructure idempotente
Rollback impossible                → terraform destroy + reapply
Pas de revue de code               → Pull Request comme du code
```

### Terraform vs Ansible

```
Terraform                          Ansible
──────────────────────────────────────────────────────
Provisionner l'infra               Configurer l'infra
(créer VMs, réseaux, DB)           (installer logiciels, configs)
Déclaratif                         Procédural/Déclaratif
State-driven                       Agentless (SSH)
Idempotent natif                   Idempotent si bien écrit
```

> Les deux se complètent : Terraform crée la VM, Ansible la configure.

---

## 2. Concepts fondamentaux

### IaC déclaratif

```hcl
# Tu décris CE QUE tu veux, pas COMMENT le faire
resource "aws_instance" "web" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"
}
# Terraform sait comment appeler l'API AWS pour créer ça
```

### Idempotence

```bash
terraform apply   # 1er run : crée l'instance
terraform apply   # 2ème run : rien ne change (état déjà atteint)
```

---

## 3. Syntaxe HCL

HCL (HashiCorp Configuration Language) est le langage de Terraform.

```hcl
# Commentaire sur une ligne
/* Commentaire
   multi-ligne */

# Bloc
resource "type_ressource" "nom_local" {
  attribut = "valeur"
  
  bloc_imbriqué {
    attribut = 42
  }
}

# Types de valeurs
string_val  = "hello"
number_val  = 42
bool_val    = true
list_val    = ["a", "b", "c"]
map_val     = { key = "value", key2 = "value2" }
null_val    = null

# Interpolation de string
name = "app-${var.environment}-server"

# Expressions conditionnelles
instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"

# For expressions
server_names = [for i in range(3) : "server-${i}"]
```

---

## 4. Providers

Un **provider** est un plugin qui permet à Terraform d'interagir avec une API (AWS, GCP, Azure, Kubernetes, GitHub...).

```hcl
# versions.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"         # ~> 5.x (pas 6.x)
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

# Configurer le provider
provider "aws" {
  region = "eu-west-1"
  
  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "terraform"
      Project     = var.project_name
    }
  }
}
```

```bash
terraform init   # Télécharge les providers déclarés
```

---

## 5. Resources

Les **resources** sont les objets d'infrastructure à créer/gérer.

```hcl
# Syntaxe : resource "TYPE" "NOM_LOCAL"
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id            = aws_vpc.main.id    # Référence à la resource ci-dessus
  cidr_block        = "10.0.1.0/24"
  availability_zone = "eu-west-1a"
}

resource "aws_security_group" "web" {
  name   = "allow-web"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  
  user_data = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
  EOF
}

# Data sources : lire des infos existantes (lecture seule)
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*-22.04-amd64-server-*"]
  }
}
```

---

## 6. Variables et Outputs

### Variables d'entrée

```hcl
# variables.tf
variable "environment" {
  description = "Environnement de déploiement"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "L'environnement doit être dev, staging ou prod."
  }
}

variable "instance_count" {
  description = "Nombre d'instances"
  type        = number
  default     = 1
}

variable "allowed_ips" {
  description = "Liste d'IPs autorisées"
  type        = list(string)
  default     = []
}

variable "db_config" {
  description = "Configuration de la base de données"
  type = object({
    engine  = string
    version = string
    size    = string
  })
  default = {
    engine  = "postgres"
    version = "15"
    size    = "db.t3.micro"
  }
}
```

### Passer les valeurs

```bash
# Via CLI
terraform apply -var="environment=prod"

# Via fichier .tfvars
terraform apply -var-file="prod.tfvars"

# prod.tfvars
environment    = "prod"
instance_count = 3
allowed_ips    = ["1.2.3.4/32"]

# Via variables d'environnement (préfixe TF_VAR_)
export TF_VAR_environment=prod
```

### Outputs

```hcl
# outputs.tf
output "instance_ip" {
  description = "IP publique de l'instance"
  value       = aws_instance.web.public_ip
}

output "db_endpoint" {
  description = "Endpoint de la base de données"
  value       = aws_db_instance.main.endpoint
  sensitive   = true    # masqué dans les logs
}
```

```bash
terraform output                    # Afficher tous les outputs
terraform output instance_ip       # Un output spécifique
```

---

## 7. Le State

Le **state** (fichier `terraform.tfstate`) est la mémoire de Terraform : il mappe les ressources déclarées aux ressources réelles dans le cloud.

### State distant (indispensable en équipe)

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "mon-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"  # Locking pour éviter conflits
  }
}
```

### Commandes state

```bash
terraform state list                        # Lister toutes les ressources
terraform state show aws_instance.web       # Détails d'une ressource
terraform state rm aws_instance.web         # Retirer du state (sans détruire)
terraform import aws_instance.web i-1234    # Importer une ressource existante
terraform refresh                           # Resynchroniser avec la réalité
```

> ⚠️ Ne jamais éditer `terraform.tfstate` manuellement !

---

## 8. Modules

Un **module** est un ensemble de ressources réutilisables.

```
modules/
└── ec2-instance/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

**modules/ec2-instance/main.tf**
```hcl
resource "aws_instance" "this" {
  ami           = var.ami_id
  instance_type = var.instance_type
  
  tags = {
    Name        = var.name
    Environment = var.environment
  }
}
```

**Utilisation du module**
```hcl
# main.tf
module "web_server" {
  source = "./modules/ec2-instance"       # Local
  # source = "terraform-aws-modules/ec2-instance/aws"  # Registry public

  name          = "web"
  ami_id        = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  environment   = var.environment
}

# Accéder aux outputs du module
output "web_ip" {
  value = module.web_server.instance_ip
}
```

---

## 9. Workflow Terraform

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Write   │ →  │   Init   │ →  │   Plan   │ →  │  Apply  │
│ (HCL)    │    │          │    │          │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                     ↓               ↓               ↓
               Télécharge      Montre ce qui    Applique les
               les providers   va changer       changements
```

```bash
terraform init          # Initialiser (1 fois par projet)
terraform fmt           # Formater le code
terraform validate      # Valider la syntaxe
terraform plan          # Voir les changements (dry-run)
terraform plan -out=plan.tfplan   # Sauvegarder le plan
terraform apply         # Appliquer
terraform apply plan.tfplan       # Appliquer un plan sauvegardé
terraform destroy       # Tout détruire (⚠️ irréversible !)
terraform destroy -target=aws_instance.web  # Détruire une ressource
```

---

## 10. Bonnes pratiques

### Structure de projet

```
terraform-projet/
├── main.tf           # Ressources principales
├── variables.tf      # Déclarations des variables
├── outputs.tf        # Outputs
├── versions.tf       # Version Terraform + providers
├── backend.tf        # Configuration du state distant
├── locals.tf         # Variables locales calculées
├── data.tf           # Data sources
├── dev.tfvars        # Valeurs pour dev
├── prod.tfvars       # Valeurs pour prod
└── modules/
    └── vpc/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Règles d'or
- ✅ Toujours `terraform plan` avant `terraform apply`
- ✅ State distant + locking en équipe
- ✅ Versionner les providers (`~> 5.0`, pas `latest`)
- ✅ Ne jamais commiter `.tfvars` avec des secrets
- ✅ Utiliser `.gitignore` :
  ```
  .terraform/
  *.tfstate
  *.tfstate.backup
  .terraform.lock.hcl  # non, le commiter est recommandé
  *.tfvars             # si contient des secrets
  ```
- ✅ Tagger toutes les ressources
- ✅ Utiliser des modules pour éviter la duplication

---

## 🔗 Ressources

- [Documentation officielle](https://developer.hashicorp.com/terraform/docs)
- [Terraform Registry](https://registry.terraform.io) — modules et providers
- [HashiCorp Learn](https://developer.hashicorp.com/terraform/tutorials)
- [Certification Associate](https://www.hashicorp.com/certification/terraform-associate)

---

*Suivant : [Labs Terraform →](../labs/)*
