This completes the three-layer architecture:

> 1. Backstage (Portal / UI): Self-service catalog and Software Templates for developers.

> 2. ArgoCD (GitOps Delivery): Watches Git and syncs developer-requested manifests into the cluster.

> 3. Crossplane (Control Plane): Reconciles those high-level API objects (ServiceBackend) into actual infrastructure and Kubernetes resources.

#How the End-to-End Flow Connects (PLAT-105)
When a developer clicks "Create Service" in Backstage and fills in the 5-field ServiceBackend form (name, namespace, environment, size, enableReceiptsBucket):

* Backstage's Scaffolder renders a YAML template with those inputs.

* It opens a Pull Request (or commits directly) to your GitOps repo.

* ArgoCD detects the new commit and syncs the ServiceBackend CR into the target namespace (payments-team).

* Crossplane runs function-python and provisions the Object and ConfigMap (or cloud) resources automatically.



# 🖥️ PLAT-105: Internal Developer Portal (Backstage UI)

> **How to Use This File in Notion:**
>
> 1. Import or paste this `README.md` into your **`PLAT-105`** ticket page inside Notion (`Import → Text & Markdown`, or copy-paste directly into a page).
>
> 2. This runbook completes your three-layer Internal Developer Platform (IDP) documentation alongside **`PLAT-103`** (Crossplane) and **`PLAT-104`** (ArgoCD).

## 🎯 Ticket Summary & Learning Objectives

* **Ticket ID:** `PLAT-105`

* **Theme:** Self-service developer experience using **Backstage** Software Templates as the single front door to your GitOps and Crossplane platform.

* **What We Built / Designed:**

  * Designed a Backstage **Scaffolder Template** (`template.yaml`) mapped directly to your 5-field `ServiceBackend` API contract (`name`, `namespace`, `environment`, `size`, `enableReceiptsBucket`).

  * Created the rendered **`skeleton/service-backend.yaml`** manifest that Backstage commits into a GitOps Pull Request.

  * Connected the full end-to-end IDP flow: **Backstage (UI) → GitHub PR → ArgoCD (GitOps) → Crossplane (Control Plane)**.

## 🧠 In-Depth Concepts: Why Backstage Completes the IDP

### 1. Golden Paths Without Hiding Control (The Restaurant Analogy)

* Think of your platform like a busy restaurant. In **`PLAT-101`–`PLAT-103`**, you designed the menu (`ServiceBackend`) and built the kitchen rules (`Crossplane` + `function-python` choosing `db.r6g.large` for `prod` `large` workloads). In **`PLAT-104`**, you set up a tracked order ticket board (`ArgoCD` + Git).

* **`PLAT-105`** gives diners a clean tablet (**Backstage Software Templates**). Developers pick approved options—like `dev`, `staging`, or `prod`—instead of writing raw Kubernetes YAML from scratch or opening ad-hoc Jira tickets that wait on platform engineers.

* Guardrails stay enforced in two places: **UI validation** (dropdowns and defaults in Backstage) and **API validation** (OpenAPI v3 schemas on the Crossplane XRD).

### 2. The Three-Layer IDP Architecture

| Layer | Tool | Responsibility & Why It's Separated | 
| ----- | ----- | ----- | 
| **Portal / UI Layer** | **Backstage** | Self-service catalog, documentation (TechDocs), and Software Templates that open GitOps Pull Requests so changes remain peer-reviewed. | 
| **Delivery Layer** | **ArgoCD** | Watches the Git repository, detects merged PRs, and syncs desired manifests into the cluster (`selfHeal`, `prune`) using a pull model. | 
| **Control Plane Layer** | **Crossplane** | Reconciles high-level APIs (`ServiceBackend`) via `function-python` into underlying `Object`, `ConfigMap`, or cloud resources. | 

### 3. End-to-End Request Flow (Step by Step)

1. A developer opens **Backstage → Create → New ServiceBackend** and fills out the 5-field form (`name`, `namespace`, `environment`, `size`, `enableReceiptsBucket`).

2. Backstage's **Scaffolder** executes `fetch:template` to render `skeleton/service-backend.yaml` with the developer's inputs.

3. Backstage executes `publish:github:pull-request` to open a PR against the `gitops-manifests` repository—keeping an audit trail and letting reviewers catch mistakes before anything hits a cluster.

4. Once approved and merged, **ArgoCD** (`PLAT-104`) pulls the new `ServiceBackend` YAML into the `payments-team` namespace.

5. **Crossplane** (`PLAT-103`) runs `function-python`, creates the namespaced `Object` and `ConfigMap` resources, and continuously reconciles drift.

## 📦 Key Backstage Components & Their Significance

| Component / Action | File / API Version | Role & Why It Matters | 
| ----- | ----- | ----- | 
| **Software Template** | `template.yaml` (`scaffolder.backstage.io/v1beta3`) | Defines the UI form parameters, validation rules, and workflow steps that replace manual ticket-ops. | 
| **Skeleton Manifest** | `skeleton/service-backend.yaml` | Holds the templated Crossplane `ServiceBackend` YAML rendered with user inputs so teams share one canonical shape. | 
| **`fetch:template`** | Built-in Scaffolder Action | Substitutes `${{ parameters.* }}` values into your `skeleton/` directory to produce valid Kubernetes YAML. | 
| **`publish:github:pull-request`** | Built-in Scaffolder Action | Opens a traceable GitOps Pull Request instead of writing directly to Kubernetes, preserving peer review and audit logs. | 
| **Catalog Locations** | `app-config.yaml` (`catalog.locations`) | Registers `template.yaml` so Backstage discovers and displays it in the **Create** page on startup. | 

## 🛠️ Complete Manifests & Local Setup Reference

### 1. Backstage Software Template (`examples/template/template.yaml`)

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

### 2. Skeleton Manifest (`examples/template/skeleton/service-backend.yaml`)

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

### 3. Spin Up Backstage Locally (Optional Lab)

```bash
# Requires Node.js 20/22 + Yarn
npx @backstage/create-app@latest

# Move into the generated directory and start the portal
cd <your-app-name>
yarn start
```

### 4. Register the Template in `app-config.yaml`

Add the template path under `catalog.locations` so Backstage loads it on startup:

```yaml
catalog:
  locations:
    - type: file
      target: ../../examples/template/template.yaml
      rules:
        - allow: [Template]
```

## 🚨 Quick Troubleshooting Reference

| Symptom | Likely Cause | How to Diagnose / Fix | 
| ----- | ----- | ----- | 
| Template does not appear in **Create** | Missing or incorrect path in `app-config.yaml` | Confirm `catalog.locations` points to `template.yaml` and includes `allow: [Template]`. | 
| `publish:github:pull-request` fails | Missing `GITHUB_TOKEN` or integration config | Export `GITHUB_TOKEN` with repo PR permissions and verify `integrations.github` in `app-config.yaml`. | 
| Rendered YAML fails Crossplane validation | Mismatched field names or enum values | Compare `skeleton/service-backend.yaml` against `kubectl explain servicebackend.spec`. | 
| PR merged but cluster didn't update | ArgoCD sync path doesn't match PR target path | Verify ArgoCD `spec.source.path` points to the directory where Backstage opened the PR. | 

## ✅ Interview Readiness Checklist for `PLAT-105`

* Can you explain **why Backstage opens a GitHub PR** instead of running `kubectl apply` directly?

* Can you walk through the full end-to-end flow across **Backstage → GitHub PR → ArgoCD → Crossplane (`function-python`)**?

* Can you explain how **Backstage parameters** map to **Crossplane XRD OpenAPI validation** so guardrails exist at both the UI and API layers?

* Can you discuss **Day-2 concerns** (RBAC for GitHub/ArgoCD, template versioning, catalog ownership, and observability)?
