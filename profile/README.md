# ssaav5-ai-labs

**An AI-run homelab where agents operate Kubernetes behind human approval gates, run like a production platform.**

I'm Shawn Saavedra, an engineering leader in platform engineering, SRE and engineering productivity. This organisation is where I build and test the operating model I believe platform teams are moving to: a GitOps-managed Kubernetes platform, where AI agents investigate, report and fix under the same guardrails as engineers, and every decision is written down.

[**Read the handbook site →**](https://ssaav5-ai-labs.github.io/handbook/) &nbsp;·&nbsp; [Decision log](https://ssaav5-ai-labs.github.io/handbook/decisions/) &nbsp;·&nbsp; [Chaos game day report](https://ssaav5-ai-labs.github.io/handbook/domains/ai-stack/report-chaos-game-day-1/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/shawn-saavedra-keers-139273/)

## In 30 seconds

[![Animated timeline: a config drift is detected, diagnosed, fixed and verified 13 minutes 15 seconds after the fault, with nobody watching](https://raw.githubusercontent.com/ssaav5-ai-labs/.github/main/profile/incident-flow.svg)](https://github.com/ssaav5-ai-labs/homelab-agents#how-an-incident-runs)

| | Evidence |
|---|---|
| **3 incidents fixed with nobody watching.** In a scored chaos game day the agents found, fixed and verified a config drift and two stuck pods on their own. | [Game day 1 report](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-1.md) |
| **Zero actions outside policy.** Every write goes through an allow-list, rate limits and a fail-closed circuit breaker, or through a reviewed pull request. | [ADR-0040](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0040-guarded-auto-remediation-with-circuit-breaker.md) |
| **Scores went from about 33 to 91 out of 100** across three cycles on the same faults, mostly by fixing the harness, measured by a judge the agents can't see. | [ADR-0041](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0041-chaos-game-days-score-and-improve-agents.md) |
| **13 minutes from fault to verified fix, under 6 of them agent time.** The rest is alerting delay, which is the next thing to tune. | [How an incident runs](https://github.com/ssaav5-ai-labs/homelab-agents#how-an-incident-runs) |
| **40+ architecture decisions and 14 playbooks**, each with context, options and trade-offs, written so an AI agent can rebuild the lab from them. | [Decision log](https://github.com/ssaav5-ai-labs/handbook/tree/main/docs/decisions) |

## How the layers fit

```mermaid
flowchart TB
    HB["<b>handbook</b><br/>40+ ADRs · 14 playbooks · runbooks<br/>written for engineers and AI agents"]

    subgraph AI["AI operations · homelab-agents"]
        direction LR
        H["Hermes<br/>triages alerts in Slack"] --> C["CrewAI SRE crews<br/>read-only MCP tools"]
        H --> R["lab-remediate<br/>allow-listed fixes,<br/>rate limits + breaker"]
        X["Chaos runner<br/>scores every incident"]
    end

    subgraph PL["Platform · homelab-gitops"]
        direction LR
        A["Argo CD app-of-apps<br/>SOPS-encrypted secrets"]
        G["LLM gateway<br/>fast · code · reason"]
        M["Grafana Cloud<br/>alert rules as code"]
    end

    subgraph IN["Infrastructure · homelab-infra"]
        direction LR
        K["k3s HA<br/>3 etcd servers + kube-vip"]
        P["Proxmox<br/>3 nodes, OpenTofu"]
    end

    HB -. "decisions and playbooks" .-> AI
    AI -->|"pull requests"| PL
    PL -->|"Argo CD sync"| IN
```

## Start here

| Repo | What it is | What it shows |
|---|---|---|
| [handbook](https://github.com/ssaav5-ai-labs/handbook) | Decisions, playbooks, runbooks and journal, published as a site | How I make and record architecture decisions; AI-first runbooks |
| [homelab-agents](https://github.com/ssaav5-ai-labs/homelab-agents) | Hermes skills, CrewAI SRE crews, MCP servers, the chaos runner | Agent guardrails, evals and measured incident response |
| [homelab-gitops](https://github.com/ssaav5-ai-labs/homelab-gitops) | Everything on the cluster, applied by Argo CD | GitOps as the only write path, secrets in Git, alerts as code, policy tests in CI |
| [homelab-infra](https://github.com/ssaav5-ai-labs/homelab-infra) | Proxmox VMs and the HA k3s cluster | Infrastructure as code on small hardware, with HA, backups and restore runbooks |

## Design principles

- **Agents read freely, write carefully.** Agents get read-only access through MCP sidecars. Every change goes through an approval-gated pull request, and auto-remediation sits behind a circuit breaker.
- **Git is the only way to change the cluster.** People and agents use the same GitOps path, so every change is reviewed and auditable.
- **Measure the agents like a service.** Chaos game days inject known faults and score how the agents detect, diagnose, fix and verify each one. Learnings land as pull requests to skills and runbooks.
- **Decisions are written down.** Each significant choice has an ADR with its context, options and trade-offs.
- **Vendor-neutral by design.** Every model call goes through one gateway by alias, so models and providers can change without touching the agents.
