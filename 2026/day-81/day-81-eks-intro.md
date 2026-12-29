# Day 81: Provisioning Production-Grade Amazon EKS with Terraform & Deploying AI-BankApp

Complete hands-on documentation for **Day 81** of the **#90DaysOfDevOps** challenge: provisioning a multi-AZ **Amazon EKS (v1.35)** cluster using Infrastructure as Code (**Terraform**), verifying cluster health, EKS add-ons, and **ArgoCD**, manually validating the **AI-BankApp** (Spring Boot + MySQL 8.0 + Ollama TinyLlama + EBS `gp3` + HPA), analyzing real AWS EKS costs, and executing a zero-leak teardown.

---

## Task 1: Managed Kubernetes (AWS EKS) Architecture & Fundamentals

### Local Kind (Day 80) vs Production AWS EKS (Day 81)

| Dimension | Local Kind Cluster (Day 80) | Amazon EKS on AWS (Day 81) |
| :--- | :--- | :--- |
| **Control Plane** | Single Docker container on macOS | AWS-managed, HA across 3 AZs (`kube-apiserver`, `etcd` encrypted via KMS) |
| **Worker Nodes** | Local Docker containers | 3x EC2 `t3.medium` (`AL2023_x86_64_STANDARD`) in Private Subnets across 3 AZs |
| **Networking** | Local container bridge / overlay | AWS VPC CNI (`aws-node`) — native AWS VPC IPs directly assigned to every Pod |
| **LoadBalancer** | Pending (required `kubectl port-forward`) | Native AWS ELB/NLB auto-provisioned in Public Subnets (`kubernetes.io/role/elb=1`) |
| **Persistent Storage** | Local hostPath / standard provisioner | Dynamic AWS EBS `gp3` volumes via EBS CSI Driver + least-privilege IRSA |
| **Authentication** | Local static kubeconfig certs | Short-lived IAM STS bearer tokens (`aws eks get-token`) + EKS Access Entries |

### EKS Infrastructure Architecture Diagram

```text
                                 [ Internet / Local MacBook (kubectl + Browser) ]
                                            │                       │
                           (EKS Public API) │                       │ (HTTP / ArgoCD UI)
                                            ▼                       ▼
┌────────────────────────────────────┐   ┌──────────────────────────────────────────────────────────────┐
│      AWS-Managed VPC (AWS Owned)   │   │                  AWS VPC (10.0.0.0/16)                       │
│  ┌──────────────────────────────┐  │   │                  ID: vpc-06a175dad8773fd93                   │
│  │       EKS Control Plane      │  │   │                                                              │
│  │  kube-apiserver | etcd (KMS) │  │   │  [Internet Gateway (igw-0163bb10a702edef8)]                  │
│  │  scheduler | controller-mgr  │  │   │             │                                                │
│  └──────────────┬───────────────┘  │   │  ┌──────────┴─────────────────────────────────────────────┐  │
└─────────────────┼──────────────────┘   │  │ Public Subnets (10.0.1-3.0/24 across us-west-2a/b/c)   │  │
                  │                      │  │ Tag: kubernetes.io/role/elb = 1                        │  │
        (Control Plane ENIs)             │  │  [ArgoCD AWS LoadBalancer]   [3x NAT Gateways (1/AZ)]  │  │
                  │                      │  └──────────┬────────────────────────┬────────────────────┘  │
                  ▼                      │             │ (Inbound to ArgoCD)    │ (Outbound Image/LLM)  │
  ┌──────────────────────────────────┐   │             ▼                        │                       │
  │ Intra Subnets (10.0.7-9.0/24)    │◄──┼──┤ Private Subnets (10.0.4-6.0/24 across us-west-2a/b/c)  │  │
  │ EKS Control Plane ENIs only      │   │  │ Tag: kubernetes.io/role/internal-elb = 1               │  │
  │ (Zero Internet Route)            │   │  │                                                        │  │
  └──────────────────────────────────┘   │  │  Managed Node Group: bankapp-ng (AL2023, 3x t3.medium) │  │
                                         │  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐    │  │
                                         │  │  │ us-west-2a   │ │ us-west-2b   │ │ us-west-2c   │    │  │
                                         │  │  │ 10.0.4.158   │ │ 10.0.5.136   │ │ 10.0.6.121   │    │  │
                                         │  │  │ - Ollama AI  │ │ - MySQL 8.0  │ │ - BankApp #2 │    │  │
                                         │  │  │  (10Gi gp3)  │ │  (5Gi gp3)   │ │ - ArgoCD     │    │  │
                                         │  │  │              │ │ - BankApp #1 │ │              │    │  │
                                         │  │  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘    │  │
                                         │  │         └────────────────┴────────────────┘            │  │
                                         │  │   6 EKS Add-ons: vpc-cni | coredns | kube-proxy |      │  │
                                         │  │   ebs-csi-driver (IRSA) | pod-identity | metrics-srv   │  │
                                         │  └────────────────────────────────────────────────────────┘  │
                                         └──────────────────────────────────────────────────────────────┘
```

---

## Task 2: Study the AI-BankApp Terraform Configuration

Synced the local `AI-BankApp-DevOps` repository with `upstream/feat/gitops` (`TrainWithShubham/AI-BankApp-DevOps`) and inspected all 7 Terraform configuration files under `terraform/` before executing any cloud changes.

### Terraform Files Explained in My Own Words

1. **`provider.tf`**: Pins Terraform (`>= 1.5.7`), AWS provider (`~> 6.0`), and Helm provider (`~> 2.17`). Defines `locals` for VPC CIDR (`10.0.0.0/16`), dynamic 3-AZ selection (`opt-in-not-required`), subnet CIDRs, and common tags (`Project = "AI-BankApp"`, `ManagedBy = "terraform"`). Configures the Helm provider to authenticate dynamically against EKS via `aws eks get-token` using short-lived STS tokens.
2. **`variables.tf`**: Declares the input schema (variable names, types, and descriptions) for region, cluster name, Kubernetes version, EC2 instance type, and node group scaling limits so the configuration stays reusable across environments.
3. **`terraform.tfvars`**: Supplies concrete runtime values for this deployment: `aws_region = "us-west-2"`, `cluster_name = "bankapp-eks"`, `cluster_version = "1.35"`, `node_instance_type = "t3.medium"`, `node_desired_count = 3`, and `node_max_count = 5`.
4. **`vpc.tf`**: Uses `terraform-aws-modules/vpc/aws` (`~> 6.0`) to provision a 3-tier network across 3 AZs (9 subnets total: public, private, and intra), enables NAT Gateways for private outbound access, and applies Kubernetes discovery tags (`kubernetes.io/role/elb = 1` on public subnets, `kubernetes.io/role/internal-elb = 1` on private subnets).
5. **`eks.tf`**: Uses `terraform-aws-modules/eks/aws` (`~> 21.0`) to create the `bankapp-eks` cluster (`v1.35`) with both public and private API endpoints, modern EKS Access Entries (`enable_cluster_creator_admin_permissions = true`), automatic KMS encryption at rest (`alias/eks/bankapp-eks`), IMDSv2 hardening (`http_tokens = "required"`, `hop_limit = 1`), Managed Node Group `bankapp-ng` (`AL2023_x86_64_STANDARD`), all 6 EKS add-ons (with `before_compute = true` on `vpc-cni` and `eks-pod-identity-agent`), and a dedicated least-privilege IRSA role (`bankapp-eks-ebs-csi`) scoped strictly to `kube-system:ebs-csi-controller-sa`.
6. **`argocd.tf`**: Installs the official `argo-cd` Helm chart (`[https://argoproj.github.io/argo-helm](https://argoproj.github.io/argo-helm)`) into the `argocd` namespace after `module.eks` completes (`depends_on = [module.eks]`). Exposes `argocd-server` as `type: LoadBalancer` and sets `server.insecure = true` to avoid HTTPS redirect loops behind the Load Balancer.
7. **`outputs.tf`**: Prints post-provisioning cluster metadata (`cluster_name`, `cluster_endpoint`, `vpc_id`, subnet IDs, `oidc_provider_arn`) and ready-to-run commands (`configure_kubectl`, `argocd_initial_password`), while marking `cluster_certificate_authority_data` as `sensitive = true`.

---

## Task 3: Prerequisites Verification & EKS Cluster Provisioning

### Local Tooling & AWS Identity Verified
* **Terraform:** `v1.17.3` (`darwin_arm64`)
* **AWS CLI:** `v2.38.2`
* **kubectl:** `v1.37.1`
* **Helm:** `v4.3.0`
* **IAM Identity:** Dedicated IAM user `user/terraform-admin` (non-root)

### Real-World Issues Caught & Resolved During Provisioning
1. **CLI Region Mismatch Prevention:** Local AWS CLI default region was `ap-south-1`, while the EKS cluster was targeted for `us-west-2`. Because `provider.tf`'s Helm `exec` block calls `aws eks get-token` without `--region`, exported `AWS_REGION=us-west-2` and `AWS_DEFAULT_REGION=us-west-2` in the terminal session so Helm authentication succeeded on the first run.
2. **Provider Lock Constraint Resolution:** Initial `terraform init` failed because `.terraform.lock.hcl` pinned `hashicorp/aws` at `6.40.0` while updated modules required `>= 6.59.0`. Running `terraform init -upgrade` cleanly reconciled all constraints and refreshed the lock file.

### Commands Executed & Actual Provisioning Summary

```bash
cd ~/AI-BankApp-DevOps/terraform
export AWS_REGION=us-west-2
export AWS_DEFAULT_REGION=us-west-2

terraform init -upgrade
terraform validate
terraform plan -out=tfplan
terraform apply "tfplan"
```

* **Plan & Apply Result:** `Apply complete! Resources: 84 added, 0 changed, 0 destroyed.`
* **Key Resource Timings:**
  * VPC (`vpc-06a175dad8773fd93`) + 9 Subnets + 3 NAT Gateways: `~2m 13s`
  * KMS Encryption Key (`alias/eks/bankapp-eks`): `32s`
  * EKS Control Plane (`bankapp-eks`, v1.35): `8m 37s`
  * Managed Node Group (`bankapp-ng`, 3x `t3.medium`): `1m 44s`
  * 6 EKS Add-ons: `49s`
  * ArgoCD Helm Release (`argo-cd-10.20.14`, App `v3.6.7`): `4m 15s`

![Task 3 - Terraform Apply Complete (84 Resources Added)](./screenshots/task3-terraform-apply.png)

---

## Task 4: Connect `kubectl`, Verify Cluster Health & Access ArgoCD UI

### 4.1 Cluster, Nodes, Add-ons & Metrics Verification

```bash
aws eks update-kubeconfig --name bankapp-eks --region us-west-2
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get nodes --label-columns=topology.kubernetes.io/zone,node.kubernetes.io/instance-type
kubectl get pods -n kube-system
aws eks list-addons --cluster-name bankapp-eks --region us-west-2
kubectl top nodes
```

#### Actual Verified Node Distribution (3 AZs, Private Subnets Only)

| Node Name | Status | Version | Zone | Instance Type | Internal IP | External IP | CPU / Memory (`kubectl top`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ip-10-0-4-158.us-west-2.compute.internal` | Ready | `v1.35.12-eks-5a71a98` | `us-west-2a` | `t3.medium` | `10.0.4.158` | `<none>` | `50m (2%)` / `686Mi (20%)` |
| `ip-10-0-5-136.us-west-2.compute.internal` | Ready | `v1.35.12-eks-5a71a98` | `us-west-2b` | `t3.medium` | `10.0.5.136` | `<none>` | `57m (2%)` / `1200Mi (36%)` |
| `ip-10-0-6-121.us-west-2.compute.internal` | Ready | `v1.35.12-eks-5a71a98` | `us-west-2c` | `t3.medium` | `10.0.6.121` | `<none>` | `75m (3%)` / `806Mi (24%)` |

* **All 6 EKS Add-ons Active (`18/18` `kube-system` pods `Running`, `0` restarts):** `aws-ebs-csi-driver`, `coredns`, `eks-pod-identity-agent`, `kube-proxy`, `metrics-server`, `vpc-cni`.

![Task 4 - EKS Nodes Across 3 AZs, kube-system Add-ons & Metrics Server](./screenshots/task4-eks-cluster-verify.png)

### 4.2 ArgoCD Verification & Login Confirmation

```bash
helm list -n argocd
kubectl get pods -n argocd -o wide
kubectl get svc -n argocd

ARGOCD_URL=$(kubectl get svc argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "ArgoCD URL: http://$ARGOCD_URL"
curl -I -s "http://$ARGOCD_URL" | head -n 5
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
```

* **Helm Release:** `argocd` (`argo-cd-10.20.14`, App `v3.6.7`, Status: `deployed`) — all `7/7` pods `Running` with `0` restarts across all 3 worker nodes.
* **ArgoCD Login URL:** `[http://ae2a79f9002e34ca6826d2b1fd963594-965662761.us-west-2.elb.amazonaws.com](http://ae2a79f9002e34ca6826d2b1fd963594-965662761.us-west-2.elb.amazonaws.com)`
* **HTTP Reachability Check:** Returned `HTTP/1.1 200 OK` (confirming `server.insecure = true` prevented redirect loops).
* **UI Login Status:** Confirmed accessible via browser using username `admin` and the decoded initial secret password *(password intentionally omitted for security)*.

![Task 4 - ArgoCD Dashboard Accessible via AWS LoadBalancer](./screenshots/task5-argocd-ui.png)

---

## Task 5: Deploy the AI-BankApp Manually on EKS (Before ArgoCD)

Applied the 10 raw Kubernetes manifests from `k8s/` in dependency order to validate VPC CNI networking, dynamic EBS CSI (`gp3`) provisioning, Ollama LLM execution, and HPA autoscaling before introducing GitOps on Day 84.

### Commands Executed

```bash
cd ~/AI-BankApp-DevOps

kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml

kubectl get storageclass
kubectl get pvc -n bankapp
kubectl get pv -o wide
kubectl get pods -n bankapp -o wide
kubectl get hpa -n bankapp
```

### Verified Cluster State & Real Observations

* **StorageClass Created:** `gp3` (`ebs.csi.aws.com`, `RECLAIMPOLICY: Delete`, `VOLUMEBINDINGMODE: WaitForFirstConsumer`, `ALLOWVOLUMEEXPANSION: true`).
* **EBS-Backed PVCs Bound:**
  * `mysql-pvc` -> `Bound` -> `5Gi` (`RWO`, `gp3`, `pvc-fca76f5d-e3c4-4db4-a70d-78aa3b43c3c0`)
  * `ollama-pvc` -> `Bound` -> `10Gi` (`RWO`, `gp3`, `pvc-a15e313d-531b-4b33-952e-3d5cf32fdf7e`)
* **Pods Running (`0` restarts):**
  * `mysql-778d8d585d-kqqmj` (`10.0.5.85` on `us-west-2b`)
  * `ollama-68786b495d-6h9dv` (`10.0.4.132` on `us-west-2a`)
  * `bankapp-6d69cdf947-sxzn2` (`10.0.5.135` on `us-west-2b`)
  * `bankapp-6d69cdf947-zkszk` (`10.0.6.113` on `us-west-2c`)
* **Live HPA Validation (`bankapp-hpa`):** Observed HPA actively scale `Deployment/bankapp` from `4` startup pods down to `2` steady-state replicas (`MINPODS: 2`, `MAXPODS: 4`, `TARGETS: cpu: 1%/70%`). The brief `Error` status during `Terminating` was JVM `SIGTERM` exit code `143` during graceful scale-down — not a crash.

![Task 5 - EBS-Backed PVCs, Running Pods & Live HPA on EKS](./screenshots/task5-pvc-ebs-hpa.png)

### Application & AI Chatbot End-to-End Test

```bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
```

Opened `http://localhost:8080`, registered a new user account (verifying live writes to MySQL on the `5Gi` EBS volume), logged into the dashboard, and interacted with the Ollama `tinyllama` AI chatbot (`10Gi` EBS volume).

![Task 5 - AI-BankApp Running on Amazon EKS](./screenshots/task5-bankapp-eks-ui.png)

---

## Task 6: EKS Cost Breakdown & Clean Up Strategy

### Cost Components of the AI-BankApp EKS Setup

Because `vpc.tf` enables `enable_nat_gateway = true` without setting `single_nat_gateway = true`, Terraform provisioned **3 NAT Gateways (1 per AZ)** for high availability. Below is the comparison between the single-NAT lab estimate and the actual deployed multi-AZ topology:

| Component | Hourly Rate (`us-west-2`) | Lab Estimate (1 NAT GW) | Actual Deployed Topology (3 NAT GWs) |
| :--- | :--- | :--- | :--- |
| **EKS Control Plane (`bankapp-eks`)** | `$0.10 / hr` | `~$73.00 / mo` | `~$73.00 / mo` |
| **Worker Nodes (3x `t3.medium`, AL2023)** | `$0.0416 / hr` × 3 | `~$91.00 / mo` | `~$91.00 / mo` |
| **NAT Gateway (Hourly + Data Processing)** | `$0.045 / hr` each + `$0.045 / GB` | `~$33.00 / mo` (1 NAT) | `~$98.50 / mo` (3 NATs) + data |
| **AWS LoadBalancer (ArgoCD ELB)** | `~$0.025 / hr` | `~$18.00 / mo` | `~$18.00 / mo` |
| **EBS Volumes (`5Gi` MySQL + `10Gi` Ollama `gp3`)** | `$0.08 / GB-month` | `~$1.50 / mo` | `~$1.20 / mo` (+ node root volumes) |
| **KMS Key (`alias/eks/bankapp-eks`) + CW Logs** | `$1.00 / mo` + ingestion | — | `~$2.00–$5.00 / mo` |
| **Total Running Cost** | **`~$0.385 / hr`** | **`~$220 / mo` (`~$7 / day`)** | **`~$285+ / mo` (`~$9.50 / day`)** |

### Why Is the NAT Gateway Surprisingly Expensive?
1. **Double-Metered Billing:** AWS charges both a fixed hourly fee (`$0.045/hr` per NAT Gateway) **and** a per-GB data processing fee (`$0.045/GB`) for every gigabyte traversing it.
2. **Heavy Container & LLM Pull Traffic:** Worker nodes live in private subnets, so pulling container images (Spring Boot, MySQL, Ollama, ArgoCD) from DockerHub and downloading `tinyllama` LLM weights passes entirely through NAT Gateways.
3. **Multi-AZ Multiplication Trap:** Provisioning 1 NAT Gateway per AZ across 3 AZs creates `~$98.50/month` in idle fees alone — more expensive than the EKS Control Plane itself (`$73/month`). In non-production labs, setting `single_nat_gateway = true` cuts NAT fixed cost by 66%, and adding VPC Gateway/Interface Endpoints for S3/ECR eliminates per-GB NAT charges for AWS-hosted pulls.

### Clean Inside-Out Teardown Executed

Deleted Kubernetes workloads first (reverse order so EBS volumes detach and delete cleanly via `ReclaimPolicy: Delete`), then ran `terraform destroy` so no orphan ELBs or ENIs blocked VPC deletion:

```bash
# 1. Remove BankApp workloads & dynamic EBS volumes
cd ~/AI-BankApp-DevOps
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml
kubectl delete -f k8s/namespace.yml

# 2. Destroy all 84 AWS resources cleanly
cd ~/AI-BankApp-DevOps/terraform
export AWS_REGION=us-west-2
export AWS_DEFAULT_REGION=us-west-2
terraform destroy -auto-approve
rm -f tfplan

# 3. Verify zero billable resources remain in us-west-2
aws eks list-clusters --region us-west-2
aws ec2 describe-nat-gateways --region us-west-2 --filter Name=state,Values=available --query 'NatGateways[].NatGatewayId'
```

* **Teardown Result:** `Destroy complete! Resources: 84 destroyed.` (VPC deleted cleanly in `1s` with zero `DependencyViolation`).
* **Post-Destroy Audit:** `aws eks list-clusters` returned `{"clusters": []}` and active NAT Gateways returned `[]`.
