# 🌱 tf-kubernetes-iaac

**Terraform Kubernetes Modules — Infrastructure as Code (IaC)**

A collection of reusable Terraform modules focused on defining, provisioning, and managing **Kubernetes infrastructure components** with a GitOps-friendly approach using Terraform. The goal of this org is to enable scalable, consistent, and automated deployment of Kubernetes resources through modular IaC. :contentReference[oaicite:0]{index=0}

---

## 🔧 What This Org Offers

This organization contains purpose-built Terraform modules that help engineers manage common Kubernetes objects using the **Terraform Kubernetes provider** and related automation patterns. Common use cases include:

- Creating and organizing Kubernetes namespaces
- Managing service accounts and RBAC
- (Potentially more reusable modules for workloads, networking, storage, dashboards, etc.)

Each module is crafted to be:

✅ modular and reusable  
✅ easy to integrate in Terraform stacks  
✅ compatible with GitOps workflows  
✅ cloud-agnostic (works with any Kubernetes cluster provider) :contentReference[oaicite:1]{index=1}

---

## 📦 Modules

### 🔹 `terraform-kubernetes-namespace`

Manages Kubernetes namespaces as declarative modules in Terraform:

- Define namespaces by name and metadata
- Apply labels and annotations
- Use with Terraform Kubernetes provider to create isolated environments

💡 Useful for logically separating responsibilities (e.g., dev/stage/prod). :contentReference[oaicite:2]{index=2}

---

### 🔹 `terraform-kubernetes-service-account`

Creates and configures Kubernetes service accounts:

- Full support for Terraform Kubernetes provider
- Define service account metadata
- Easily attach to RBAC roles or deployment workflows

Service accounts are essential for permissions management within K8s clusters. :contentReference[oaicite:3]{index=3}

---

## 🚀 Getting Started

### 📌 Prerequisites

To use these modules effectively, ensure you:

1. Have an existing Kubernetes cluster (cloud or self-hosted)
2. Install Terraform (v1.3+ recommended)
3. Configure the **Terraform Kubernetes provider** with access to your cluster (kubeconfig, token, etc.)

Example provider setup:

```hcl
provider "kubernetes" {
  config_path = "~/.kube/config"
}
