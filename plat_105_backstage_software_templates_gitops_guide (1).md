# PLAT-105: Complete Backstage Software Templates, Governance & GitOps Guide

> **Notion Import Tip:** This document uses clean Markdown headings, callout-style blockquotes, tables, and fenced YAML blocks so it imports directly into Notion without breaking formatting.

## Overview

Platform engineering teams use **Backstage Software Templates** to turn self-service forms into governed infrastructure and service changes. Instead of asking engineers to hand-copy manifests or manually open repositories, a template validates inputs, renders opinionated skeletons, prevents collisions, and delivers changes through auditable GitHub workflows.

This guide captures every layer of the **PLAT-105** curriculum in depth:

1. **Execution Layer:** How Software Templates run inside Scaffolder
2. **Authoring Layer:** A complete `ServiceBackend` template & skeleton walkthrough
3. **Publishing & Discovery Layer:** Comparing `publish:github`, `publish:github:pull-request`, and `catalog:register`
4. **Validation & Collision Layer:** JSON Schema guardrails, branch naming, and target path hygiene
5. **Auth & Governance Layer:** GitHub Apps vs. PATs, least-privilege scopes, rulesets, and `CODEOWNERS`
6. **Runtime & Origin Layer:** Config layering, secret naming, CORS, and frontend/backend URL alignment

---

## Layer 1: Software Template Execution Flow

A Backstage Software Template (`template.yaml`) is a declarative pipeline executed by the **Scaffolder** backend.

1. **Parameters (`spec.parameters`)**
   * Renders the multi-step wizard under **Create > Templates**.
   * Enforces input contracts (`required`, `pattern`, `enum`, `not`, `boolean`) in the UI/schema layer before backend actions execute.
2. **Template Rendering (`fetch:template`)**
   * Reads skeleton files (such as Nunjucks `.njk` manifests) and hydrates them with user values and conditionals.
   * Writes rendered files into Scaffolder's ephemeral workspace (for example, `workspace/` or `manifests/`).
3. **Source / GitOps Delivery (`publish:github` or `publish:github:pull-request`)**
   * Uses the configured GitHub integration to create a new repository or open a pull request on an existing repository.
   * Emits outputs (`remoteUrl`, `repoContentsUrl`, `pullRequestNumber`, `commitHash`) for downstream steps and portal links.
4. **Catalog Registration (`catalog:register`)**
   * Registers a `catalog-info.yaml` descriptor in the Software Catalog so the entity becomes discoverable and linked in the catalog graph.

---

## Layer 2: Authoring a `ServiceBackend` Template

The template below scaffolds a `ServiceBackend` manifest and opens a pull request against a central `gitops-manifests` repository instead of mutating `main` directly.

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: service-backend
  title: New ServiceBackend
  description: Scaffolds a GitOps manifest for a backend service and opens a PR.
spec:
  owner: group:platform-engineering
  type: service

  parameters:
    - title: Service Identity
      required:
        - name
        - namespace
      properties:
        name:
          title: Service Name
          type: string
          description: Lowercase DNS-safe name (e.g., payments-api)
          pattern: '^[a-z0-9-]+$'
        namespace:
          title: Owner / Namespace
          type: string
          description: Team or namespace owning the service (e.g., payments-team)
    - title: Environment & Sizing
      required:
        - environment
        - size
      properties:
        environment:
          title: Environment
          type: string
          enum: [dev, stage, prod]
          default: dev
        size:
          title: Sizing Tier
          type: string
          enum: [small, medium, large]
          default: medium
        enableReceiptsBucket:
          title: Enable Receipts Bucket
          type: boolean
          default: false

  steps:
    - id: render-manifest
      name: Render ServiceBackend Manifest
      action: fetch:template
      input:
        url: ./skeleton
        targetPath: manifests
        values:
          name: ${{ parameters.name }}
          namespace: ${{ parameters.namespace }}
          environment: ${{ parameters.environment }}
          size: ${{ parameters.size }}
          enableReceiptsBucket: ${{ parameters.enableReceiptsBucket }}

    - id: open-pr
      name: Open GitOps Pull Request
      action: publish:github:pull-request
      input:
        repoUrl: github.com?owner=platform-org&repo=gitops-manifests
        branchName: add-${{ parameters.name }}
        title: Add ${{ parameters.name }} (${{ parameters.environment }})
        description: |
          Scaffolded `ServiceBackend` manifest for `${{ parameters.name }}`
          in namespace `${{ parameters.namespace }}`.
        sourcePath: manifests
        targetPath: services/${{ parameters.environment }}/${{ parameters.name }}

  output:
    links:
      - title: Pull Request
        url: ${{ steps['open-pr'].output.remoteUrl }}
```

### Sample Rendered Manifest (`skeleton/service-backend.yaml.njk`)

```yaml
apiVersion: platform.example.io/v1alpha1
kind: ServiceBackend
metadata:
  name: ${{ values.name }}
  namespace: ${{ values.namespace }}
spec:
  environment: ${{ values.environment }}
  size: ${{ values.size }}
  {% if values.enableReceiptsBucket %}
  storage:
    receiptsBucket:
      enabled: true
      name: ${{ values.name }}-${{ values.environment }}-receipts
  {% endif %}
```

---

## Layer 3: Comparing Scaffolder Actions & Catalog Registration

`publish:github` and `publish:github:pull-request` solve different repository lifecycle problems, while `catalog:register` handles catalog ingestion rather than Git writes.

| Dimension | `publish:github` | `publish:github:pull-request` | `catalog:register` |
| :--- | :--- | :--- | :--- |
| **Primary Job** | Creates a **new repository** and pushes initial files | Opens a **pull request** on an **existing repository** | Registers a `catalog-info.yaml` (or entity URL) in Backstage |
| **Target State** | Brand-new repo (typically default branch) | Feature branch -> PR against target branch | Software Catalog database & locations |
| **Review Gate** | Often bypassed at initial creation | Built-in PR review, rulesets, and CI checks | Optional ingestion/validation gate |
| **Typical Outputs** | `remoteUrl`, `repoContentsUrl`, `commitHash` | `remoteUrl` (PR URL), `pullRequestNumber` | `entityRef`, `catalogInfoUrl` |
| **Main Risk** | Repository sprawl or orphaned starters | Branch/path conflicts across repeated runs | Branch mismatch, stale entries, or duplicate locations |

### Chaining Patterns & Registration Step

* **Greenfield service repository:** `fetch:template` -> `publish:github` -> `catalog:register`
* **GitOps manifest change:** `fetch:template` -> `publish:github:pull-request` (defer catalog registration until merge via CI/automation or discovery rules)

```yaml
steps:
  - id: publish
    name: Publish Repository
    action: publish:github
    input:
      repoUrl: github.com?owner=platform-org&repo=${{ parameters.name }}
      description: Scaffolded service ${{ parameters.name }}

  - id: register
    name: Register in Catalog
    action: catalog:register
    input:
      repoContentsUrl: ${{ steps.publish.output.repoContentsUrl }}
      catalogInfoPath: /catalog-info.yaml
      optional: false

output:
  links:
    - title: Repository
      url: ${{ steps.publish.output.remoteUrl }}
    - title: Open in Catalog
      entityRef: ${{ steps.register.output.entityRef }}
```

> **Critical Gotchas for `catalog:register`:**
> * **Branch awareness:** It reads from the repository's **default branch**, not an unmerged PR branch, and it never merges PRs.
> * **Strict failure semantics:** Setting `optional: false` fails the Scaffolder task if `catalog-info.yaml` is missing or invalid; it does not synthesize a fallback file.
> * **Allow-lists & readers:** The catalog backend's `urlReader` and GitHub integration must be allowed to read the target repository.

---

## Layer 4: Input Validation, Idempotency & Collision Prevention

Self-service templates fail loudly in production when developers submit edge-case names or re-run a template after a branch already exists.

### Hardening `spec.parameters`

* Use `minLength` / `maxLength` and DNS-safe regexes (e.g., `^[a-z][a-z0-9-]*[a-z0-9]$`) to block uppercase characters, spaces, and path traversal segments (`..`, `/`).
* Use `enum` for controlled owners and environments (`dev`, `stage`, `prod`).
* Use `not: { enum: [...] }` to block reserved names (`platform`, `gitops`, `default`, `system`, `kube-system`).

### Preventing Branch & Path Collisions

```yaml
parameters:
  - title: Service & GitOps Target
    required:
      - name
      - namespace
      - environment
      - changeId
    properties:
      name:
        title: Service Name
        type: string
        minLength: 3
        maxLength: 40
        pattern: '^[a-z][a-z0-9-]*[a-z0-9]$'
        not:
          enum: [platform, gitops, default, system, kube-system]
      namespace:
        title: Owner / Namespace
        type: string
        enum: [payments-team, checkout-team, core-platform]
      environment:
        title: Environment
        type: string
        enum: [dev, stage, prod]
        default: dev
      changeId:
        title: Change / Ticket Suffix
        type: string
        pattern: '^[a-z0-9]{4,8}$'
        default: v1

steps:
  - id: render-manifest
    name: Render Manifests
    action: fetch:template
    input:
      url: ./skeleton
      targetPath: workspace
      values:
        name: ${{ parameters.name }}
        namespace: ${{ parameters.namespace }}
        environment: ${{ parameters.environment }}

  - id: open-pr
    name: Open Collision-Safe GitOps PR
    action: publish:github:pull-request
    input:
      repoUrl: github.com?owner=platform-org&repo=gitops-manifests
      branchName: gitops/${{ parameters.environment }}/${{ parameters.name }}-${{ parameters.changeId }}
      title: "[${{ parameters.environment }}] Add ${{ parameters.name }} (${{ parameters.changeId }})"
      description: |
        Scaffolded manifest for `${{ parameters.name }}` in `${{ parameters.namespace }}`
        targeting `${{ parameters.environment }}`.
      sourcePath: workspace
      targetPath: services/${{ parameters.environment }}/${{ parameters.name }}
```

* **Branch uniqueness vs. file conflicts:** A unique `branchName` avoids branch-creation errors on retries, but two open PRs touching the same `targetPath` can still conflict at merge time. Keep PRs short-lived and scope paths by environment and service.

---

## Layer 5: Auth, Governance & Catalog/TechDocs Lifecycle

### GitHub Apps vs. Personal Access Tokens (PATs)

| Aspect | GitHub App | Personal Access Token (PAT) |
| :--- | :--- | :--- |
| **Identity** | App installation scoped to selected repos | Tied to a human user account |
| **Permissions** | Fine-grained repository permissions | Often broader or harder to audit |
| **Auth Lifecycle** | Short-lived installation tokens from private key | Long-lived secret or manual rotation |
| **Config Fields** | `appId`, `clientId`, `clientSecret`, `privateKey` | Static `token` |

### Repository & Governance Controls

* **Least-privilege GitHub App permissions:** Install only on required repos (such as `gitops-manifests`) with **Contents (Read & write)** and **Pull requests (Read & write)**.
* **Branch protection & rulesets:** Require PR reviews, passing schema/lint CI checks, and protected default branches so `publish:github:pull-request` cannot bypass review gates.
* **`CODEOWNERS`:** Route `services/prod/**` and shared platform manifests to owning teams so approvals are automatic and auditable.
* **Catalog & TechDocs lifecycle:** Include `catalog-info.yaml` and docs structure in scaffolds, register immediately only when the descriptor exists on the indexed branch, and let post-merge GitOps/CI drive indexing after PR merges.

---

## Layer 6: Runtime, Config & Origin Hygiene

* **Layered config & interpolation:** Backstage merges config files in order and resolves `${VAR}` placeholders at read time. Missing or empty values fail the specific module that consumes them (such as `integrations.github[0].apps[0]`).
* **Secret naming & hygiene:** Never commit secrets or local overrides (`app-config.local.yaml`) to Git. In hosted environments like Codespaces, avoid colliding with reserved prefixes when naming secrets and keep variable names consistent across secrets, shell exports, and YAML.
* **Split frontend/backend origins:** Keep `app.baseUrl`, `backend.baseUrl`, and CORS origins aligned with the actual browser host. If a frontend bundle still targets `http://localhost:7007` from a remote HTTPS origin, catalog and template requests fail before Scaffolder runs.