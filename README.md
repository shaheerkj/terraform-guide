Terraform is an Infrastructure as Code (IaC) tool used for building, changing, and versioning infrastructure safely and efficiently

- Terraform accepts `.tf` and `.json` files.

# Providers

Terraform creates and manages resources on cloud platforms and other services through their APIs. Providers enable Terraform to work with virtually any platform or service with an accessible API.

For example, since I am using Azure, the provider I'll be using is [Azurerm](https://registry.terraform.io/providers/hashicorp/azurerm/latest). `azurerm` provisions resources in azure using the API made accessible, which is `https://management.azure.com/`. This is the **Azure Resource Manager (ARM) API endpoint**.

Every Azure subscription and resource interaction ultimately happens through this endpoint.
You can find all publicly available providers on the [Terraform Registry](https://registry.terraform.io/)

## Terraform Workflow

Consists of three steps:

- **Write:** You describe the infrastructure you want — like virtual machines, networks, and security rules — using simple configuration files, even across different cloud providers.
- **Plan:** Terraform shows what changes it will make (create, update, or delete) by comparing your setup with what already exists.
- **Apply:** After you confirm, Terraform makes those changes in the right order — for example, creating a network before launching the machines inside it.

- Terraform uses declarative provisioning:
  - Declarative Provisioning is a configuration management approach where you define the desired end state of a system (e.g., “This server should have Nginx, HTTPS, and firewall rule X”), and the tool automatically makes it happen — without specifying how step-by-step.
- [Providers](https://registry.terraform.io/browse/providers) are a way terraform communicates with Azure to build infrastructure.
- Terraform uses HCL (Hashicorp Configuration Language), which is a domain-specific language (DSL is designed to solve problems and express concepts **only** within its specific domain). 

Core Concepts:

| Concept      | Description                                                                                   | Example                                                       |
| ------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Provider** | Plugin that lets Terraform talk to a specific service (like AWS, Azure, GCP, or even GitHub). | `provider "aws" { region = "us-east-1" }`                     |
| **Resource** | A piece of infrastructure (VM, network, database, etc.)                                       | `resource "aws_instance" "web" { ... }`                       |
| **Variable** | Input values to make configurations flexible.                                                 | `variable "region" { default = "us-east-1" }`                 |
| **Output**   | Useful values printed after apply.                                                            | `output "instance_ip" { value = aws_instance.web.public_ip }` |
| **State**    | Terraform keeps track of what it created in a `.tfstate` file.                                | Managed automatically                                         |
| **Plan**     | Shows what Terraform *will* do before actually doing it.                                      | `terraform plan`                                              |

## How Terraform Works (Simple Lifecycle)

1. **Write** → Create `.tf` configuration files describing what you want.
2. **Init** → Run `terraform init` to download providers.
3. **Plan** → Run `terraform plan` to preview changes.
4. **Apply** → Run `terraform apply` to build resources.
5. **Destroy** → Run `terraform destroy` to remove them.

#### Syntax:

Basic structure:

```terraform
block_type "block_label" "block_name" {
  argument_name = argument_value
  argument_name = argument_value
}

# e.g
resource "azurerm_resource_group" "example"{
	name = "RG-PROD-EUS"
	location = "eastus2"
}

```

## Getting Started:

When you run Terraform against Azure, Terraform needs a **non-human identity** that it can authenticate with and get access tokens to call the **Azure Resource Manager (ARM) API**.

For this we use [Service Principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals?tabs=browser).

1. Authenticate with azure using the global admin or relevant account you have:
	- `az login`
2. Create the service principal. While making it, you also have to define the scope -- that scope can be at subscription level, resource group level or resource level. I will scope it to a specific resource group:
	- `az ad sp create-for-rbac -n sp-demo --role "Contributor" --scopes="/subscriptions/$SUB_ID/resourceGroups/$RG`
3. The creation of service principal would return JSON response that we need to set as environment variables for our service principal to communicate with azure:
```bash
export ARM_CLIENT_ID=""
export ARM_CLIENT_SECRET=""
export ARM_SUBSCRIPTION_ID=""
export ARM_TENANT_ID=""
```

---
## The Concept of State in Terraform:

In **Terraform**, the **state** is a critical concept — it’s how Terraform **keeps track of the real-world infrastructure** it manages.
Terraform is all about **keeping your infrastructure consistent** with what you _want_ (the **desired state**) versus what _exists right now_ (the **actual state**).

### Desired State:
This is what **you define** in your Terraform configuration files (`.tf`). Basically saying "I want this to be the state of my infrastructure."

### Actual State:
This refers to the **real-world infrastructure** that currently exists in your cloud provider (AWS, Azure, GCP, etc.). Terraform **does not directly query the cloud every time** — instead, it relies on its **state file (`terraform.tfstate`)**, which acts as a _snapshot_ of the actual state from the last time Terraform ran.

### How Terraform Keeps Them in Sync

Let’s look at what happens during key Terraform commands:

---

#### **Step 1: `terraform plan`**
Terraform compares:
- **Desired state** (from `.tf` files)
- **Actual state** (from `terraform.tfstate`, optionally refreshed from the cloud)

Then it shows you a **plan** — what actions (create, update, destroy) are needed to make the actual state match the desired one.

Meaning: Terraform detected a difference and plans to **update** the instance type.

---

#### **Step 2: `terraform apply`**

When you apply the plan:
1. Terraform executes the required changes in your cloud provider.
2. Once done, it **updates the state file** to reflect the new actual state.

So after applying, the **actual state** and **desired state** become **synchronized**.

---

#### **Step 3: `terraform refresh`**

The command `terraform refresh` (or the implicit refresh that happens during `plan`) checks the **real-world actual state** in your cloud provider and updates your **state file** accordingly — without making changes.

This is useful if something was modified **manually outside Terraform**, so Terraform can “learn” about those changes.

### Best Practices For State files:
- Store state file in remote backend (Azure Blob Storage, AWS S3 Bucket, GCP Storage Arc).
	- This way, terraform reads the state file and make changes to the Infra securely.
- Do not update/delete this file manually.
- State locking: If multiple users are accessing the state files, this would leave infrastructure in inconsistent state. To avoid this, we use state locking.
- Isolation of State file.
- Regular backups.

### Putting state file in remote backend:

As per described best practices its best to put `.tfstate` file in a remote backend. For this we will use Azure blob containers.

```bash
#!/bin/bash

RESOURCE_GROUP_NAME=RG-Sample
STORAGE_ACCOUNT_NAME=terraform$RANDOM
CONTAINER_NAME=tfstate


# Create resource group
az group create --name $RESOURCE_GROUP_NAME --location eastus2

# Create storage account
az storage account create --resource-group $RESOURCE_GROUP_NAME --name $STORAGE_ACCOUNT_NAME --sku Standard_LRS --encryption-services blob

# Create blob container
az storage container create --name $CONTAINER_NAME --account-name $STORAGE_ACCOUNT_NAME
```
 Running this script will create the blob container that we can put our state file in (make sure you are logged in with azure cli with relevant privileges).

#### Making terraform know we have a remote backend:

We have to securely connect terraform with the remote backend, for this I took help from [Hashicorp's original docs](https://developer.hashicorp.com/terraform/language/backend/azurerm)

The following information about the remote backend (azure storage account) needs to be put in the `.tf` file
```terraform
backend "azurerm" { 
	resource_group_name  = "tfstate"
	storage_account_name = "<storage_account_name>" 
	container_name       = "tfstate" 
	key                  = "terraform.tfstate" 	
}
```

## Variables in terraform:

There are three types of variables in terraform:
### 1. Input:
**Purpose:** Allow users to customize Terraform configurations without modifying code.  
They act as parameters passed into modules or root configurations.

```terraform
variable "region" {
  type        = string
  description = "Azure region to deploy resources"
  default     = "eastus"
}
```

Usage:
```terraform
provider "azurerm" {
  features {}
  location = var.region
}
```
### 2. Output:
**Purpose:** Expose values after Terraform applies — useful for chaining modules or displaying info.

Definition:
```terrform
output "public_ip" {
  description = "The public IP address of the VM"
  value       = azurerm_public_ip.example.ip_address
}
```
 **Usage**:
- View after apply: `terraform output`
- Access from another module:
    `module.webserver.public_ip`
### 3. Local:

**Purpose:** Define intermediate expressions or computed values to simplify configuration logic.
**Definition**:
```terraform
locals {   
	vm_name = "${var.project}-vm-${var.environment}" 
}
```
**Usage**:
```terraform
resource "azurerm_virtual_machine" "main" {
   name = local.vm_name   
   # ... 
}
```
