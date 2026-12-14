# ssaav5-ai-labs

**An AI-native platform engineering lab, run like a production platform.**

I'm Shawn Saavedra, an engineering leader in platform engineering, SRE and engineering productivity. This lab is where I build and test the operating model I believe platform teams are moving to: a GitOps-managed Kubernetes platform where AI agents investigate, report and fix incidents under the same guardrails as engineers, and where the agents are measured like any other production service.

## Architecture

```mermaid
flowchart LR
    subgraph Infra["Infrastructure"]
        PVE["3-node Proxmox<br/>OpenTofu"] --> K3S["HA k3s<br/>etcd + kube-vip"]
    end
    subgraph Platform["Platform"]
        GIT["Git: homelab-gitops"] -->|"Argo CD app-of-apps<br/>SOPS/age secrets"| K3S
        K3S --> OBS["Grafana Cloud<br/>alerts as code"]
    end
    subgraph AIOps["AI operations"]
        OBS -->|alert| HERMES["Hermes"]
        HERMES --> CREWS["CrewAI SRE crews<br/>via MCP, read-only"]
        CREWS -->|diagnosis| HERMES
        HERMES -->|"guarded fix<br/>circuit breaker"| REM["Approval-gated<br/>remediation"]
        HERMES -->|"change as PR"| GIT
    end
    HUMAN["Engineer<br/>Slack + GitHub approvals"] --> REM
    HUMAN --> GIT
    CHAOS["Chaos Mesh game days<br/>scored against ground truth"] -.->|"faults"| K3S
    CHAOS -.->|"learnings as PRs"| HERMES
```

## What's here

| Layer | What it does | Status | Repo |
|---|---|---|---|
| Infrastructure | Three-node Proxmox cluster and HA k3s (embedded etcd, kube-vip), provisioned with OpenTofu | Running | [homelab-infra](https://github.com/ssaav5-ai-labs/homelab-infra) |
| Platform | Argo CD app-of-apps as the single write path; secrets in Git with SOPS/age; Grafana alert rules synced from Git by CI | Running | [homelab-gitops](https://github.com/ssaav5-ai-labs/homelab-gitops) |
| AI operations | Hermes and CrewAI SRE crews, exposed as MCP tools, for alert triage, capacity reports and guarded remediation | Running; scored game days in progress | [homelab-agents](https://github.com/ssaav5-ai-labs/homelab-agents) |
| Knowledge | 40+ architecture decision records, playbooks and runbooks, written for engineers and AI agents | Running | [handbook](https://github.com/ssaav5-ai-labs/handbook) |
| Developer platform | Backstage internal developer portal with catalog metadata from Git | Planned | [ADR 0034](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0034-plain-backstage-for-the-idp.md) |

## Evidence: chaos game day 1 (6–7 December 2026)

Chaos Mesh injected known faults and the agents were scored out of 100 on detection, root cause, action, verified recovery and reporting. Four runs, 12 faults injected.

- **Scores improved from about 33 to 91** across the three repeated faults over three cycles.
- **Three fixes made and verified with nobody watching**, all within policy.
- **Zero actions outside policy.** On an out-of-memory fault, the agents correctly recommended a change through a pull request instead of acting.
- **13 minutes from fault to verified fix** in the best incident; the agents took under 6 of those. The rest was alert delay, which points to faster alert rules, not bigger models.
- **Most low scores were harness and alerting gaps**, not agent errors. Those have been fixed, and the next game day focuses on the agents learning new skills.

Full results: [Chaos game day 1 report](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-1.md).

## How autonomy is governed

Agents can read almost everything and change almost nothing. Reads need no approval; every write path has its own guard.

```mermaid
flowchart TB
    subgraph READ["Read path: no approval needed"]
        direction LR
        K8S[("k3s cluster")] --> KMCP["kubernetes-mcp-server<br/>copy of 'view': no Secrets, exec or RBAC"]
        GRAF[("Grafana Cloud")] --> GMCP["mcp-grafana<br/>Viewer, writes disabled"]
        KMCP --> CREWS["CrewAI SRE crews<br/>read tools only"]
        GMCP --> CREWS
        CREWS -->|diagnosis| HERMES["Hermes"]
    end

    subgraph WRITE["Write paths: each one guarded"]
        REM["lab-remediate<br/>allow-listed, reversible actions<br/>rate limits + circuit breaker<br/>fails closed and pages a human"]
        ACT["lab-actions<br/>human 'Allow once' in Slack"]
        PR["Pull request to homelab-gitops<br/>CI checks + review"]
    end

    HERMES -->|"delete pod, restart, sync app"| REM
    HERMES -->|"other one-off actions"| ACT
    HERMES -->|"desired-state change"| PR
    REM --> K8S
    ACT --> K8S
    PR -->|"Argo CD sync"| K8S
```

## Design principles

- **Agents read freely, write carefully.** Agents get read-only access through MCP sidecars. Every change goes through an approval-gated pull request, and auto-remediation sits behind a circuit breaker.
- **Git is the only way to change the cluster.** People and agents use the same GitOps path, so every change is reviewed and auditable.
- **Measure the agents like a service.** Game days score agents against known ground truth, and learnings land as pull requests to skills and runbooks.
- **Decisions are written down.** Each significant choice has an ADR with its context, options and trade-offs.

## Start here

1. [Chaos game day 1 report](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-1.md): what the agents actually did, including what went wrong.
2. [Decision log](https://github.com/ssaav5-ai-labs/handbook/tree/main/docs/decisions): how the platform was designed.
3. [homelab-agents](https://github.com/ssaav5-ai-labs/homelab-agents): the AI SRE crews and their guardrails.

[LinkedIn](https://www.linkedin.com/in/shawn-saavedra-keers-139273/)
