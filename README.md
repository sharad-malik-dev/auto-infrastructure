# auto-infrastructure

I'll provide you with comprehensive step-by-step guides to create an AKS cluster in India region using all three methods.

## Prerequisites
- Azure subscription
- Appropriate permissions (Owner/Contributor)
- For CLI: Azure CLI installed
- For Terraform: Terraform installed

## Method 1: Using Azure Portal

### Step 1: Create Resource Group
1. Navigate to Azure Portal → Resource Groups
2. Click "Create"
3. Fill in:
   - **Subscription**: Your subscription
   - **Resource Group**: `rg-aks-india`
   - **Region**: `Central India` or `South India`

### Step 2: Create Virtual Network
1. Search for "Virtual Networks" → "Create"
2. Basic Tab:
   - **Resource Group**: `rg-aks-india`
   - **Name**: `vnet-aks-india`
   - **Region**: `Central India`
3. IP Addresses Tab:
   - **IPv4 address space**: `10.0.0.0/16`
   - **Subnet name**: `aks-subnet`
   - **Subnet address range**: `10.0.1.0/24`
4. Review + Create

### Step 3: Create AKS Cluster
1. Search for "Kubernetes Services" → "Create"
2. Cluster Basics:
   - **Resource Group**: `rg-aks-india`
   - **Kubernetes cluster name**: `aks-cluster-india`
   - **Region**: `Central India`
   - **Availability zones**: `1, 2, 3`
   - **Kubernetes version**: Latest stable
3. Node Pools:
   - **Node pool name**: `systempool`
   - **Node size**: `Standard_DS2_v2`
   - **Scale method**: `Manual`
   - **Node count**: `3`
4. Networking:
   - **Network configuration**: `Advanced`
   - **Virtual network**: `vnet-aks-india`
   - **Subnet**: `aks-subnet`
   - **Network policy**: `Azure`
   - **Load balancer**: `Standard`
5. Integrations:
   - **Azure Container Registry**: None (or create new)
   - **Azure Policy**: `Enabled`
6. Review + Create

## Method 2: Using Azure CLI (Bash Shell)

### Step 1: Login and Set Variables
```bash
# Login to Azure
az login

# Set variables
RESOURCE_GROUP="rg-aks-india"
LOCATION="centralindia"
CLUSTER_NAME="aks-cluster-india"
VNET_NAME="vnet-aks-india"
SUBNET_NAME="aks-subnet"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION
```

### Step 2: Create Virtual Network and Subnet
```bash
# Create virtual network
az network vnet create \
    --resource-group $RESOURCE_GROUP \
    --name $VNET_NAME \
    --address-prefixes 10.0.0.0/16 \
    --subnet-name $SUBNET_NAME \
    --subnet-prefixes 10.0.1.0/24

# Get subnet ID
SUBNET_ID=$(az network vnet subnet show \
    --resource-group $RESOURCE_GROUP \
    --vnet-name $VNET_NAME \
    --name $SUBNET_NAME \
    --query id -o tsv)
```

### Step 3: Create AKS Cluster with Policies
```bash
# Create AKS cluster
az aks create \
    --resource-group $RESOURCE_GROUP \
    --name $CLUSTER_NAME \
    --node-count 3 \
    --node-vm-size Standard_DS2_v2 \
    --vm-set-type VirtualMachineScaleSets \
    --load-balancer-sku standard \
    --location $LOCATION \
    --network-plugin azure \
    --vnet-subnet-id $SUBNET_ID \
    --docker-bridge-address 172.17.0.1/16 \
    --dns-service-ip 10.2.0.10 \
    --service-cidr 10.2.0.0/24 \
    --network-policy azure \
    --enable-managed-identity \
    --enable-aad \
    --enable-azure-rbac \
    --enable-addons azure-policy \
    --zones 1 2 3 \
    --generate-ssh-keys

# Get credentials
az aks get-credentials --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --overwrite-existing
```

### Step 4: Verify Cluster
```bash
# Verify nodes
kubectl get nodes

# Check cluster info
az aks show --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --query '{name:name,location:location,provisioningState:provisioningState}'
```

## Method 3: Using Terraform

### Step 1: Create Terraform Configuration Files

**main.tf**
```terraform
terraform {
  required_version = ">= 1.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

# Variables
variable "location" {
  description = "The Azure Region where resources should be created"
  type        = string
  default     = "centralindia"
}

variable "cluster_name" {
  description = "AKS cluster name"
  type        = string
  default     = "aks-cluster-india"
}

# Resource Group
resource "azurerm_resource_group" "aks_rg" {
  name     = "rg-aks-india"
  location = var.location
  tags = {
    environment = "production"
    project     = "aks-cluster"
  }
}

# Virtual Network
resource "azurerm_virtual_network" "aks_vnet" {
  name                = "vnet-aks-india"
  location            = azurerm_resource_group.aks_rg.location
  resource_group_name = azurerm_resource_group.aks_rg.name
  address_space       = ["10.0.0.0/16"]
  tags = {
    environment = "production"
  }
}

# Subnet
resource "azurerm_subnet" "aks_subnet" {
  name                 = "aks-subnet"
  resource_group_name  = azurerm_resource_group.aks_rg.name
  virtual_network_name = azurerm_virtual_network.aks_vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

# Network Security Group
resource "azurerm_network_security_group" "aks_nsg" {
  name                = "nsg-aks-india"
  location            = azurerm_resource_group.aks_rg.location
  resource_group_name = azurerm_resource_group.aks_rg.name

  security_rule {
    name                       = "allow_ssh"
    priority                   = 1001
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "allow_https"
    priority                   = 1002
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  tags = {
    environment = "production"
  }
}

# AKS Cluster
resource "azurerm_kubernetes_cluster" "aks_cluster" {
  name                = var.cluster_name
  location            = azurerm_resource_group.aks_rg.location
  resource_group_name = azurerm_resource_group.aks_rg.name
  dns_prefix          = var.cluster_name
  kubernetes_version  = "1.27" # Use latest stable version

  default_node_pool {
    name           = "systempool"
    node_count     = 3
    vm_size        = "Standard_DS2_v2"
    vnet_subnet_id = azurerm_subnet.aks_subnet.id
    zones          = [1, 2, 3]
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin = "azure"
    network_policy = "azure"
    service_cidr   = "10.2.0.0/24"
    dns_service_ip = "10.2.0.10"
    docker_bridge_cidr = "172.17.0.1/16"
  }

  azure_policy_enabled = true

  role_based_access_control_enabled = true

  azure_active_directory_role_based_access_control {
    managed            = true
    azure_rbac_enabled = true
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.aks_workspace.id
  }

  tags = {
    environment = "production"
  }

  depends_on = [
    azurerm_subnet.aks_subnet
  ]
}

# Log Analytics Workspace
resource "azurerm_log_analytics_workspace" "aks_workspace" {
  name                = "log-aks-india"
  location            = azurerm_resource_group.aks_rg.location
  resource_group_name = azurerm_resource_group.aks_rg.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}

# Outputs
output "kube_config" {
  value     = azurerm_kubernetes_cluster.aks_cluster.kube_config_raw
  sensitive = true
}

output "host" {
  value = azurerm_kubernetes_cluster.aks_cluster.kube_config.0.host
}

output "cluster_name" {
  value = azurerm_kubernetes_cluster.aks_cluster.name
}

output "resource_group_name" {
  value = azurerm_resource_group.aks_rg.name
}
```

**variables.tf** (optional)
```terraform
variable "node_count" {
  description = "Number of AKS worker nodes"
  type        = number
  default     = 3
}

variable "node_size" {
  description = "VM size for AKS nodes"
  type        = string
  default     = "Standard_DS2_v2"
}
```

### Step 2: Deploy with Terraform
```bash
# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Plan deployment
terraform plan -out=aks.plan

# Apply configuration
terraform apply aks.plan

# Get kubeconfig
terraform output -raw kube_config > ~/.kube/config-aks-india

# Set kubeconfig
export KUBECONFIG=~/.kube/config-aks-india

# Verify cluster
kubectl get nodes
kubectl cluster-info
```

### Step 3: Verify Policies and Network
```bash
# Check Azure policies
az aks show --resource-group rg-aks-india --name aks-cluster-india --query addonProfiles.azurepolicy

# Check network configuration
kubectl get pods -n kube-system | grep -E "(coredns|azure)"
```

## Verification Commands (All Methods)

```bash
# Check cluster status
az aks show --resource-group rg-aks-india --name aks-cluster-india

# Get node information
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Verify network policies
kubectl get networkpolicies --all-namespaces

# Check cluster resources
kubectl get all --all-namespaces
```

## Important Notes:

1. **Cost Considerations**: AKS clusters incur costs for VM instances, storage, and networking
2. **Security**: 
   - Enable Azure AD integration for RBAC
   - Use managed identities
   - Implement network security groups
3. **Scaling**: Configure cluster autoscaler for production workloads
4. **Monitoring**: Enable Azure Monitor for containers
5. **Backup**: Implement Velero for cluster backup
