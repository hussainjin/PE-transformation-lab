In PLAT-103, you used kubectl apply to create a ServiceBackend resource and watched Crossplane reconcile and self-heal its composed resources. In real platform engineering, developers and platform engineers rarely run manual kubectl apply commands against production—instead, Git is the single source of truth, and a GitOps controller continuously pulls desired state from Git into the cluster.

# 🚀 PLAT-104: GitOps Delivery & ArgoCD

> **How to Use This File in Notion:**
> 1. Import or paste this `README.md` into your **`PLAT-104`** ticket page inside Notion (`Import → Text & Markdown`, or copy-paste directly into a page).
> 2. This runbook pairs with **`PLAT-103`** (Crossplane Composition Functions) to show how GitOps delivery and control-plane reconciliation work together in a modern internal developer platform.

---

## 🎯 Ticket Summary & Learning Objectives

* **Ticket ID:** `PLAT-104`
* **Theme:** Declarative, pull-based GitOps delivery with **ArgoCD**—making Git the single source of truth for Kubernetes and Crossplane manifests.
* **What We Built / Deployed:**
  * Installed **ArgoCD** into the `argocd` namespace.
  * Configured a declarative ArgoCD `Application` (`payments-platform`) pointing to a Git repository (`argocd-example-apps/guestbook`) targeting the `payments-team` namespace.
  * Enabled automated sync policies (`prune: true`, `selfHeal: true`) and retrieved the initial `admin` password for UI/CLI access.

---

## 🧠 In-Depth Concepts: Why GitOps & ArgoCD Matter for Platform Teams

### 1. Declarative Desired State in Git
* Every change to an application or platform resource (`ServiceBackend`, `Deployment`, `Service`, `ConfigMap`) goes through a Git commit or Pull Request.
* This provides an **immutable audit trail**, peer review, branch protection, and instant rollback (`git revert`).

### 2. Pull vs. Push Delivery
* **Traditional Push Model (CI-driven):** A CI pipeline (`Jenkins`, `GitHub Actions`, `GitLab CI`) stores cluster credentials and pushes `kubectl apply` or `helm upgrade` directly to Kubernetes. If the CI runner is compromised, attackers gain direct access to production clusters.
* **Pull Model (GitOps with ArgoCD):** ArgoCD runs **inside** the Kubernetes cluster, watches the Git repository, and pulls desired state into the cluster. Cluster credentials stay inside the cluster, shrinking the blast radius and enabling continuous drift detection.

### 3. Automated Sync, Prune, and Self-Heal
* **`automated.selfHeal: true`:** If someone manually edits or deletes a live resource in the cluster, ArgoCD detects drift against Git and automatically restores the desired Git state.
* **`automated.prune: true`:** If a manifest is deleted from Git, ArgoCD automatically removes the corresponding live resource from the cluster so orphaned resources do not linger.

### 4. How ArgoCD + Crossplane Work Together
In a real platform engineering stack, **ArgoCD** and **Crossplane** form a two-layer reconciliation loop:
1. **Developer / Platform Engineer** opens a PR modifying a high-level `ServiceBackend` YAML in Git.
2. **ArgoCD** detects the Git commit and syncs the `ServiceBackend` resource into the cluster (`payments-team`).
3. **Crossplane** watches the `ServiceBackend` resource in `etcd`, executes `function-python` (`PLAT-103`), and continuously reconciles the underlying `Object`, `ConfigMap`, or cloud resources.

---

## 📦 What We Installed & Why Each Component Is Significant

| Component / Resource | Namespace / API Version | Role & Why It Matters |
| :--- | :--- | :--- |
| **ArgoCD Core** | `argocd` (upstream `install.yaml`) | Provides the GitOps control plane that continuously compares Git repositories against live cluster state. |
| **`argocd-server`** | `argocd` (`Deployment`) | Serves the ArgoCD Web UI, gRPC API, and REST API for operators and CI integrations. |
| **`argocd-application-controller`** | `argocd` (`StatefulSet` / `Deployment`) | Continuously monitors running applications, compares live vs. desired state, and triggers sync/self-heal/prune actions. |
| **`argocd-repo-server`** | `argocd` (`Deployment`) | Clones Git repositories, caches manifests, and renders Helm/Kustomize/plain YAML into Kubernetes objects. |
| **`Application` (`payments-platform`)** | `argoproj.io/v1alpha1` in `argocd` | Declares which Git repo/path maps to which cluster/namespace (`payments-team`) and defines sync policies. |
| **`argocd-initial-admin-secret`** | `Secret` in `argocd` | Stores the auto-generated initial `admin` password used to log into the ArgoCD UI/CLI on first setup. |

---

## 🛠️ Complete Command Reference (In Sequence)

### 1. Install ArgoCD into the `argocd` Namespace

```bash
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Verify core pods reach Running
kubectl get pods -n argocd
```

### 2. Create the Target Namespace & ArgoCD `Application`

```bash
kubectl create namespace payments-team --dry-run=client -o yaml | kubectl apply -f -

cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payments-platform
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: payments-team
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

### 3. Verify Sync Status & Resources in `payments-team`

```bash
kubectl get applications.argoproj.io payments-platform -n argocd
kubectl describe applications.argoproj.io payments-platform -n argocd
kubectl get all -n payments-team
```

### 4. Retrieve the Initial Admin Password (UI / CLI Access)

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Optional: Port-forward the ArgoCD UI locally
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

---

## 🚨 Quick Troubleshooting Reference

| Symptom | Likely Cause | Command to Diagnose / Fix |
| :--- | :--- | :--- |
| Pods stuck in `ContainerCreating` or `Pending` | Slow image pulls or limited sandbox CPU/memory | `kubectl describe pod -n argocd` |
| `Application` stuck in `Unknown` or `ComparisonError` | Network timeout reaching GitHub or invalid `path` | `kubectl describe application payments-platform -n argocd` |
| Live resources don't reappear after manual deletion | `selfHeal: true` not enabled or controller still reconciling | Check `spec.syncPolicy.automated.selfHeal: true` and `kubectl get events -n argocd` |
| `argocd-initial-admin-secret` missing | Secret deleted or ArgoCD install still initializing | `kubectl get secrets -n argocd` and confirm `argocd-server` is `Running` |

---

## ✅ Interview Readiness Checklist for `PLAT-104`

* Can you explain **why a pull-based GitOps model (ArgoCD) is more secure** than a push-based CI pipeline running `kubectl apply` against production?
* Can you explain the difference between **`selfHeal: true`** and **`prune: true`**?
* Can you describe the full request flow when a developer updates a `ServiceBackend` YAML in Git with **ArgoCD + Crossplane**?
* Can you explain the roles of `argocd-server`, `argocd-repo-server`, and `argocd-application-controller`?
