# ssaav5-ai-labs

**An AI-native platform engineering lab, run like a production platform.**

I'm Shawn Saavedra, an engineering leader in platform engineering, SRE and engineering productivity. This organisation is where I build and test the operating model I believe platform teams are moving to: a GitOps-managed Kubernetes platform, where AI agents investigate, report and propose fixes under the same guardrails as engineers.

## What's here

| Layer | What it does | Repo |
|---|---|---|
| Infrastructure | Three-node Proxmox cluster and HA k3s (embedded etcd, kube-vip), provisioned with OpenTofu | [homelab-infra](https://github.com/ssaav5-ai-labs/homelab-infra) |
| Platform | Argo CD app-of-apps as the single write path; secrets in Git with SOPS/age; Grafana alert rules synced from Git by CI | [homelab-gitops](https://github.com/ssaav5-ai-labs/homelab-gitops) |
| AI operations | Hermes and CrewAI SRE crews, exposed as MCP tools, for alert triage, capacity reports and guarded remediation | [homelab-agents](https://github.com/ssaav5-ai-labs/homelab-agents) |
| Knowledge | 40+ architecture decision records, playbooks and runbooks, written for engineers and AI agents | [handbook](https://github.com/ssaav5-ai-labs/handbook) |

## Design principles

- **Agents read freely, write carefully.** Agents get read-only access through MCP sidecars. Every change goes through an approval-gated pull request, and auto-remediation sits behind a circuit breaker.
- **Git is the only way to change the cluster.** People and agents use the same GitOps path, so every change is reviewed and auditable.
- **Measure the agents like a service.** Chaos game days inject known faults and score how the agents detect, diagnose, fix and verify each one. Learnings land as pull requests to skills and runbooks.
- **Decisions are written down.** Each significant choice has an ADR with its context, options and trade-offs.

## Start here

1. [Decision log](https://github.com/ssaav5-ai-labs/handbook/tree/main/docs/decisions): the quickest way to see how the platform was designed.
2. [homelab-agents](https://github.com/ssaav5-ai-labs/homelab-agents): the AI SRE crews and their guardrails.
3. [homelab-gitops](https://github.com/ssaav5-ai-labs/homelab-gitops): how the platform is run.

[LinkedIn](https://www.linkedin.com/in/shawn-saavedra-keers-139273/)
