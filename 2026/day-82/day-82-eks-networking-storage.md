# Day 82: EKS Production Networking with Gateway API, Automated TLS & EBS Persistent Storage

Complete hands-on documentation for **Day 82** of the **#90DaysOfDevOps** challenge: replacing traditional Kubernetes Ingress with the **Kubernetes Gateway API** powered by **Envoy Gateway (`v1.4.0`)**, configuring cookie-based session persistence (`BackendTrafficPolicy`) for Spring Security, automating HTTPS via **cert-manager** and **Let's Encrypt (`HTTP-01` via Gateway API)**, validating dynamic **AWS EBS `gp3`** persistent storage and pod-delete survival, analyzing cluster resource budgets, and completing a zero-leak inside-out teardown.

---

## Task 1: Kubernetes Gateway API vs Traditional Ingress & Manifest Analysis

### Gateway API vs Ingress Comparison

| Feature | Traditional Ingress (`networking.k8s.io/v1`) | Kubernetes Gateway API (`gateway.networking.k8s.io/v1`) |
| :--- | :--- | :--- |
| **API Maturity** | Stable, feature-frozen | **GA since Kubernetes 1.26+** (official successor to Ingress) |
| **Role Separation** | Single resource mixes infra, ops, and app rules | **3-tier separation:** `GatewayClass` (Infra) -> `Gateway` (Ops) -> `HTTPRoute` (Dev) |
| **Traffic Splitting** | Not natively supported (annotation hacks) | **Built-in** weighted backends (`weight` on `backendRefs`) |
| **Header / Query Matching** | Controller-specific annotations | **Native** match rules inside `HTTPRoute` |
| **Protocol Support** | HTTP / HTTPS only (L7) | HTTP, HTTPS, gRPC (`GRPCRoute`), TLS (`TLSRoute`), TCP/UDP |
| **TLS Management** | `spec.tls` + custom annotations | **Native** per-listener TLS termination in `Gateway` |
| **Session Affinity** | Non-standard controller annotations | Standardized policy attachment (`BackendTrafficPolicy` in Envoy Gateway) |

### Gateway API Production Traffic Architecture

```text
[Internet / Browser]
        │
        ▼
[AWS Load Balancer (NLB/ELB)]  <-- Auto-provisioned by Envoy Gateway in Public Subnets
        │
        ▼
[Gateway: bankapp-gateway]     <-- Envoy Proxy Data Plane Pod (envoy-gateway-system)
  ├── Listener: http  (Port 80)    -> allowedRoutes: from All (ACME HTTP-01 challenge)
  └── Listener: https (Port 443)   -> TLS Terminate via Secret (bankapp-tls) | from Same
        │
        ▼
[HTTPRoute: bankapp-route]     <-- PathPrefix "/" + BackendTrafficPolicy (BANKAPP_AFFINITY)
        │
        ▼
[Service: bankapp-service:8080]
        │
        ▼
[Pods: bankapp (2–4 replicas)] <-- Cookie hash pins each browser session to one pod
```

### Gateway API Resources Explained (`k8s/gateway.yml`)

1. **`GatewayClass` (`envoy-gateway`):** Cluster-scoped resource that declares which controller manages Gateways (`controllerName: gateway.envoyproxy.io/gatewayclass-controller`).
2. **`Gateway` (`bankapp-gateway`):** Defines the external entry point with HTTP (`80`) and HTTPS (`443`) listeners, references the `bankapp-tls` Secret for TLS termination, and carries the `cert-manager.io/cluster-issuer: letsencrypt-prod` annotation to trigger automatic certificate issuance. Port `80` allows routes from `All` namespaces so `cert-manager` can attach its temporary HTTP-01 solver route, while Port `443` restricts routes to the `Same` namespace (`bankapp`).
3. **`HTTPRoute` (`bankapp-route`):** Attaches to both `http` and `https` listeners on `bankapp-gateway` and forwards matching hostname traffic (`PathPrefix: /`) to `bankapp-service:8080`.
4. **`BackendTrafficPolicy` (`bankapp-session`):** Envoy Gateway extension CRD (`gateway.envoyproxy.io/v1alpha1`) targeting `HTTPRoute/bankapp-route` to apply `ConsistentHash` cookie-based load balancing (`BANKAPP_AFFINITY`, `ttl: 3600s`).

### Why Cookie-Based Session Affinity Is Required for AI-BankApp

Envoy Gateway bypasses Kubernetes `Service` (`kube-proxy`) and load-balances directly to pod IPs (`EndpointSlices`), so standard Service `sessionAffinity` does not apply. Because AI-BankApp uses **Spring Security** with stateful in-memory HTTP sessions (`JSESSIONID`) and CSRF tokens (`<meta name="_csrf">`), sending consecutive requests from the same browser to different `bankapp` replicas breaks CSRF validation and logs the user out. The `BANKAPP_AFFINITY` cookie hashes each client consistently to the same backend pod for `3600s`.

![Task 1 - Inspecting Gateway API Manifests on feat/gitops](./screenshots/task1-gateway-manifests.png)

---

## Task 2: Re-provision EKS & Install Envoy Gateway (`v1.4.0`)

Re-provisioned the 3-AZ `bankapp-eks` (`v1.35.12-eks-5a71a98`) cluster in `us-west-2` with Terraform (`3x t3.medium` AL2023 nodes: `10.0.4.118`, `10.0.5.144`, `10.0.6.130`), updated `kubeconfig`, and installed Envoy Gateway via its OCI Helm chart.

### Commands Executed

```bash
helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm \
  --version v1.4.0 \
  -n envoy-gateway-system \
  --create-namespace \
  --wait

helm list -n envoy-gateway-system
kubectl get pods -n envoy-gateway-system -o wide
kubectl get crd gateways.gateway.networking.k8s.io 2>/dev/null || \
  kubectl apply -f [https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml](https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml)
kubectl get crd | grep -E "gateway\.networking\.k8s\.io|gateway\.envoyproxy\.io"
kubectl get gatewayclass
```

### Verified Results
* **Helm Release:** `envoy-gateway` (`gateway-helm-v1.4.0`, Status: `deployed`) in `envoy-gateway-system`.
* **Control Plane Pod:** `envoy-gateway-6b6b4c576-ld68l` (`1/1 Running`, `0` restarts, IP `10.0.6.24`).
* **CRDs Installed (17 Total):** All standard Kubernetes Gateway API CRDs (`gatewayclasses`, `gateways`, `httproutes`, `grpcroutes`, `tcproutes`, `tlsroutes`, `udproutes`, `referencegrants`, `backendtlspolicies`) and Envoy extension CRDs (`backendtrafficpolicies`, `clienttrafficpolicies`, `securitypolicies`, `envoyproxies`, `backends`, `envoyextensionpolicies`, `envoypatchpolicies`, `httproutefilters`).
* **Real Observation:** `kubectl get gatewayclass` initially returned `No resources found` because the Helm chart installs the controller only; `GatewayClass/envoy-gateway` is registered when `k8s/gateway.yml` is applied in Task 3.

![Task 2 - Envoy Gateway v1.4.0 Installed & 17 Gateway API / Envoy CRDs Verified](./screenshots/task2-envoy-gateway-install.png)

---

## Task 3: Deploy AI-BankApp & Expose via Gateway API

Deployed all 10 core AI-BankApp manifests into the `bankapp` namespace (`mysql`, `ollama`, and `2` steady-state `bankapp` pods `1/1 Running`), then applied `k8s/gateway.yml`.

### Commands Executed

```bash
kubectl apply -f k8s/gateway.yml
kubectl get gatewayclass
kubectl get gateway -n bankapp
kubectl get httproute -n bankapp
kubectl get backendtrafficpolicy -n bankapp
kubectl get pods,svc -n envoy-gateway-system

export GATEWAY_ADDR=$(kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}')
curl -i -s "http://$GATEWAY_ADDR/login" | head -n 10
curl -i -s -H "Host: 52.43.73.130.nip.io" "http://$GATEWAY_ADDR/login" | head -n 20
```

### Verified Results & Live Proofs
* **GatewayClass:** `envoy-gateway` -> `ACCEPTED: True`
* **Gateway:** `bankapp-gateway` -> `PROGRAMMED: True`, Address: `a9dc549da5a2d4a3fbaa3c83e6472e01-1683317762.us-west-2.elb.amazonaws.com`
* **Data Plane Auto-Created (`envoy-gateway-system`):**
  * Pod: `envoy-bankapp-bankapp-gateway-1a1eb035-58854c5496-9gr4q` (`2/2 Running`)
  * Service: `envoy-bankapp-bankapp-gateway-1a1eb035` (`type: LoadBalancer`, initially exposing only `80:30785/TCP` because `bankapp-tls` did not exist yet)
* **Host-Header Routing Proof:**
  * Direct curl without matching `Host` header -> **`HTTP/1.1 404 Not Found`** (confirming strict `HTTPRoute.spec.hostnames` matching).
  * Curl with `-H "Host: 52.43.73.130.nip.io"` -> **`HTTP/1.1 200 OK`** with all three session/security artifacts verified live:
    * `set-cookie: JSESSIONID=...; Path=/; HttpOnly`
    * `set-cookie: BANKAPP_AFFINITY="a25db41cf94e9538"; Max-Age=3600; HttpOnly`
    * `<meta name="_csrf" content="..."/>`

![Task 3 - Gateway Address (AWS LB), HTTPRoute, BackendTrafficPolicy & Cookie Proof](./screenshots/task3-gateway-nlb.png)

---

## Task 4: Automated TLS with `cert-manager` & Let's Encrypt

### How `cert-manager` Automates TLS with Gateway API
1. `cert-manager` (installed with `--set crds.enabled=true` and `--set config.enableGatewayAPI=true`) watches `Gateway` resources carrying `cert-manager.io/cluster-issuer: letsencrypt-prod` via its `gateway-shim` controller.
2. It automatically creates a `Certificate`, `CertificateRequest`, and ACME `Order` for the HTTPS listener's `hostname`.
3. Let's Encrypt issues an **HTTP-01 challenge** to verify domain ownership.
4. `cert-manager` spins up a temporary solver pod and attaches a temporary `HTTPRoute` to `bankapp-gateway` on Port `80` (`allowedRoutes.namespaces.from: All`).
5. Let's Encrypt verifies `/.well-known/acme-challenge/<token>` and issues a signed production TLS certificate.
6. `cert-manager` stores the certificate and key in `Secret/bankapp-tls` (`kubernetes.io/tls`), deletes the temporary solver route, and Envoy Gateway dynamically opens Port `443` for HTTPS termination.

### Commands Executed & Live HTTPS Verification

```bash
kubectl get pods -n cert-manager -o wide
kubectl apply -f k8s/cert-manager.yml
kubectl get clusterissuer -o wide

export GATEWAY_ADDR=$(kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}')
export LB_IP=$(dig +short "$GATEWAY_ADDR" | head -n 1)
export HOSTNAME="${LB_IP}.nip.io"
sed "s/52.43.73.130.nip.io/${HOSTNAME}/g" k8s/gateway.yml | kubectl apply -f -

kubectl get certificate,certificaterequest,order,challenge -n bankapp
kubectl get secret bankapp-tls -n bankapp
kubectl get svc -n envoy-gateway-system
curl -Ik "https://$HOSTNAME/login" | head -n 15
```

### Verified Results
* **`cert-manager` Pods:** All 3 pods (`cert-manager`, `cert-manager-cainjector`, `cert-manager-webhook`) `1/1 Running` with `0` restarts.
* **`ClusterIssuer/letsencrypt-prod`:** `READY: True` (`The ACME account was registered with the ACME server`).
* **Resolved Wildcard Hostname:** `LB_IP = 44.239.250.36` -> `https://44.239.250.36.nip.io`.
* **Automated Issuance Complete:** `Certificate/bankapp-tls` `READY: True`, `CertificateRequest/bankapp-tls-1` `APPROVED: True / READY: True`, `Order` `STATE: valid`, `Secret/bankapp-tls` (`kubernetes.io/tls`, `DATA: 2`).
* **Dynamic Port 443 Activation:** Envoy's LoadBalancer Service automatically updated from `80:30785/TCP` to **`80:30785/TCP,443:30830/TCP`**.
* **Live HTTPS Proof (`curl -Ik https://44.239.250.36.nip.io/login`):** Returned **`HTTP/2 200`** with `JSESSIONID` upgraded to **`Secure; HttpOnly`**, **`strict-transport-security: max-age=31536000 ; includeSubDomains`**, and `BANKAPP_AFFINITY` intact.

![Task 4 - cert-manager ClusterIssuer, Valid Let's Encrypt Certificate & Live HTTPS HTTP/2 200](./screenshots/task4-cert-manager-tls.png)

---

## Task 5: EBS Persistent Storage & Live Persistence Verification

### Dynamic EBS Storage Flow on EKS

```text
[StorageClass: gp3]  (provisioner: ebs.csi.aws.com | WaitForFirstConsumer | Delete | Expandable)
        │
        ▼
[PVC: mysql-pvc (5Gi) / ollama-pvc (10Gi)]  (AccessMode: ReadWriteOnce)
        │
        ▼  (Scheduler places Pod in an AZ -> EBS CSI Controller creates EBS volume in SAME AZ)
[PV: pvc-e8cf1dc0... / pvc-71d2822a...]  <===>  [AWS EBS gp3 Volume (3000 IOPS baseline)]
        │
        ▼  (EBS CSI Node DaemonSet attaches block device & mounts ext4)
[Pod: mysql (/var/lib/mysql) & ollama (/root/.ollama)]
```

### Verified Storage State & Key EBS Concepts

| PVC Name | Status | Dynamically Provisioned PV | Capacity | Access Mode | StorageClass | Deployment Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `mysql-pvc` | `Bound` | `pvc-e8cf1dc0-bf7e-4311-ab31-2a710f11f4e0` | `5Gi` | `RWO` | `gp3` | `Recreate` |
| `ollama-pvc` | `Bound` | `pvc-71d2822a-d6c7-4f08-b6ad-7f19e49b0711` | `10Gi` | `RWO` | `gp3` | `Recreate` |

* **`WaitForFirstConsumer`:** Delays EBS volume creation until the pod is scheduled to a node, guaranteeing the volume is created in the exact same Availability Zone as the pod (preventing cross-AZ attach failures).
* **`ReadWriteOnce` (`RWO`) + `Recreate` Strategy:** An EBS volume attaches to only one EC2 node at a time. Using `Recreate` (confirmed via `kubectl get deploy mysql ollama`) terminates the old pod and detaches the volume before starting the new pod, avoiding `Multi-Attach` deadlocks.
* **`gp3` + `allowVolumeExpansion: true`:** Provides 3,000 baseline IOPS at lower cost than `gp2` and supports online volume expansion without recreating pods.
* **Real AWS CLI Tag Catch:** On EKS v1.35, the modern EBS CSI driver tags volumes with `ebs.csi.aws.com/cluster=true` rather than the legacy `kubernetes.io/created-by=ebs.csi.aws.com` tag.

### Live Pod-Delete Persistence Test

```bash
kubectl delete pod -n bankapp -l app=mysql
kubectl get pods -n bankapp -l app=mysql -w
kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"
```

* Deleted running pod `mysql-778d8d585d-xw5zz`; replacement pod `mysql-778d8d585d-fvbkr` re-attached the existing `5Gi` `gp3` EBS volume and reached `1/1 Running` in **`23s`** with all databases intact.

![Task 5 - Bound gp3 PVCs, PVs, Recreate Strategy & MySQL Pod-Delete Survival](./screenshots/task5-ebs-storage-persistence.png)

---

## Task 6: HPA, Node Capacity Budget & Clean Inside-Out Teardown

### AI-BankApp Resource Budget on `3x t3.medium` Worker Nodes

| Component | CPU Request | Memory Request | Instances | Max Total Requests |
| :--- | :--- | :--- | :--- | :--- |
| **BankApp (Spring Boot)** | `250m` | `256Mi` | `2–4` pods (HPA, 70% CPU) | `1000m` / `1Gi` |
| **MySQL 8.0** | `250m` | `256Mi` | `1` pod | `250m` / `256Mi` |
| **Ollama (TinyLlama)** | `900m` | `2Gi` | `1` pod | `900m` / `2Gi` |
| **Init Containers** | `50m` | `32Mi` | Temporary (startup) | Startup only |
| **System + Envoy + ArgoCD + cert-manager** | `~500m+` | `~500Mi–1Gi` | Per node | `~1500m+` / `~2–3Gi` |
| **Cluster Total Capacity (`3x t3.medium`)** | **`6000m` (6 vCPU)** | **`12Gi`** | 3 nodes | **Allocatable:** `~5790m` / `~10Gi` |

* **Capacity Insight:** Ollama is the heaviest single workload (`900m` CPU + `2Gi` RAM). At max HPA scale (4 BankApp pods), combined workload + platform requests cross `~3.6` cores, making 3x `t3.medium` nodes the minimum safe baseline after accounting for EKS kubelet/OS reservations (`Capacity` vs `Allocatable`).

### Clean Inside-Out Teardown & Post-Destroy Audit

Removed Kubernetes Gateway, cert-manager, and BankApp resources first so Envoy released the AWS Load Balancer and EBS CSI deleted both `gp3` volumes before running `terraform destroy`:

```bash
kubectl delete -f k8s/gateway.yml
kubectl delete -f k8s/cert-manager.yml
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

helm uninstall envoy-gateway -n envoy-gateway-system
helm uninstall cert-manager -n cert-manager

cd ~/AI-BankApp-DevOps/terraform
export AWS_REGION=us-west-2
export AWS_DEFAULT_REGION=us-west-2
terraform destroy -auto-approve
```

* **Teardown Result:** `Destroy complete! Resources: 84 destroyed.` (`bankapp-ng` `8m8s`, `bankapp-eks` `3m12s`, `vpc-0e6e33e647be817d2` destroyed in `1s` with zero `DependencyViolation`).
* **Post-Destroy Audit (`us-west-2`):** `aws eks list-clusters` -> `{"clusters": []}`, active NAT Gateways -> `[]`, CSI EBS volumes -> none remaining.

![Task 6 - HPA, Node Capacity & Clean Teardown Verification](./screenshots/task6-hpa-capacity-cleanup.png)
