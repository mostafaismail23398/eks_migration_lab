# AWS EKS Migration Strategic & Architectural Review

## 1. Audit of Current Container Workload (Docker/ECS)
*   **Observation:** Current workload runs on Docker Compose with static networking and hardcoded environment links.
*   **Risk:** Lack of native rolling updates, vulnerability to single-node failure, and container privilege escalation.
*   **Recommendation:** Refactor images using multi-stage builds to reduce attack surface and strip root privileges before EKS deployment.

## 2. Target AWS EKS Architecture Design
*   **Compute:** Managed Node Groups using `m6i.large` instances for predictable workloads, paired with **AWS Karpenter** for rapid, just-in-time autoscaling during peak hours.
*   **Networking:** AWS VPC CNI with customized private subnets to avoid IP exhaustion. Pods isolated via Kubernetes `NetworkPolicies`.
*   **Security & IAM:** Enforce **IRSA (IAM Roles for Service Accounts)** using an OIDC provider. Pods will assume specific AWS IAM roles instead of using hardcoded node-level credentials.

## 3. Migration Sequencing Plan
1.  **Phase 1 (Foundation):** Deploy VPC, IAM OIDC Provider, and EKS Control plane via Terraform.
2.  **Phase 2 (Data & State):** Migrate Redis/Database workloads to managed AWS services (Amazon ElastiCache & RDS) rather than running stateful containers in EKS initially.
3.  **Phase 3 (Stateless Workloads):** Deploy the web-app manifests to EKS private namespaces.
4.  **Phase 4 (Traffic Switch):** Implement Route 53 Weighted Routing for a gradual Canary deployment (90/10 traffic split) to test cluster stability.

## 4. Top-5 Production Hardening Recommendations
1.  **Enforce RBAC:** Strictly limit cluster access using Kubernetes Namespaces and AWS IAM Identity Center integration.
2.  **Pod Security Standards:** Block root containers using Admission Controllers (Kyverno or built-in K8s Pod Security Admission).
3.  **Network Isolation:** Drop all non-essential cross-pod traffic using Calico Network Policies.
4.  **Secret Management:** Integrate AWS Secrets Manager via Secrets Store CSI Driver instead of native K8s base64 secrets.
5.  **Observability:** Implement Container Insights via Amazon CloudWatch managed Prometheus/Grafana agent.