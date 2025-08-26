# ETPA DevOps Assignment – Complete Solution

This repository provisions an **EKS cluster in private subnets** via Terraform and deploys **httpbin** with two ingress paths:
- `/get` exposed **publicly** through an internet-facing NLB (via `nginx-external`).
- `/post` exposed **privately** through a VPC-internal NLB (via `nginx-internal`).

## 0) Prerequisites

- Terraform >= 1.5
- AWS CLI v2 configured with credentials and permissions
- kubectl
- Helm 3
- jq (used in validation commands)

Default AWS region: **eu-west-1** (override with `-var="region=eu-central-1"` etc.).

## 1) Provision EKS with Terraform

```bash
cd terraform
terraform init
terraform plan -out plan.tfplan
terraform apply -auto-approve plan.tfplan
```

Grab kubeconfig:
```bash
aws eks update-kubeconfig --name etpa-eks --region $(terraform output -raw region)
```

> If you changed `cluster_name` via `-var="cluster_name=..."`, use that name above.

## 2) Install two ingress controllers (NGINX)

Create namespaces:
```bash
kubectl create ns ingress-external || true
kubectl create ns ingress-internal || true
```

Add repo and install controllers:
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm upgrade --install nginx-external ingress-nginx/ingress-nginx   -n ingress-external   -f ../helm/external/values.yaml

helm upgrade --install nginx-internal ingress-nginx/ingress-nginx   -n ingress-internal   -f ../helm/internal/values.yaml
```

Wait for EXTERNAL-IP/hostname on both services:
```bash
kubectl get svc -n ingress-external nginx-external-ingress-nginx-controller -w
kubectl get svc -n ingress-internal nginx-internal-ingress-nginx-controller -w
```

## 3) Deploy the application

```bash
kubectl apply -f ../k8s/namespace.yaml
kubectl apply -f ../k8s/deployment.yaml -f ../k8s/service.yaml
kubectl apply -f ../k8s/ingress-public.yaml -f ../k8s/ingress-internal.yaml
```

## 4) Validate routing

### Public `/get`

Get external NLB hostname:
```bash
EXT_HOST=$(kubectl get svc -n ingress-external nginx-external-ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "$EXT_HOST"
```

Test (from your machine, public internet):
```bash
curl -s "http://$EXT_HOST/get" | jq .
# Should return JSON from httpbin /get endpoint (200)
curl -i -X POST "http://$EXT_HOST/post" | head -n 1
# Expect a 404 here (POST is not exposed on the public ingress)
```

### Private `/post`

Get internal NLB hostname:
```bash
INT_HOST=$(kubectl get svc -n ingress-internal nginx-internal-ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "$INT_HOST"
```

Exec into a temporary pod inside the cluster (so we’re in the VPC):
```bash
kubectl run curl -n httpbin --image=curlimages/curl:8.7.1 -it --rm --restart=Never -- /bin/sh -lc '
  echo "Testing internal POST...";
  curl -s -X POST "http://$INT_HOST/post" -d "{"ok":true}" -H "Content-Type: application/json" | jq .
  echo "Testing /get on internal (should 404)...";
  curl -i "http://$INT_HOST/get" | head -n 1
'
```

## 5) Clean up

```bash
cd terraform
terraform destroy
```

## Notes

- EKS nodes run in **private subnets**; only the external NGINX Service allocates an **internet-facing** NLB from public subnets. The internal NGINX Service allocates a **VPC-internal** NLB from private subnets.
- Subnets are tagged for ELB discovery:
  - Public: `kubernetes.io/role/elb = 1`
  - Private: `kubernetes.io/role/internal-elb = 1`
  - All: `kubernetes.io/cluster/<cluster-name> = shared`
- If using a different region or needing more AZs, adjust `terraform/main.tf` (the `slice(..., 0, 2)` line and subnet CIDRs) accordingly.

## How to Run (copy‑paste ready)

> Prereqs: Terraform, kubectl, Helm, AWS CLI configured with sufficient permissions (EKS/IAM/ELB), and a default VPC quota that supports 1 NLB per controller.

### 1) Provision AWS resources (VPC + EKS)
```bash
cd terraform
terraform init
terraform apply -auto-approve
aws eks update-kubeconfig --name $(terraform output -raw cluster_name) --region $(terraform output -raw region)
```

### 2) Install two ingress-nginx controllers (external + internal)
```bash
kubectl create ns ingress-external || true
kubectl create ns ingress-internal || true

helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Internet-facing NLB
helm upgrade --install nginx-external ingress-nginx/ingress-nginx   -n ingress-external   -f ../helm/external/values.yaml   --create-namespace

# Internal NLB
helm upgrade --install nginx-internal ingress-nginx/ingress-nginx   -n ingress-internal   -f ../helm/internal/values.yaml   --create-namespace
```

### 3) Deploy the sample app and Ingresses
```bash
kubectl apply -f ../k8s/namespace.yaml
kubectl apply -f ../k8s/deployment.yaml -f ../k8s/service.yaml
kubectl apply -f ../k8s/ingress-public.yaml -f ../k8s/ingress-internal.yaml
```

### 4) Validate routing
Get the LoadBalancer hostnames:
```bash
EXT_HOST=$(kubectl get svc -n ingress-external nginx-external-ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
INT_HOST=$(kubectl get svc -n ingress-internal  nginx-internal-ingress-nginx-controller  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "External LB: $EXT_HOST"
echo "Internal LB: $INT_HOST"
```

- Public path (`/get`) should be reachable:
```bash
curl -i "http://$EXT_HOST/get" | head -n 1   # expect 200 OK
```

- Public should **not** expose `/post`:
```bash
curl -i -X POST "http://$EXT_HOST/post" | head -n 1   # expect 404/Not found
```

- Internal `/post` should be reachable **from inside the cluster**:
```bash
kubectl run curl -n httpbin --image=curlimages/curl:8.9.1 -it --rm --restart=Never --   sh -lc "curl -i -X POST http://$INT_HOST/post | head -n 1"
```

### 5) Costs & cleanup
> EKS control plane and NLBs are **not** free-tier. Keep nodegroup `desired_size = 1` and Deployment `replicas: 1` for demos.

Destroy when done:
```bash
cd terraform
terraform destroy -auto-approve
```
