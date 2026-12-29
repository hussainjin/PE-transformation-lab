# DevOps Techno-HR Assessment & Interview Revision Guide

> **Format Note (Notion-Compatible):** Uses standard Markdown tables, headings, code blocks, and callout-style blockquotes so you can import or paste directly into Notion without broken syntax.

---

## Executive Summary & Scorecard

- **Overall Mock Round Verdict:** `3.8 / 10` — **No Hire (Yet)**
- **Q1 (ArgoCD + Config Sync & Rollbacks):** `5.5 / 10` — Strong real-world intuition; weakened by controller/rollback mechanics.
- **Q2 (Nginx 502 Debugging & Scripting):** `2.0 / 10` — Primary Techno-HR blocker due to OS/HTTP fundamentals and log-pipeline recall.

> **Core Diagnosis:** The blocker is not a dead market or fake experience. The blocker is **conceptual drift under pressure**—mixing up control-plane vs. data-plane responsibilities, confusing HTTP status semantics, and losing Linux/scripting muscle memory.

---

## Hidden Wins & How to Win Techno-HR Rounds

### Your Hidden Wins (Already Above Average)
1. **Multi-environment/multi-platform exposure:** Navigating OpenShift, GKE, and OCI migrations is broader than static single-cluster maintenance.
2. **GitOps conflict awareness:** Recognizing that two controllers mutating the same cluster causes drift loops shows real operational exposure.
3. **Toil-reduction instincts:** Automating runner base-image upgrades before expiration and standardizing AWX/Ansible roles match platform engineering goals.
4. **Self-correction reflex:** Catching that `head -5` is positional (first 5) rather than frequency-based (top 5) shows analytical honesty.

### How to Win Without Apologizing
- **State mechanics before tools:** Name the exact control loop, state owner, and failure mode before mentioning UIs or AI assistants.
- **Anchor on blast radius:** Frame every answer around *what is affected*, *how you prove it*, and *how you revert safely*.
- **Separate "generated" from "verified":** Treat AI as a drafting aid, never as the authority on production behavior.

---

## Question 1: ArgoCD + Config Sync & Rollbacks

### Interview Question Asked
> Walk me through how you set up ArgoCD alongside GCP Config Sync on the same GKE cluster. What exact conflict happens if you don't add exclusion lists, how did you design your ApplicationSets, and what happens if a developer pushes a broken manifest to Git—how do you detect it and roll back?

### Your Answer (Summary of Raw Response)
- Deployed ArgoCD in an isolated namespace with exclusion lists so ArgoCD and Config Sync do not fight over the same resources or cause drift/deletions.
- Grouped manifests by environment (`dev`, `test`, `UAT`) and app folders (or Helm values) using ApplicationSets.
- Enforced PRs instead of direct commits, checked YAML parsing in PRs, inspected ArgoCD UI errors on failure, and relied on auto-healing/Kubernetes controllers plus `git revert` to roll back.

### Mistakes Made
1. **Conflating reconciliation with rollback:** Claimed ArgoCD auto-heal and Kubernetes Deployments automatically roll back to the previous working version on a bad manifest.
2. **Underspecified guardrails:** Used vague phrasing (`YAML parsing`, `application card`) instead of concrete validation gates and alerting signals.
3. **Missing config anchors:** Did not anchor exclusions and drift rules to specific controller mechanisms.

### Proper "Strong Hire" Answer
> ArgoCD runs in its own namespace, and we prevent controller contention by separating resource ownership—using `resource.exclusions` in `argocd-cm` (and `ignoreDifferences` for fields mutated by admission webhooks or controllers) so ArgoCD and Config Sync do not reconcile the same Group-Version-Kind (GVK). For multi-env delivery, I design `ApplicationSet` resources using a Git generator (such as directory or matrix generators) over `env/app` paths or Helm values so each target maps cleanly to an `Application`. Broken manifests are caught pre-merge with schema/lint checks (`yamllint`, `kubeconform`, `helm template`, policy checks). If a semantic failure still reaches sync, ArgoCD reports `OutOfSync`/`Degraded`/`SyncFailed` and alerts via notifications/metrics. Neither ArgoCD `selfHeal` nor standard Kubernetes `Deployment` controllers automatically roll back a bad Git commit—`selfHeal` re-applies Git's desired state, and Deployments stall/hold existing pods based on probes and surge/unavailable settings. True rollback is a `git revert` on the offending commit so Git becomes the source of truth again.

### Concepts Used & Fundamentals to Lock In
- **Declarative Reconciliation Loop:** Desired state (Git) vs. observed state (cluster). Controllers converge observed toward desired; they do not infer "intent to revert" from a bad commit.
- **Ownership & Conflict Boundaries:** Two controllers writing overlapping fields on the same object create ping-pong mutations (`last-applied` / field manager conflicts).
- **Admission vs. Rollout Mechanics:**
  - *Static/Schema validation* happens before merge.
  - *Readiness/Liveness probes* gate traffic to new pods.
  - *Progressive delivery* (e.g., canary/analysis controllers) is required for automated metric-based rollbacks.
- **Blind-Spot Guard (Concept):** Always ask: *"Which system owns the source of truth for this field, and what happens if Git itself is wrong?"*

---

## Question 2: Nginx `502 Bad Gateway` & Scripting

### Interview Question Asked
> One of the on-prem servers managed by your AWX Nginx role starts throwing `502 Bad Gateway` errors right after a change. Walk me through the exact steps and commands you run after SSHing in to find the root cause. Then write a short Bash one-liner or Python snippet from memory to pull the top 5 IP addresses showing up in `/var/log/nginx/access.log`.

### Your Answer (Summary of Raw Response)
- Treated Nginx as a Java service (`ps -ef | grep java`), checked `access.log` with `cat ... | tail -n 100 -f`, and attempted a `grep` + `head -5` pipeline while noting `head -5` does not compute frequency top-5 and skipping Python.

### Mistakes Made
1. **Wrong process model:** Identified Nginx as a Java service instead of a native C reverse proxy/web server.
2. **Inverted `502` diagnosis:** Treated `502` as proof Nginx itself might be stopped, whereas `502` means Nginx *is* answering and failing to get a valid response from an upstream backend.
3. **Wrong log & broken pipe:** Looked in `access.log` instead of `error.log` for the upstream failure reason, and used a redundant `cat` + `tail -f` pipe.
4. **Missing frequency aggregation:** Did not have a recallable `awk | sort | uniq -c | sort -nr | head` or `Counter` pattern.

### Proper "Strong Hire" Answer
> A `502 Bad Gateway` right after an AWX change means Nginx received the client request but failed to get a valid response from an upstream target. After SSHing in:
> 1. Inspect `/var/log/nginx/error.log` (last ~100 lines) for `upstream` errors (`connect() failed`, timeouts, bad gateway).
> 2. Verify syntax and recent diff: `nginx -t` and review the AWX-managed `upstream` / `proxy_pass` config.
> 3. Confirm the upstream is actually listening and reachable locally (`ss -tulpn`, `curl -i http://127.0.0.1:<port>/health`), then check the backend service unit/logs (`systemctl status`, `journalctl`) and host security controls (firewall/SELinux/audit logs).
> 4. If the AWX change is bad, revert the variable/template change, re-run `nginx -t`, and `systemctl reload nginx` (or `nginx -s reload`) to avoid dropping active connections.

### Concepts Used & Fundamentals to Lock In
- **Proxy vs. Upstream Topology:** Edge proxy (`nginx`) terminates client TCP/TLS and proxies to an upstream socket/port; `502` isolates the boundary between proxy and upstream.
- **Signal Separation:** `access.log` = traffic ledger (status codes, client IPs); `error.log` = diagnostic trace (connection refused, resets, TLS/upstream faults).
- **Reload vs. Restart:** Config reloads swap worker configs gracefully; restarts tear down sockets and add unnecessary disruption.
- **Blind-Spot Guard (Concept):** Map every failure to a **boundary** (Client -> Proxy -> Upstream -> OS/Network) before running a single command.

---

## Linux, `awk`, Bash & Python Muscle Memory

### When to Use `awk` (and Why Engineers Pair It)
`awk` is a **record-and-field processor**: it reads line-by-line, splits each line into fields (`$1`, `$2`, ..., `$NF` for the last field), and runs pattern-action rules.

- **Use `awk` when:** You need column extraction, numeric/string filtering (`$9 == 502`), basic math/sums, or formatted output.
- **Use `grep` when:** You only need fast substring/regex line matching.
- **Use `sed` when:** You need stream text substitution/editing.
- **Use `sort` + `uniq -c` when:** You need exact frequency counts (`uniq` only collapses **adjacent** identical lines, so `sort` must come first).

### Core Pipelines to Memorize

```bash
# Top 5 client IPs by total requests (Combined/Common log format: $1 = IP)
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -5

# Top 5 client IPs specifically generating 502s ($9 = HTTP status)
awk '$9 == 502 {print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -5

# Live error tail + config validation + safe reload
tail -n 100 /var/log/nginx/error.log
sudo nginx -t && sudo systemctl reload nginx
```

```python
from collections import Counter

with open("/var/log/nginx/access.log", encoding="utf-8") as fh:
    counts = Counter(line.split()[0] for line in fh if line.strip())

for ip, total in counts.most_common(5):
    print(f"{total}\t{ip}")
```

### Quick Reference Table (Blind-Spot Elimination)

| Concept / Tool | Mental Model | Common Trap | Verification Check |
| :--- | :--- | :--- | :--- |
| `awk` | Field filter + aggregator | Assuming columns never shift across custom log formats | Print a sample line first (`head -n 1`) |
| `sort \| uniq -c` | Group-by-count in shell | Forgetting `sort` before `uniq` | Check `-n` (numeric) and `-r` (descending) |
| `ss -tulpn` | Socket/listener truth table | Assuming service status = bound port | Confirm PID and bind address (`127.0.0.1` vs `0.0.0.0`) |
| `journalctl -u <svc>` | Systemd unit journal | Guessing app crashes from proxy logs | Filter with `-n 100 --no-pager` |
| GitOps `selfHeal` | Drift enforcer toward Git | Treating it as an automatic rollback | Audit commit history; revert bad PRs |