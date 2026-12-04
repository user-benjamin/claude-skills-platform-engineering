# Break-glass audit: <user>, <account>, <YYYY-MM-DD>

**Session:** <user> · <privileged role> · <account> · started <UTC> (<local>)
**Auditor(s):** <names> · **Audited:** <date>
**Links:** alert · runbook/policy · ticket or incident

## Outcome

<One paragraph. Was the use justified and within policy? Any impact outside the account (external
APIs, customer-visible changes)? Is this the workflow you want, had it been prod?>

## Timeline

| UTC | Local | Source | Event |
|---|---|---|---|
| | | alert | Privileged role assumed |
| | | CloudTrail / EKS audit / pod logs / chat | … |
| **<time>** | | pod logs | **Write:** <what changed, which records> |

## The task

- **What were they doing?**
- **Why wasn't the normal role enough?**
- **Read, write, or debug?**
- **Time-critical?**
- **Outside impact** (external systems, stored credentials used)?

## How the privileged role was assumed

<Intentional or accidental, and the evidence for it: user-agent signals, refused-then-allowed
pattern, what the person said.>

## Evidence

| Source | Shows | Retention | Status |
|---|---|---|---|
| Alert | Who, account, time | | |
| CloudTrail | Sign-ins, role switches, which role kubectl used | 90 days | |
| EKS audit log | Every kubectl action, role, result | | |
| Pod logs | Console transcript, incl. typed commands | | |
| DB audit (e.g. pgaudit) | <what its config can and can't show> | | |
| DB statement stats (pg_stat_statements / Performance Insights) | Corroboration only: normalized, no timestamps or sessions | | |

<Redacted transcript, collapsed.>

## The record (against your break-glass policy)

- [ ] Who, account, when
- [ ] Why normal permissions weren't enough
- [ ] What was done
- [ ] Evidence attached
- [ ] Linked from the alert thread / incident

## Decisions

- <question for people, unless decided>

## Actions

- [ ] <action> · <owner> · <date>

## Process gaps

- <what the audit couldn't see, and what would fix it>

## How the evidence was collected

<Exact commands and queries, so the next auditor can repeat them.>
