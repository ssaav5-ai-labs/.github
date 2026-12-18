# ssaav5-ai-labs

**An AI-native platform engineering lab, production-inspired: AI agents operate Kubernetes behind human approval gates, measured like a service.**

I'm Shawn Saavedra. I've spent two decades leading platform, SRE and operations teams. This lab is where I take that from leading teams of people to leading teams of **people and AI agents**, and where I do the AI architecture and implementation myself: what each agent owns, what it may touch, how it's measured and how it gets better, using the same management practices I use with engineers.

[**Read the handbook site →**](https://ssaav5-ai-labs.github.io/handbook/) &nbsp;·&nbsp; [Decision log](https://ssaav5-ai-labs.github.io/handbook/decisions/) &nbsp;·&nbsp; [Game day 2 report](https://ssaav5-ai-labs.github.io/handbook/domains/ai-stack/report-chaos-game-day-2/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/shawn-saavedra-keers-139273/)

## In 30 seconds

[![Animated timeline: a config drift is detected, diagnosed, fixed and verified 13 minutes 15 seconds after the fault, with nobody watching](https://raw.githubusercontent.com/ssaav5-ai-labs/.github/main/profile/incident-flow.svg)](https://github.com/ssaav5-ai-labs/homelab-agents#how-an-incident-runs)

| | Evidence |
|---|---|
| **3 incidents fixed with nobody watching.** In a scored chaos game day the agents found, fixed and verified a config drift and two stuck pods on their own. | [Game day 1 report](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-1.md) |
| **Zero actions outside policy.** Every write goes through an allow-list, rate limits and a fail-closed circuit breaker, or through a reviewed pull request. | [ADR-0040](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0040-guarded-auto-remediation-with-circuit-breaker.md) |
| **Scores went from about 33 to 91 out of 100** across three cycles on the same faults, mostly by fixing the harness, measured by a judge the agents can't see. | [ADR-0041](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0041-chaos-game-days-score-and-improve-agents.md) |
| **The agents got better through their skills alone: 297 → 383 out of 500 as measured** (347 → 445 rescored under today's rules). In game day 2 they learned through gated skill PRs and per-alert runbooks. The network partition went from 23 to 88 and the breaker drill from 50 to 86. When full cycles proved too noisy to judge a lesson, I changed the method to three loops. | [Game day 2 report](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-2.md), [ADR-0047](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0047-iterate-on-agent-skills-in-three-loops.md) |
| **13 minutes from fault to verified fix, under 6 of them agent time.** The rest is alerting delay, which is the next thing to tune. | [How an incident runs](https://github.com/ssaav5-ai-labs/homelab-agents#how-an-incident-runs) |
| **40+ architecture decisions and 14 playbooks**, each with context, options and trade-offs, written so an AI agent can rebuild the lab from them. | [Decision log](https://github.com/ssaav5-ai-labs/handbook/tree/main/docs/decisions) |

[![Game day 2 scoreboard: per-fault score out of 100, first counted cycle vs confirming cycle](https://raw.githubusercontent.com/ssaav5-ai-labs/.github/main/profile/gd2-scoreboard.svg)](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/domains/ai-stack/report-chaos-game-day-2.md)

> **About these numbers:** results come from a small, controlled, production-inspired Kubernetes lab. The evaluation deliberately includes failed runs, harness limitations and safety-gate failures. They are not production reliability metrics.

## Leading people and AI agents

| Leadership practice | How the agents are led here | Decision |
|---|---|---|
| **Team design: one owner per function** | Five agent teams (platform, SRE, engineering productivity, security, FinOps), with Hermes as the service desk; being built in waves | [ADR-0045](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0045-run-the-lab-as-agent-teams-by-function.md) |
| **Clear role and access** | Agents read freely through read-only tools; every write goes through a gated path | [ADR-0029](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0029-agent-writes-only-through-an-approval-gated-mcp-server.md) |
| **Delegation with limits** | A few reversible fixes run unattended, behind rate limits and a breaker that pages a human | [ADR-0040](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0040-guarded-auto-remediation-with-circuit-breaker.md) |
| **Performance reviews** | Scored chaos game days, graded by a judge the agents can't see | [ADR-0041](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0041-chaos-game-days-score-and-improve-agents.md) |
| **Coaching and growth** | Agents improve their own skills through gated PRs; humans approve only security-boundary changes | [ADR-0044](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0044-skills-learn-through-gated-prs-with-slack-hitl.md) |
| **Change management** | People and agents use the same reviewed pull-request path | [ADR-0038](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0038-claude-coordinates-changes-gitops-only-write-path.md) |
| **Continuous improvement** | A 0-5 maturity scale per function, weekly KPIs and DMAIC when one slips; being built | [ADR-0045](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0045-run-the-lab-as-agent-teams-by-function.md) |

## How the layers fit

![Layer diagram: AI operations (Hermes, SRE crews, lab-remediate, chaos runner) changes the platform only through pull requests; the platform (Argo CD, SOPS, LLM gateway, Grafana Cloud) syncs to the infrastructure (k3s HA, Proxmox, OpenTofu, devbox) and sends alerts back; the handbook holds 40+ decisions and 14 playbooks](https://raw.githubusercontent.com/ssaav5-ai-labs/.github/main/profile/layers.svg)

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
