# 🖥️ PLAT-105: Internal Developer Portal (Backstage UI) — Complete Beginner-to-Platform-Engineer Guide

> **How to Use This File in Notion:**
>
> 1. Import or paste this `README.md` into your **`PLAT-105`** ticket page inside Notion (`Import → Text & Markdown`, or copy-paste directly into a page).
>
> 2. Written specifically for someone who has **never used Backstage before**, while keeping the exact architecture, terminology, and depth expected in **Senior Platform Engineer** interviews.

## 🎯 Ticket Summary & Learning Objectives

* **Ticket ID:** `PLAT-105`

* **Theme:** Turning your Kubernetes + Crossplane + ArgoCD stack into a self-service product using **Backstage**.

* **What You Will Understand After Reading This:**

  * What Backstage actually is (and what it is **not**—it is not a Kubernetes replacement or a CI/CD engine).

  * Why platform teams use Backstage, and how it specifically helps your `ServiceBackend` architecture (`PLAT-101`–`PLAT-104`).

  * The core Backstage features you will see on day one (**Software Catalog**, **Software Templates / Scaffolder**, **TechDocs**, and **Plugins**).

  * How to install it locally, navigate the UI, wire up your `ServiceBackend` template, and practice real-world scenarios to build genuine confidence.

## 🧠 Plain-English Foundations: What Is Backstage & Why Do We Use It?

### 1. The Problem Before Backstage (Why Platform Teams Burn Out)

If you have spent 5 years in DevOps/SRE, you already know the classic scaling trap:

* Developers don't know every detail of Crossplane XRDs, `Composition` pipelines, RBAC, or ArgoCD folder conventions.

* So they either copy-paste old YAML from another repo (and accidentally break labels, namespaces, or sizing) or open Jira/Slack tickets asking platform engineers to provision things for them.

* Platform engineers become human YAML routers instead of building reliable infrastructure.

### 2. What Backstage Is (In Simple Terms)

**Backstage** (originally created at Spotify and now a CNCF project) is an **open-source framework for building an Internal Developer Portal (IDP)**.

Think of it as a **web front-end + metadata control center** for engineering:

* It gives every service, API, template, and owner a **home page** (the Software Catalog).

* It gives developers **guided forms** (Software Templates) that generate standardized code/manifests and open Pull Requests.

* It keeps documentation right next to the code (**TechDocs**).

### 3. How Backstage Helps *Your* Exact Case (`ServiceBackend` + ArgoCD + Crossplane)

Remember what you built across the earlier tickets:

* **`PLAT-101`–`PLAT-103`:** You defined the `ServiceBackend` API contract and wrote `function-python` so Crossplane automatically maps `environment: prod` + `size: large` to `db.r6g.large` with `MULTI_AZ_ENABLED: "true"`, plus an optional receipts bucket.

* **`PLAT-104`:** You set up **ArgoCD** so changes in Git reconcile into `payments-team` with `selfHeal` and `prune`.

* **`PLAT-105` (Backstage):** Solves the **human interface problem**. Instead of asking developers to hand-edit `ServiceBackend` YAML or remember exact enum values, Backstage gives them a form with dropdowns (`dev` / `staging` / `prod`, `small` / `medium` / `large`) and opens a **GitHub Pull Request** into your GitOps repo.

**The Restaurant Analogy (Easy to Remember in Interviews):**

* **Backstage** = The tablet menu at the table (validates the order before sending it).

* **GitHub PR** = The paper ticket printed at the pass (peer review + audit trail).

* **ArgoCD** = The expeditor bringing approved tickets to the kitchen (`payments-team`).

* **Crossplane + `function-python`** = The chef enforcing food-safety rules (`db.r6g.large`, encryption, self-healing).

## 🗺️ End-to-End Architecture: How Everything Connects

| Layer | Tool | What It Owns | Why It Is Separate | 
| ----- | ----- | ----- | ----- | 
| **Portal / UI** | **Backstage** | Service catalog, forms (Scaffolder), docs, ownership metadata | Keeps UX and developer discovery out of raw `kubectl` workflows. | 
| **Source of Truth** | **Git (GitHub)** | PR reviews, branch history, rollbacks (`git revert`) | Ensures every infra change has human approval and an audit trail. | 
| **GitOps Delivery** | **ArgoCD** | Watching Git paths, syncing `ServiceBackend` CRs, drift/prune | Keeps cluster credentials inside the cluster (pull-based security). | 
| **Control Plane** | **Crossplane** | `ServiceBackend` XRD, `function-python`, `Object` / `ConfigMap` lifecycle | Encapsulates cloud/K8s rules and continuously self-heals resources. | 

### Step-by-Step Request Lifecycle

1. A developer clicks **Create** in Backstage and selects **New ServiceBackend**.

2. They enter `name: orders-api`, `namespace: payments-team`, `environment: prod`, `size: large`, `enableReceiptsBucket: true`.

3. Backstage's **Scaffolder** runs `fetch:template` on `skeleton/service-backend.yaml`.

4. Backstage runs `publish:github:pull-request` to open a PR in `gitops-manifests`.

5. A tech lead reviews and merges the PR.

6. **ArgoCD** syncs the new `ServiceBackend` manifest into `payments-team`.

7. **Crossplane** executes `function-python` and creates/reconciles the composed `Object` and `ConfigMap` resources.

## 🧩 Core Backstage Concepts Every Platform Engineer Must Know

### 1. Software Catalog (`catalog-info.yaml`)

The Catalog is a **graph of entities**—not a live scanner that magically guesses everything. Teams describe their services, APIs, components, and owners using `catalog-info.yaml` files stored in Git.

* **Why it matters:** When an incident hits `payments-api` at 2 AM, an SRE can immediately see who owns it, which repo it lives in, its ArgoCD/Crossplane links, and its runbook.

### 2. Software Templates / Scaffolder (`template.yaml` + `skeleton/`)

Templates are **golden-path generators**. They have two parts:

* `parameters`: What the UI form asks for (types, defaults, `enum` dropdowns, required fields).

* `steps`: Actions executed in order—such as `fetch:template` (render files) and `publish:github:pull-request` (open a PR).

### 3. `app-config.yaml` (The Brain of Your Backstage Instance)

Controls integrations, auth providers, database settings, GitHub tokens, and `catalog.locations` (where Backstage discovers entities and templates).

### 4. Frontend & Backend Plugins

Backstage is modular. Out of the box you get core scaffolding, and in real companies you add plugins (for example, ArgoCD status cards, Kubernetes views, RBAC, or tech radar).

### 5. TechDocs

Markdown documentation (like your `PLAT-103` and `PLAT-104` READMEs) rendered right inside the Backstage portal so docs don't rot in forgotten folders.

## 🛠️ Hands-On Guide: How to Install, Use & Get Familiar with Backstage

### Step 1: Prerequisites Check (Local Machine)

Backstage is a TypeScript/Node.js application. Before scaffolding an app, verify your local tooling:

```bash
node -v
yarn -v
git --version
```

> **Beginner Tip:** If you don't want to debug Node versions on your main laptop right away, use a clean devcontainer, VM, or a dedicated Node 20/22 environment (e.g., `nvm`).

### Step 2: Create & Start a Local Backstage App

```bash
npx @backstage/create-app@latest
cd <your-backstage-app-folder>
yarn start
```

* **What happens:** Yarn starts both the frontend (typically `http://localhost:3000`) and backend (typically `http://localhost:7007`).

* **First UI tour (10 minutes):**
  1. Open **Catalog** → inspect the sample components, systems, and users/groups to understand `kind`, `metadata`, and `spec.owner`.
  2. Open **Create** → click through an existing template to see how parameters turn into steps.
  3. Open **Docs** → see how Markdown renders as TechDocs.

### Step 3: Add Your `ServiceBackend` Software Template

Create `examples/template/template.yaml`:

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: service-backend-template
  title: New ServiceBackend
  description: Provision a standardized backend with DB config and optional receipts bucket.
spec:
  owner: platform-team
  type: service
  parameters:
    - title: Service Configuration
      required:
        - name
        - namespace
        - environment
        - size
      properties:
        name:
          title: Service Name
          type: string
          description: Lowercase DNS-safe service name (e.g., orders-api).
        namespace:
          title: Team Namespace
          type: string
          default: payments-team
        environment:
          title: Environment
          type: string
          enum: [dev, staging, prod]
        size:
          title: Database Size
          type: string
          enum: [small, medium, large]
        enableReceiptsBucket:
          title: Enable Receipts Bucket
          type: boolean
          default: false
  steps:
    - id: render-manifest
      name: Render Crossplane Manifest
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
          namespace: ${{ parameters.namespace }}
          environment: ${{ parameters.environment }}
          size: ${{ parameters.size }}
          enableReceiptsBucket: ${{ parameters.enableReceiptsBucket }}
    - id: publish-pr
      name: Open GitOps Pull Request
      action: publish:github:pull-request
      input:
        repoUrl: github.com?owner=acme-org&repo=gitops-manifests
        branchName: add-${{ parameters.name }}
        title: "Add ServiceBackend: ${{ parameters.name }}"
        description: "Self-service request via Backstage"
```

Create `examples/template/skeleton/service-backend.yaml`:

```yaml
apiVersion: platform.acme.io/v1alpha1
kind: ServiceBackend
metadata:
  name: ${{ values.name }}
  namespace: ${{ values.namespace }}
spec:
  environment: ${{ values.environment }}
  size: ${{ values.size }}
  enableReceiptsBucket: ${{ values.enableReceiptsBucket }}
```

### Step 4: Register the Template in `app-config.yaml`

```yaml
catalog:
  locations:
    - type: file
      target: ../../examples/template/template.yaml
      rules:
        - allow: [Template]
```

## 🏋️ How to Practice & Get Real-Time Experience (Without a Massive Org)

Reading docs won't make Backstage stick—doing 4–5 focused reps will:

1. **Rep 1 — Entity Modeling (Catalog):** Take two microservices you've worked with in your 5 years of DevOps/SRE and write `catalog-info.yaml` files (`Component`, `API`, `System`, `Group`). Practice linking `dependsOn` and `owner`.

2. **Rep 2 — Guardrailed Template (Scaffolder):** Add regex validation on `name` (DNS labels only) and block `enableReceiptsBucket: true` unless `environment` is `prod` (or document why that rule belongs in Crossplane/policy too—**defense in depth**).

3. **Rep 3 — Dry-Run to GitOps Repo:** First test `publish:filesystem` locally to inspect the rendered `service-backend.yaml`, then switch to a real test GitHub repo with `publish:github:pull-request` and connect ArgoCD to watch that folder.

4. **Rep 4 — Break Something Intentionally:**
   * Put a wrong file path in `app-config.yaml` → see how catalog ingestion errors surface.
   * Use an expired/scoped `GITHUB_TOKEN` → practice diagnosing auth/integration failures.
   * Mismatch a field name between `skeleton/service-backend.yaml` and your Crossplane XRD → explain why **schema drift** between UI templates and control-plane CRDs is a real Day-2 bug.

5. **Rep 5 — Portfolio & Interview Story:** Publish your `PLAT-101`–`PLAT-105` repo + Notion screenshots/READMEs on GitHub so you can walk an interviewer through a real artifact instead of abstract theory.

## 🚨 Quick Troubleshooting Reference

| Symptom | What It Usually Means | First Check / Fix | 
| ----- | ----- | ----- | 
| Template missing from **Create** | `app-config.yaml` path or `rules.allow` mismatch | Verify relative path from `packages/backend` and ensure `Template` is allowed. | 
| `publish:github:pull-request` fails | Missing token, wrong permissions, or GitHub App misconfig | Check `integrations.github` in `app-config.yaml` and token PR write scope. | 
| `yarn start` fails on startup | Node version mismatch or missing env vars | Confirm Node 20/22 and inspect backend logs on port `7007`. | 
| PR merges, no cluster change | ArgoCD isn't watching the PR's target directory | Align `publish:github:pull-request` target path with ArgoCD `Application.spec.source.path`. | 

## ✅ Interview Readiness Checklist for `PLAT-105`

* Can you explain **why Backstage should open a PR** rather than calling Kubernetes APIs directly?

* Can you explain the difference between **UI validation in Backstage** and **API validation in Crossplane's XRD** (and why you need both)?

* Can you describe **Catalog sprawl / stale metadata**—the #1 real-world failure mode of Backstage in enterprises—and how ownership/CI checks prevent it?

* Can you walk through the full **`PLAT-101` → `PLAT-105`** narrative in 2 minutes?