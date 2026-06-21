# AWS EKS Migration Blueprint & Architecture Review

This repository contains a production-grade migration strategy and architectural design for transitioning containerized workloads from Docker Compose / ECS to AWS EKS. It includes both the legacy source simulation and the target secure Kubernetes manifests.

---

## 🏗️ Migration Architecture Overview

Below is the conceptual architecture showcasing the secure target environment on AWS EKS, utilizing AWS VPC CNI for networking, IAM Roles for Service Accounts (IRSA) for security, and managed node groups with autoscaling.



---

## 📋 Phase-by-Phase Migration Strategy

### Phase 1: Foundation & Infrastructure (IaC)
* Deploy target AWS VPC with isolated Private Subnets using Terraform.
* Provision AWS EKS Control Plane and configure the IAM OIDC Provider.

### Phase 2: Stateless Workload Migration
* Refactor legacy Docker images using multi-stage builds to optimize size and security.
* Deploy the applications into dedicated Kubernetes namespaces (`production`) using the provided manifests.

### Phase 3: Traffic Switch & Verification
* Implement Route 53 Weighted Routing for gradual traffic cutover (Canary Deployment).
* Monitor cluster health and error rates before full DNS switch.

---

## 🛡️ Top-5 Production Hardening Implemented
1.  **Resource Constraints:** Strictly enforced CPU/Memory requests and limits on all pods to prevent noisy-neighbor scenarios.
2.  **Least Privilege Execution:** Configured `securityContext` to block root container execution (`runAsNonRoot: true`).
3.  **Network Isolation:** Outlined the transition to native Kubernetes `NetworkPolicies` to drop non-essential cross-pod traffic.
4.  **Zero-Trust IAM:** Replaced hardcoded node-level access with **IRSA (IAM Roles for Service Accounts)**.
5.  **Graceful Scaling:** Prepared architecture for **AWS Karpenter** to handle just-in-time node provisioning.

---

## 📂 Repository Structure
* `/source_docker`: Simulates the legacy on-prem/ECS workload (Nginx + Redis).
* `/target_kubernetes`: Contains production-ready K8s manifests tailored for EKS deployment.# eks_migration_lab
