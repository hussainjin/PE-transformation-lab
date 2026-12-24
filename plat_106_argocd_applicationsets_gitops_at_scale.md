# PLAT-106: ArgoCD ApplicationSets & GitOps at Scale

> **Notion Import Tip:** This document uses clean headings, tables, callout blockquotes, and fenced YAML/Bash blocks so it imports directly into Notion with minimal cleanup.

## Overview

In **PLAT-105**, you built golden-path Backstage Software Templates that open GitOps pull requests. **PLAT-106** takes the next step: **GitOps at scale**. Instead of hand-writing one ArgoCD `Application` YAML for every service and hoping someone applies them in the right order, you use an **ArgoCD `ApplicationSet`** to automatically generate `Application` objects from your repository layout and **sync waves / hooks** to ensure infrastructure is ready before the application starts.

### Lab Goal & Definition of Done

* **Lab Setup:** Install ArgoCD in a local **kind** (Kubernetes in Docker) cluster and configure an `ApplicationSet` using a **Git directory generator** watching `gitops-infra/apps/*`.
* **Done Criteria:**
  1. A merged app folder under `gitops-infra/apps/<app-name>` is automatically discovered and turned into an ArgoCD `Application`.
  2. Infrastructure resources are provisioned and healthy **before** the application workloads sync.
  3. The resulting `Application` is **Synced** and **Healthy** in ArgoCD.
  4. The service and its deployment/sync status are **visible in Backstage**.

---

## Core Concepts (In Plain Language)

### 1. Why ApplicationSets Matter at Scale
A plain ArgoCD `Application` is a 1-to-1 pointer: one manifest points to one Git path and one cluster/namespace. At 50 or 500 services, managing individual `Application` manifests creates drift, copy-paste bugs, and slow onboarding.

An **`ApplicationSet`** is a controller that watches a source (like a Git directory, Git file list, or cluster list) and **generates, updates, and prunes** ArgoCD `Application` resources automatically.

* **Think of it like this:** `ApplicationSet` is the *factory*; `Application` is the *product*.

### 2. Git Directory Generator (`gitops-infra/apps/*`)
The **Git directory generator** scans a Git repository and creates one generated `Application` per matching subdirectory.

* When a PR merges a new folder at `gitops-infra/apps/payments-api/`, ArgoCD sees the new directory and creates an `Application` for `payments-api`.
* When a folder is deleted and merged, pruning rules can clean up the generated `Application` (if configured safely).
* **Important nuance:** Directory generators are great for convention-based layouts, so every app folder should follow a predictable structure (for example, `kustomization.yaml` or Helm values) to avoid partial syncs.

### 3. Ordered Resource Sync: Sync Waves, Phases & Hooks
Kubernetes applies manifests in parallel by default, which causes race conditions (for example, a `Deployment` starting before a `Namespace`, `Secret`, `CRD`, or database/bucket resource is ready).

ArgoCD solves ordering with three mechanisms:

| Mechanism | When It Runs | Best Use Case |
| :--- | :--- | :--- |
| **Sync Phases** | `PreSync` -> `Sync` -> `PostSync` | Database migrations, smoke tests, notifications |
| **Sync Waves** | Numeric order inside a phase (`-5`, `0`, `1`, `10`) | Provisioning infra (`-1` or `0`) before apps (`5`) |
| **Resource Hooks** | Event-driven jobs (`PreSync`, `Sync`, `PostSync`, `SyncFail`) | One-off schema jobs, rollbacks, cleanup tasks |

> **Golden Rule for Ordering:** Put **infrastructure primitives** (namespaces, CRDs, RBAC, storage/DB claims) in lower sync waves (e.g., `-5` or `0`) and **application workloads** (Deployments, Services, Ingresses) in higher waves (e.g., `5` or `10`), paired with readiness checks so ArgoCD waits for health before moving forward.

### 4. Reconciliation, Self-Heal & Prune
* **Automated Sync:** ArgoCD continuously compares desired state (Git) with live state (cluster).
* **Self-Heal (`selfHeal: true`):** Reverts manual `kubectl edit` drift back to Git.
* **Prune (`prune: true`):** Deletes cluster resources removed from Git. Use carefully in production—pair with `Delete=false` or finalizers on stateful data so databases aren't accidentally wiped.

### 5. App-of-Apps vs. ApplicationSet
* **App-of-Apps:** A parent `Application` points to a folder of child `Application` YAMLs. Simple, but still requires generating child manifests.
* **ApplicationSet:** Uses generators and templates directly. Better for multi-env, multi-cluster, and self-service GitOps where Backstage PRs drop new folders into `gitops-infra/apps/*`.

### 6. Backstage Visibility (Single Pane of Glass)
Engineers shouldn't have to hunt across ArgoCD UIs to know if their service is healthy. Backstage bridges this using:
* **Catalog entities (`catalog-info.yaml`):** Ownership, system, APIs, dependencies.
* **ArgoCD annotations:** e.g., `argocd/app-name: payments-api` (or selector-based annotations depending on your plugin version) so the **CI/CD** tab shows Synced/Healthy status and revision history.

---

## Repository Layout for the Lab

```text
gitops-infra/
├── apps/
│   ├── _template-example/          # Optional reference (exclude via generator rules if needed)
│   └── payments-api/
│       ├── kustomization.yaml
│       ├── infra-namespace-config.yaml   # sync-wave: "0"
│       └── app-deployment.yaml           # sync-wave: "5"
└── argocd/
    └── applicationset-apps.yaml
```

---

## Step-by-Step Lab: ArgoCD in `kind` + ApplicationSet

### Step 1: Create a `kind` Cluster & Install ArgoCD

```bash
kind create cluster --name plat-106
kubectl cluster-info --context kind-plat-106

kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl wait -n argocd --for=condition=Available deployment --all --timeout=300s
```

Fetch the initial admin password and port-forward the UI in a separate terminal:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

### Step 2: Configure the Git Directory `ApplicationSet`

Save this as `gitops-infra/argocd/applicationset-apps.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: platform-apps
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - git:
        repoURL: https://github.com/<org>/gitops-infra.git
        revision: main
        directories:
          - path: gitops-infra/apps/*
          - path: gitops-infra/apps/_template-example
            exclude: true
  template:
    metadata:
      name: '{{ .path.basename }}'
      labels:
        platform.io/managed-by: applicationset
      annotations:
        argocd.argoproj.io/sync-wave: "0"
    spec:
      project: default
      source:
        repoURL: https://github.com/<org>/gitops-infra.git
        targetRevision: main
        path: '{{ .path.path }}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{ .path.basename }}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
          - ApplyOutOfSyncOnly=true
```

Apply the `ApplicationSet`:

```bash
kubectl apply -f gitops-infra/argocd/applicationset-apps.yaml
```

### Step 3: Add Ordered Manifests in a Merged App Folder

Infrastructure manifest (`gitops-infra/apps/payments-api/infra-namespace-config.yaml`):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: payments-infra-config
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
data:
  DB_HOST: postgres.payments-api.svc.cluster.local
```

Application manifest (`gitops-infra/apps/payments-api/app-deployment.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payments-api
  annotations:
    argocd.argoproj.io/sync-wave: "5"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: payments-api
  template:
    metadata:
      labels:
        app: payments-api
    spec:
      containers:
        - name: app
          image: hashicorp/http-echo:0.2.3
          args: ["-text=payments-api-ok"]
          ports:
            - containerPort: 5678
```

Kustomization (`gitops-infra/apps/payments-api/kustomization.yaml`):

```yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Kustomization
resources:
  - infra-namespace-config.yaml
  - app-deployment.yaml
```

### Step 4: Verify Sync, Health & Backstage Visibility

1. **Check generated `Application`:**
   ```bash
   kubectl -n argocd get applicationset platform-apps
   kubectl -n argocd get application payments-api -o yaml | grep -E 'syncStatus|healthStatus' -A 2
   ```
2. **Confirm ordering in ArgoCD UI/CLI:** Verify `ConfigMap` (`wave -1`) applied before `Deployment` (`wave 5`), and both show **Synced** and **Healthy**.
3. **Verify in Backstage:** Ensure `payments-api`'s `catalog-info.yaml` includes the ArgoCD annotation:
   ```yaml
   metadata:
     name: payments-api
     annotations:
       argocd/app-name: payments-api
   ```
   Open the component in Backstage and confirm the ArgoCD card/tab reflects `Synced` and `Healthy`.

---

## Common Pitfalls & Troubleshooting

* **Generator picks up non-app folders:** Add `exclude: true` entries (like `_template-example`) or keep helper files outside `gitops-infra/apps/*`.
* **Stuck `Progressing` / `OutOfSync` resources:** Check `kubectl describe` on the failing resource; `CreateNamespace=true` creates the namespace, but RBAC/quotas or missing CRDs can still block waves.
* **Private repo auth failures:** Configure a RepoCreds/Repository secret in `argocd` (ideally via GitHub App or deploy key) rather than embedding personal tokens.
* **Backstage shows no ArgoCD data:** Confirm the backend proxy/plugin is configured for ArgoCD and the `argocd/app-name` annotation matches the generated `Application` metadata name.

---

## Interview Questions & Answers

### Q1: What problem does an ArgoCD `ApplicationSet` solve compared to standard `Application` manifests?
**Answer:** Standard `Application` manifests don't scale cleanly when you have many services, teams, environments, or clusters because each one must be authored and maintained separately. An `ApplicationSet` acts as a controller that generates and reconciles `Application` objects from dynamic sources (Git directories, Git files, matrices, or cluster lists), enforcing consistent sync policies and reducing copy-paste drift.

### Q2: How does the Git directory generator work, and what is one risk to watch out for?
**Answer:** It scans a specified Git path (such as `gitops-infra/apps/*`) and generates an `Application` for each matching subdirectory. A key risk is **accidental generation or pruning**—for example, if a developer merges a docs/draft folder into `apps/` or deletes a folder while `prune: true` is enabled. Mitigate this with `exclude` rules, folder conventions, and PR checks.

### Q3: Explain the difference between Sync Phases, Sync Waves, and Hooks.
**Answer:**
* **Sync Phases** are lifecycle stages (`PreSync`, `Sync`, `PostSync`).
* **Sync Waves** are numeric ordering keys (`argocd.argoproj.io/sync-wave`) *within* a phase so lower numbers apply before higher numbers (e.g., infra at `-1`, apps at `5`).
* **Hooks** attach actions (often Kubernetes `Job`s) to those phases for tasks like database migrations or smoke tests, with policies controlling when they are deleted (`HookSucceeded`, `BeforeHookCreation`).

### Q4: Why shouldn't you blindly enable `prune: true` and `selfHeal: true` everywhere?
**Answer:** `selfHeal: true` is great for preventing configuration drift, and `prune: true` keeps clusters clean, but together they can cause outages if a bad commit removes a resource or if stateful objects lack deletion protection. In production, platform teams use `ServerSideApply`, `PruneLast=true`, finalizers, or separate projects/waves for stateful infrastructure.

### Q5: How do you connect Backstage (PLAT-105) to ArgoCD-managed apps (PLAT-106) for platform maturity?
**Answer:** Templates scaffold both the GitOps manifest folder (under `gitops-infra/apps/<name>`) and a `catalog-info.yaml` containing the ArgoCD annotation (`argocd/app-name`). Once ArgoCD's `ApplicationSet` generates and syncs the `Application`, Backstage surfaces live sync/health status alongside ownership, docs, and dependencies—giving teams self-service creation plus Day-2 observability.