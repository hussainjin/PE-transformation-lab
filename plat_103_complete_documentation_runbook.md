# 🧩 PLAT-103: Programmatic Control Planes & Crossplane Composition Functions

> **How to Use This File in Notion:**
>
> 1. Import or paste this `README.md` into your **`PLAT-103`** ticket page inside Notion (`Import → Text & Markdown`, or copy-paste directly into a page).
>
> 2. Every concept, installed component, command, and troubleshooting incident from our lab session is documented below so you can revisit it anytime or walk through it in Senior Platform Engineer interviews.

## 🎯 Ticket Summary & Learning Objectives

* **Ticket ID:** `PLAT-103`

* **Theme:** Moving from static YAML/HCL templates to programmatic control planes using Crossplane Composition Functions (`mode: Pipeline`).

* **What We Built:** A namespaced `ServiceBackend` custom API (`platform.acme.io/v1alpha1`) backed by a `Composition` using `function-python` and `provider-kubernetes` (`kubernetes.m.crossplane.io/v1alpha1`). When a developer submits a `ServiceBackend` manifest for `payments-api` (`environment: prod`, `size: large`, `enableReceiptsBucket: true`) in the `payments-team` namespace, Crossplane dynamically evaluates Python logic and provisions policy-compliant `ConfigMap` resources (`payments-api-db-config` and `payments-api-receipts-bucket`), then reconciles and self-heals them.

## 🧠 In-Depth Concepts: Why Programmatic Control Planes Matter

### 1. From Imperative CI Pipelines to Declarative Control Planes

* **Traditional CI-Driven Terraform:** Runs `terraform apply` inside a pipeline (Jenkins, GitHub Actions, GitLab CI) and relies on a state file. Drift is only discovered when a future pipeline executes `terraform plan`, leaving a window where out-of-band or manual changes go unnoticed until the next run.

* **Crossplane Control Plane:** Stores desired state as Kubernetes API objects in `etcd` and runs continuous reconciliation loops. Crossplane repeatedly observes actual state vs. desired state and reconciles differences automatically.

### 2. Why Composition Functions (`mode: Pipeline`) Replace Legacy YAML Patching

* In older Crossplane patterns, complex conditional logic and loops required heavy YAML `patches` and `transforms`, which become hard to read and maintain as platform rules grow.

* With **`mode: Pipeline`**, Crossplane sends a `RunFunctionRequest` (containing the observed composite resource and observed composed resources) to one or more **Composition Functions** and receives a `RunFunctionResponse` containing the desired resources.

* Writing logic inside a Composition Function (such as `function-python`) lets platform engineers use real conditionals, mappings, and guardrails—for example:

  * Mapping `size` (`small`, `medium`, `large`) to instance classes (`db.t4g.micro`, `db.t4g.medium`, `db.r6g.large`).

  * Enforcing `MULTI_AZ_ENABLED: "true"` automatically when `environment == "prod"` and `"false"` otherwise.

  * Conditionally creating optional resources (like `payments-api-receipts-bucket`) only when requested (`enableReceiptsBucket: true`).

### 3. Namespaced Composite Resources & Namespaced Managed Resources

* Because `ServiceBackend` is defined with `scope: Namespaced`, its composed resources must match its scoping model.

* Using the namespaced `kubernetes.m.crossplane.io/v1alpha1` `Object` resource and a `ClusterProviderConfig` (`kind: ClusterProviderConfig`) allows a namespaced composite resource to compose namespaced `Object` resources inside the target namespace (`payments-team`).

## 📦 What We Installed & Why Each Component Is Significant

| Component / Resource | Package / API Version | Role & Why It Matters in Platform Engineering | 
| ----- | ----- | ----- | 
| **Crossplane Core** | Helm (`crossplane-stable/crossplane`) in `crossplane-system` | Turns the Kubernetes cluster into an extensible control plane that installs packages, runs controllers, and reconciles composite resources. | 
| **XRD (`ServiceBackend`)** | `apiextensions.crossplane.io/v2` (`platform.acme.io/v1alpha1`) | Defines the developer-facing API contract and OpenAPI v3 schema validation (such as `enum` constraints on `environment` and `size`). | 
| **`provider-kubernetes`** | `xpkg.crossplane.io/crossplane-contrib/provider-kubernetes:v1.4.1` | Teaches Crossplane how to manage Kubernetes API resources (`ConfigMap`, etc.) as Crossplane `Object` resources with reconciliation and drift management. | 
| **`function-python`** | `xpkg.crossplane.io/crossplane-contrib/function-python:v0.1.0` | Executes an inline Python `compose(req, rsp)` script inside a Composition pipeline so platform rules are written in code rather than brittle YAML patches. | 
| **`ClusterRoleBinding`** | `rbac.authorization.k8s.io/v1` (`cluster-admin` bound to provider SA) | Grants the `provider-kubernetes` controller service account permissions to create and manage target Kubernetes resources in the cluster. | 
| **`ClusterProviderConfig`** | `kubernetes.m.crossplane.io/v1alpha1` (`name: default`) | Tells `provider-kubernetes` how to authenticate to the target cluster (`source: InjectedIdentity` uses the pod's in-cluster identity). | 
| **`Composition`** | `apiextensions.crossplane.io/v1` (`name: servicebackend-python`) | Connects the `ServiceBackend` composite type to the `function-python` pipeline step to generate desired composed resources. | 
| **`ServiceBackend` Instance** | `platform.acme.io/v1alpha1` (`payments-api` in `payments-team`) | Represents a developer's self-service infrastructure request (`environment: prod`, `size: large`, `enableReceiptsBucket: true`). | 

## 🛠️ Complete Command Reference (In Sequence)

### 1. Cluster & Crossplane Baseline Setup

```bash
kubectl get nodes

helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update
helm install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system \
  --create-namespace \
  --wait

kubectl get pods -n crossplane-system
```

### 2. Apply the `ServiceBackend` CompositeResourceDefinition (XRD)

```bash
cat <<EOF > xrd-servicebackend.yaml
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: servicebackends.platform.acme.io
spec:
  scope: Namespaced
  group: platform.acme.io
  names:
    kind: ServiceBackend
    plural: servicebackends
  versions:
  - name: v1alpha1
    served: true
    referenceable: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: ["environment", "size"]
            properties:
              environment:
                type: string
                enum: ["dev", "staging", "prod"]
              size:
                type: string
                enum: ["small", "medium", "large"]
              enableReceiptsBucket:
                type: boolean
                default: false
EOF

kubectl apply -f xrd-servicebackend.yaml
kubectl get crd servicebackends.platform.acme.io
kubectl explain servicebackend.spec
```

### 3. Install `provider-kubernetes` and `function-python`

```bash
cat <<EOF | kubectl apply -f -
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-kubernetes
spec:
  package: xpkg.crossplane.io/crossplane-contrib/provider-kubernetes:v0.15.0
---
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-python
spec:
  package: xpkg.crossplane.io/crossplane-contrib/function-python:v0.1.0
EOF

kubectl get providers,functions
kubectl describe provider provider-kubernetes
kubectl get providerrevisions -o wide
```

### 4. Patch `provider-kubernetes` to a Valid Release Tag & Bind RBAC

```bash
curl -s https://xpkg.upbound.io/v2/crossplane-contrib/provider-kubernetes/tags/list | tr ',' '\n' | grep -E '"v[0-9]+\.[0-9]+\.[0-9]+"' | tail -n 5

kubectl patch provider provider-kubernetes --type='merge' -p '{"spec":{"package":"xpkg.upbound.io/crossplane-contrib/provider-kubernetes:v0.16.0"}}'
kubectl patch provider provider-kubernetes --type='merge' -p '{"spec":{"package":"xpkg.crossplane.io/crossplane-contrib/provider-kubernetes:v1.4.1"}}'
kubectl get providers -w

SA=$(kubectl get sa -n crossplane-system -o name | grep provider-kubernetes)
kubectl create clusterrolebinding provider-kubernetes-admin \
  --clusterrole=cluster-admin \
  --serviceaccount=crossplane-system:${SA#serviceaccount/}
```

### 5. Create `ClusterProviderConfig` and Python Pipeline `Composition`

```bash
cat <<EOF | kubectl apply -f -
apiVersion: kubernetes.m.crossplane.io/v1alpha1
kind: ClusterProviderConfig
metadata:
  name: default
spec:
  credentials:
    source: InjectedIdentity
---
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: servicebackend-python
spec:
  compositeTypeRef:
    apiVersion: platform.acme.io/v1alpha1
    kind: ServiceBackend
  mode: Pipeline
  pipeline:
  - step: generate-platform-resources
    functionRef:
      name: function-python
    input:
      apiVersion: python.fn.crossplane.io/v1beta1
      kind: Script
      script: |
        def compose(req, rsp):
          xr = req.observed.composite.resource
          name = xr["metadata"]["name"]
          ns = xr["metadata"]["namespace"]
          spec = xr["spec"]
          env = spec["environment"]
          size = spec["size"]

          try:
            enable_bucket = bool(spec["enableReceiptsBucket"])
          except Exception:
            enable_bucket = False

          db_tier = {"small": "db.t4g.micro", "medium": "db.t4g.medium", "large": "db.r6g.large"}[size]
          multi_az = "true" if env == "prod" else "false"

          rsp.desired.resources["db-config"].resource = {
            "apiVersion": "kubernetes.m.crossplane.io/v1alpha1",
            "kind": "Object",
            "metadata": {
              "name": f"{name}-db-config",
              "namespace": ns
            },
            "spec": {
              "forProvider": {
                "manifest": {
                  "apiVersion": "v1",
                  "kind": "ConfigMap",
                  "metadata": {
                    "name": f"{name}-db-config",
                    "namespace": ns,
                    "labels": {"managed-by": "platform", "env": env}
                  },
                  "data": {
                    "DB_INSTANCE_CLASS": db_tier,
                    "MULTI_AZ_ENABLED": multi_az,
                    "ENCRYPTION": "KMS-AES256"
                  }
                }
              },
              "providerConfigRef": {
                "kind": "ClusterProviderConfig",
                "name": "default"
              }
            }
          }

          if enable_bucket:
            rsp.desired.resources["receipts-bucket"].resource = {
              "apiVersion": "kubernetes.m.crossplane.io/v1alpha1",
              "kind": "Object",
              "metadata": {
                "name": f"{name}-receipts-bucket",
                "namespace": ns
              },
              "spec": {
                "forProvider": {
                  "manifest": {
                    "apiVersion": "v1",
                    "kind": "ConfigMap",
                    "metadata": {
                      "name": f"{name}-receipts-bucket",
                      "namespace": ns
                    },
                    "data": {
                      "BUCKET_NAME": f"acme-{env}-{name}-receipts",
                      "PUBLIC_ACCESS": "BLOCKED"
                    }
                  }
                },
                "providerConfigRef": {
                  "kind": "ClusterProviderConfig",
                  "name": "default"
                }
              }
            }
EOF

kubectl get providerconfig default
kubectl get composition servicebackend-python
```

### 6. Provision `payments-api` `ServiceBackend`, Inspect Resources & Test Reconciliation

```bash
kubectl create namespace payments-team

cat <<EOF | kubectl apply -f -
apiVersion: platform.acme.io/v1alpha1
kind: ServiceBackend
metadata:
  name: payments-api
  namespace: payments-team
spec:
  environment: prod
  size: large
  enableReceiptsBucket: true
EOF

kubectl get servicebackend -n payments-team
kubectl describe servicebackend payments-api -n payments-team | tail -n 25
kubectl logs -n crossplane-system -l pkg.crossplane.io/function=function-python --tail=30
kubectl get cm -n payments-team -o yaml
kubectl get objects.kubernetes.m.crossplane.io -n payments-team
kubectl describe objects.kubernetes.m.crossplane.io payments-api-db-config -n payments-team | tail -n 25
kubectl logs -n crossplane-system -l pkg.crossplane.io/provider=provider-kubernetes --tail=30
kubectl get objects.kubernetes.m.crossplane.io payments-api-db-config -n payments-team -o yaml

kubectl delete cm payments-api-db-config -n payments-team --ignore-not-found
kubectl get cm -n payments-team -w

kubectl annotate servicebackend payments-api -n payments-team \
  crossplane.io/reconcile-now="$(date +%s)" --overwrite
kubectl get cm -n payments-team

kubectl delete objects.kubernetes.m.crossplane.io payments-api-db-config -n payments-team
kubectl get cm -n payments-team -w
```

## 🚨 Troubleshooting Log: Every Error We Saw, Why It Happened & How We Fixed It

### Error 1: `error: serviceaccount must be <namespace>:<name>`

* **What Happened:** Running `kubectl create clusterrolebinding provider-kubernetes-admin --clusterrole=cluster-admin --serviceaccount=crossplane-system:${SA#serviceaccount/}` failed because `$SA` was empty.

* **Why:** `provider-kubernetes` had only been applied 27 seconds earlier and was still in `INSTALLED: False` / `HEALTHY: False`, so its `ServiceAccount` did not exist yet.

* **How We Fixed It:** Waited until `provider-kubernetes` was installed and healthy before looking up the `ServiceAccount` and creating the `ClusterRoleBinding`.

### Error 2: `MANIFEST_UNKNOWN: manifest unknown` (`v0.15.0` and `v0.16.0`)

* **What Happened:** `kubectl describe provider provider-kubernetes` reported `UnpackPackage` warnings (`404 Not Found` / `MANIFEST_UNKNOWN`) for `xpkg.crossplane.io/crossplane-contrib/provider-kubernetes:v0.15.0` and `xpkg.upbound.io/crossplane-contrib/provider-kubernetes:v0.16.0`, and `kubectl get providerrevisions` returned no resources.

* **Why:** Those specific version tags were not available under those package paths/registries.

* **How We Fixed It:** Patched `provider-kubernetes` to a valid released tag (`xpkg.crossplane.io/crossplane-contrib/provider-kubernetes:v1.4.1`) and confirmed `INSTALLED: True` and `HEALTHY: True`.

### Error 3: Empty Output from `curl .../tags/list`

* **What Happened:** Running `curl -s https://xpkg.upbound.io/v2/crossplane-contrib/provider-kubernetes/tags/list | tr ',' '\n' | grep -E '"v[0-9]+\.[0-9]+\.[0-9]+"' | tail -n 5` returned no output.

* **Why:** Registry `/v2/.../tags/list` endpoints often require auth tokens or return unfiltered/empty responses in sandbox shells.

* **How We Fixed It:** Bypassed the `/tags/list` probe and patched directly to the known valid tag `v1.4.1`.

### Error 4: `kubectl get providerconfig default composition servicebackend-python` (`NotFound`)

* **What Happened:** `kubectl` reported `providerconfigs.kubernetes.crossplane.io "composition"` and `"servicebackend-python"` not found, while `default` showed `AGE 60s`.

* **Why:** Passing multiple resource types to `kubectl get` requires comma-separated resource types (`providerconfig,composition`); without a comma, `kubectl` treated `composition` and `servicebackend-python` as names of `ProviderConfig` objects.

* **How We Fixed It:** Queried `kubectl get providerconfig default` and `kubectl get composition servicebackend-python` separately.

### Error 5: `Unexpected <class 'AttributeError'>: get` in `function-python`

* **What Happened:** `kubectl describe servicebackend payments-api -n payments-team` showed `ReconcileError` with `Unexpected <class 'AttributeError'>: get` inside `function-python`.

* **Why:** `xr["spec"]` inside `function-python` is a Crossplane wrapper object rather than a plain Python `dict`, so calling `.get("enableReceiptsBucket", False)` raised `AttributeError: get`.

* **How We Fixed It:** Replaced `.get(...)` with a `try/except` lookup (`bool(spec["enableReceiptsBucket"])` with fallback `False`) and assigned `rsp.desired.resources[...].resource = {...}` directly.

### Error 6: `cannot apply cluster scoped composed resource ... for a namespaced composite resource`

* **What Happened:** `ServiceBackend` failed to compose resources with `cannot apply cluster scoped composed resource "db-config" (a Object named ) for a namespaced composite resource` and `"receipts-bucket"`.

* **Why:** `ServiceBackend` had `scope: Namespaced`, whereas `kubernetes.crossplane.io/v1alpha2` `Object` was cluster-scoped.

* **How We Fixed It:** Switched the composed resources to namespaced `kubernetes.m.crossplane.io/v1alpha1` `Object` resources inside `ns` (`payments-team`) and used `ClusterProviderConfig` (`kind: ClusterProviderConfig`, `name: default`).

### Error 7: `payments-api-db-config` Not Reappearing Immediately After `kubectl delete cm`

* **What Happened:** After deleting `payments-api-db-config` with `kubectl delete cm payments-api-db-config -n payments-team`, `kubectl get cm -n payments-team -w` showed `payments-api-receipts-bucket` while `payments-api-db-config` was not immediately recreated, and `payments-api` still showed `READY: False`. Meanwhile, `kubectl get objects.kubernetes.m.crossplane.io -n payments-team` showed `payments-api-db-config` with `SYNCED: True` and `READY: True`.

* **Why:** The underlying `ConfigMap` had been manually deleted while the Crossplane `Object` wrapper still existed, and the controller had not re-created the underlying `ConfigMap` in that watch window.

* **How We Fixed It:** Deleted the Crossplane `Object` wrapper (`kubectl delete objects.kubernetes.m.crossplane.io payments-api-db-config -n payments-team`), prompting Crossplane to recreate both the `Object` and its underlying `ConfigMap` (`payments-api-db-config` reappeared with `DATA 3`).

## ✅ Interview Readiness Checklist for `PLAT-103`

* Can you explain why Crossplane's reconciliation loop differs from running `terraform apply` in CI?

* Can you explain when to use a Composition Function (`mode: Pipeline`) instead of static YAML patches?

* Can you explain why `scope: Namespaced` composite resources require namespaced composed resources (`kubernetes.m.crossplane.io/v1alpha1` `Object`) and proper RBAC/ProviderConfig wiring?

* Can you walk through how you diagnosed `MANIFEST_UNKNOWN`, `AttributeError: get`, and scope mismatches using `kubectl describe` and pod logs?