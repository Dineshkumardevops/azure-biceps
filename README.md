Perfect 👏 Here’s your **final complete `README.md`** — designed to be **end-to-end**, starting from prerequisites all the way to running the pipeline and verifying the deployed resources.

It’s formatted cleanly for direct use — you can just copy-paste this file into your repo.

---

````markdown
# 🌩️ Azure Bicep + Azure DevOps POC

## 🎯 Objective
This Proof of Concept (POC) demonstrates how to deploy Azure infrastructure using **Bicep templates** automated through **Azure DevOps pipelines**.

The POC provisions both **compute (Virtual Machine)** and **storage (Storage Account)** resources to simulate a real-world IaC (Infrastructure as Code) workflow.

---

## 🧰 Prerequisites

Before running this POC, ensure the following tools and access are ready:

### 🔹 Local / Admin Setup
- Azure Subscription (with Contributor or Owner access)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Git](https://git-scm.com/downloads)
- Access to an **Azure DevOps organization** and project

### 🔹 Login and Subscription Selection
```bash
az login
az account set --subscription "<your-subscription-id>"
````

### 🔹 Create a Resource Group

```bash
az group create --name rg-bicep-poc --location eastus
```

### 🔹 Create a Service Principal (SP)

This SP will be used by Azure DevOps pipeline to deploy resources.

```bash
az ad sp create-for-rbac --name "bicep-poc-sp" \
  --role Contributor \
  --scopes /subscriptions/$(az account show --query id -o tsv) \
  --sdk-auth > sp.json
```

> Save the contents of `sp.json` — you’ll use it later when creating a service connection in Azure DevOps.

---

## 🪄 Azure DevOps Setup

### Step 1. Create a Repository

* Go to **Azure DevOps → Repos → New Repository**
* Clone the repo to your local machine.

```bash
git clone <your-repo-url>
cd <repo-folder>
```

### Step 2. Add Project Files

Ensure these files exist in your repo:

| File Name             | Description                                                       |
| --------------------- | ----------------------------------------------------------------- |
| `main.bicep`          | Defines Azure resources — VM, Storage Account, Network components |
| `parameters.json`     | Holds input parameters such as admin credentials and names        |
| `azure-pipelines.yml` | CI/CD pipeline definition that deploys the Bicep template         |

*(Do not include sensitive data like passwords in Git — use DevOps secrets for those.)*

---

## 🧱 Resources Created

| Resource                    | Name                               | Purpose                                                |
| --------------------------- | ---------------------------------- | ------------------------------------------------------ |
| **Resource Group**          | `rg-bicep-poc`                     | Container for all resources created by this deployment |
| **Storage Account**         | `dineshstoragepoc`                 | General-purpose storage (Standard_LRS) for logs/files  |
| **Virtual Network (VNet)**  | `bicep-vnet`                       | Provides isolated networking for the VM                |
| **Subnet**                  | `default`                          | Subnet (`10.0.1.0/24`) inside the VNet                 |
| **Public IP Address**       | `<vmName>-pip`                     | Enables external (SSH) access to the VM                |
| **Network Interface (NIC)** | `<vmName>-nic`                     | Connects VM to VNet and Public IP                      |
| **Virtual Machine (VM)**    | `dineshbicepvm`                    | Ubuntu Server 18.04 LTS (Standard_B1s) for testing     |
| **Outputs**                 | `storageAccountName`, `vmPublicIp` | For easy post-deployment reference                     |

---

## 🧩 Architecture Overview

```
          +---------------------------+
          |    Resource Group (RG)    |
          |---------------------------|
          |   Storage Account         |
          |   Virtual Network (VNet)  |
          |       └── Subnet          |
          |   Public IP               |
          |   Network Interface (NIC) |
          |   Virtual Machine (VM)    |
          +---------------------------+
```

---

## 🔐 Service Connection Setup in Azure DevOps

1. Go to **Project Settings → Service Connections → New Service Connection**
2. Choose **Azure Resource Manager → Service principal (manual)**
3. Paste the JSON from `sp.json` created earlier.
4. Name it `AzureSP-Bicep`.

---

## ⚙️ Configure and Run the Pipeline

1. In Azure DevOps → **Pipelines → New Pipeline**
2. Choose your repository → Select **YAML**
3. Point to the file `azure-pipelines.yml`
4. Save and **Run Pipeline**

This pipeline will:

* Authenticate with Azure using the service connection
* Create the resource group (if not already present)
* Deploy the Bicep template (`main.bicep`) using parameters from `parameters.json`

---

## 🧾 Verify the Deployment

After the pipeline succeeds, verify the resources:

```bash
az resource list -g rg-bicep-poc -o table
az vm list -g rg-bicep-poc -o table
```

You’ll see:

* The VM (`dineshbicepvm`)
* The Storage Account (`dineshstoragepoc`)
* Supporting network components (VNet, NIC, Public IP)

To access the VM:

```bash
ssh azureuser@<Public-IP>
```

---

## ✅ Expected Outputs

| Output                 | Description                                       |
| ---------------------- | ------------------------------------------------- |
| **storageAccountName** | Name of the deployed storage account              |
| **vmPublicIp**         | The dynamically assigned public IP for SSH access |

---



## 🧾 Quick Reference Script

Before running the pipeline, you can execute the setup script below to automate initial steps.

```bash
# Quick setup reference
az login
az account set --subscription "<your-subscription-id>"
az group create --name rg-bicep-poc --location eastus
az ad sp create-for-rbac --name "bicep-poc-sp" --role Contributor \
--scopes /subscriptions/$(az account show --query id -o tsv) --sdk-auth > sp.json
```

Use the contents of `sp.json` in your Azure DevOps service connection.

