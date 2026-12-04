# /audit-breakglass

Audit a privileged ("break-glass") session on AWS + EKS: who did what, when, as which role, and what
they typed. Read-only.

## What it does

A break-glass alert tells you *that* someone assumed a privileged role. It doesn't tell you what they
did with it. CloudTrail covers AWS API calls, but not kubectl or anything typed inside an interactive
console pod. This skill rebuilds the whole session from three sources, collecting them in the order
they expire:

| Source | Shows | Typical retention |
|---|---|---|
| Pod logs (Loki, etc.) | The console pod's TTY stream, **including typed commands** | days to weeks |
| EKS audit log | Every kubectl action, the role it ran as, allowed or refused | whatever you set |
| CloudTrail | Sign-ins, role switches, and which role kubectl authenticated as | 90 days (lookup) |

It then interprets the identity signals (for example, `Go-http-client` `GetCallerIdentity` tells you
which role kubectl *actually* used, whatever the person thought they had switched to). It classifies
the session as read, write or debug, redacts secrets, and writes an audit record from
`templates/breakglass-audit.md`.

## Safety

- Read-only AWS profile and a non-privileged kube context only. It never uses the privileged role
  itself, which would create a new session to audit.
- It never runs `use-context` or `update-kubeconfig`.
- Raw console output stays in a scratch directory and is deleted at the end. Only the redacted copy
  goes into the record.
- Nothing is posted anywhere without your yes.

## Example

```
/audit-breakglass https://example.slack.com/archives/C000/p0000000000
```

```
/audit-breakglass alice.smith, staging (123456789012), yesterday around 4pm ET
```

Example findings (abridged):

```
Deadline: pod logs for this session expire Thu 14:00 UTC (72h retention). Pulling those first.

13:58:10  CloudTrail   Admin sign-in from the CLI; aws-cli identity check as Admin
13:58:31  EKS audit    create pods (ns shop) as ReadOnly -> 403
14:01:02  EKS audit    create pods/console-alice as Admin -> 201, attach 101
14:01:40  pod logs     read: Order.find(1234)
14:05:12  pod logs     WRITE: update! on 3 records (status corrected)
14:09:55  EKS audit    pod deleted (console exit)

Intentional: role switched deliberately from the CLI, but kubectl first ran as ReadOnly (403):
the kube credentials didn't follow the switch until 14:01.
No second alert: the 14:01 use rode on cached credentials from the 13:58 sign-in.
DB audit (pgaudit ddl,role): checked, nothing. Data writes aren't logged at that level.
```

## Requirements

- AWS CLI v2 with a read-only profile in the audited account; Logs Insights access to the EKS audit
  log group (EKS control-plane logging with `audit` enabled).
- kubectl with a non-privileged context; port-forward access to your log aggregator.
- `jq`, `perl`, `curl`.
- Optional: a chat connector (to read the alert and its thread) and a wiki/ticket connector (to file
  the record).

## Limits

- `kubectl exec` into an already-running pod usually isn't in pod logs. Test it in your cluster.
- DB audit only shows what its config captures. `pgaudit` at `ddl,role` doesn't log data writes.
- `pg_stat_statements` / Performance Insights corroborate but rarely prove. Statements are
  normalized, have no timestamps or sessions, and fast one-off writes are seldom in PI's sampled top
  SQL. They become strong evidence once consoles use their own DB role.
- If your alert fires on sign-in, uses that reuse cached credentials within the session don't alert
  again. The audit catches them; the alert doesn't.

## Phase 2

- A helper script for the collection steps (one command per source, consistent scratch layout).
- Optional per-role database audit logging for console sessions (for example a dedicated console DB
  role with `pgaudit.log = write`), so writes are captured at the database too.
