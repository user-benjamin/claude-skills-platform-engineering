# claude-skills-platform-engineering

A collection of [Claude Code skills](https://code.claude.com/docs/en/skills) purpose-built for platform engineers. Every skill today is a slash command, and most need nothing but Claude — see [Dependencies](#dependencies) for the exceptions. A Claude API agent layer for complex multi-step workflows is planned; see [Roadmap](#roadmap).

## What's Inside

| Skill | Command | Description |
|---|---|---|
| Terraform Reviewer | `/review-terraform` | Reviews a terraform plan — categorizes changes as routine, worth reviewing, or destructive surprises (changes Terraform shows as updates but that actually destroy resources). Uses web search to verify provider-specific ForceNew behavior. |
| ADR Writer | `/write-adr` | Interviews you, then writes a fully populated Architecture Decision Record to `docs/adr/` |
| K8s Triage | `/explain-k8s-error` | Live cluster investigation — reads local Helm values, runs non-destructive kubectl commands, explains every finding with reasoning and docs links. Never takes destructive actions autonomously. |
| WAF Triage | `/explain-waf` | Live WAF/ALB investigation — determines whether a blocked request was stopped by the WAF or the app, pulls the exact terminating rule and matched pattern from WAF logs, and checks whether the block is specific to that request or affects everyone on that path. Read-only, never modifies WAF/ALB config. |
| Chart Generator | `/gen-chart` | Generates a production-grade Helm chart or Kustomize manifests. Scans repo for context, asks before assuming, walks through component selection with caveats, then writes files to disk. |
| Runbook Writer | `/write-runbook` | Reviews the current debugging/incident session and distills it into a reusable runbook |
| PR Description | `/pr-description` | Combines live `git diff` with conversation context to write a PR description. Uses repo template if one exists, otherwise falls back to standard summary/problem/acceptance criteria/testing structure. |
| Project Proposal | `/project-proposal` | Generates a structured project proposal with executive summary, goals, metrics, timeline, risks, and stakeholders |
| Presentation Maker | `/make-presentation` | Creates a complete Slidev presentation from a topic outline — slides, speaker script, diagrams, real code examples — ready to `npm run dev` |
| Dashboard Generator | `/gen-dashboard` | Generates a Grafana dashboard (RED metrics + K8s resource panels) for a service, then opens it in your logged-in Grafana and tunes it against the live render. First browser-driven skill — needs the Claude in Chrome MCP for the visual check. |
| Contribution Binder | `/i-love-me` | Monthly, evidence-backed record of your contributions to your team and company, crawled from whatever work systems you've connected (tracker, docs, chat, code, incidents, cost). Assembles it into a self-assessment draft at review time. Read-only; full detail stays on your machine, with an optional sanitized copy in a private repo. |
| Break-Glass Auditor | `/audit-breakglass` | Rebuilds a privileged AWS + EKS session from CloudTrail, the EKS audit log and pod logs (including commands typed in a console pod), collecting the shortest-retention source first, then redacts secrets and writes an evidence-backed audit record. Read-only. |

## Architecture

```
.claude/skills/              ← Claude Code slash commands
    audit-breakglass/        ← Privileged-session audit
    explain-k8s-error/       ← Kubernetes investigation
    explain-waf/             ← WAF/ALB investigation
    gen-chart/               ← Helm/Kustomize generation
    gen-dashboard/           ← Grafana dashboard generation
    i-love-me/               ← Monthly contribution record for reviews
    make-presentation/       ← Slidev presentation generation
    make-ticket/             ← Jira ticket generation
    pr-description/          ← Pull request descriptions
    project-proposal/        ← Project proposals
    review-terraform/        ← Terraform plan review
    write-adr/               ← Architecture decision records
    write-runbook/           ← Incident runbooks

templates/                  ← Shared output templates
scripts/lint-skills.py       ← Structural validation
.github/workflows/lint.yml   ← CI validation
```

Skills use Claude Code's `$ARGUMENTS`, live shell injection where needed, and
shared templates for structured output. The repository includes a structural
validator that checks skill metadata, required documentation, and template
references on every pull request.

**Browser-driven skills** drive a real Chrome tab (via the Claude in Chrome MCP)
so Claude can *see* a rendered UI and tune it with you — for example,
`gen-dashboard` checks a Grafana render. These need the browser extension and
MCP connected and declare their tools in `allowed-tools`. See
[`docs/browser-driven-skills.md`](docs/browser-driven-skills.md).

## Installation

### All skills (recommended)

```bash
git clone git@github.com:user-benjamin/claude-skills-platform-engineering.git
cd claude-skills-platform-engineering 

# Install skills and shared templates globally
mkdir -p ~/.claude/skills ~/.claude/templates
cp -r .claude/skills/* ~/.claude/skills/
cp -r templates/* ~/.claude/templates/
```

> **Note:** copy the *contents* of `templates/` (`templates/*`) into `~/.claude/templates/`, not the directory itself. `cp -r templates ~/.claude/templates/` nests it as `~/.claude/templates/templates/` when the destination already exists, and the skills' `` !`cat ~/.claude/templates/<name>.md` `` lookups will silently come back empty.

### Single skill

```bash
cp -r .claude/skills/write-adr ~/.claude/skills/
```

### Dependencies

Most skills do not require a separate runtime or package installation.
`/i-love-me` runs a stdlib-only Python 3 script for its leak check.
Browser-driven skills additionally require the Claude in Chrome extension and
MCP server; see [`docs/browser-driven-skills.md`](docs/browser-driven-skills.md).

## Usage

Once installed, invoke any skill from within Claude Code:

```
/write-adr "why we chose Karpenter over Cluster Autoscaler"
/review-terraform
/explain-k8s-error "OOMKilled on pod payments-7d9f"
/explain-waf "76.234.106.156 around 11:30-12:30 EST on 2026-07-31"
/gen-chart "a nodejs api with HPA, PDB, and external secret"
/write-runbook "payments service p99 latency spike at 3pm"
/pr-description
/project-proposal "centralize platform observability"
/make-ticket "add a PDB to the payments service"
/make-presentation "infra prio and planning — k8s, waf status, neo migration, roadmap"
/gen-dashboard "payments-api nodejs"
/i-love-me
```

## Skill Reference

Each skill has a `README.md` in its own directory (`.claude/skills/<skill>/README.md`) covering what it does, an example invocation, and example output.

## Roadmap

A planned `agents/` layer would let complex skills shell out to Python scripts that call the Claude API directly for structured, multi-step output, rather than relying on shell injection alone:

```
agents/                  ← Claude API agents (planned — not yet implemented)
    terraform_reviewer.py
    adr_writer.py
    runbook_generator.py
```

This would add a dependency (`pip install anthropic` and an `ANTHROPIC_API_KEY`) for the skills that use it. Not yet built — proposals welcome in [`WISHLIST.md`](WISHLIST.md).

## Contributing

Ideas for new skills go in [`WISHLIST.md`](WISHLIST.md). PRs welcome.
