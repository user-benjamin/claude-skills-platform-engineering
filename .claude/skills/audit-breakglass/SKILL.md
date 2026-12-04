---
name: audit-breakglass
description: Audit a privileged ("break-glass") session on AWS + EKS end to end. Rebuilds what the person did (AWS API calls, kubectl actions, and the commands typed inside an interactive console pod) from CloudTrail, the EKS audit log and your pod-log aggregator, collecting the shortest-retention source first so nothing expires mid-audit. Redacts secrets, then writes an evidence-backed audit record. Read-only; never assumes the privileged role itself.
argument-hint: <alert link, or "user, account, approximate time">
---

## Safety rules: read these first

This skill is **read-only**. It reconstructs a session; it never changes anything.

You may ONLY use:
- AWS: a **read-only** profile in the account being audited, for `sts get-caller-identity`,
  `cloudtrail lookup-events`, `logs describe-log-groups` / `start-query` / `get-query-results`,
  `eks describe-cluster`, `eks list-associated-access-policies`, `eks describe-access-entry`,
  `rds describe-db-clusters` / `describe-db-instances`, `pi describe-dimension-keys` /
  `get-resource-metrics`.
- kubectl: a **non-privileged** context, named with `--context` on every command. Only `get`,
  `auth can-i`, and `port-forward` to the log aggregator.

You must NEVER:
- Use the privileged role's own profile or kube context, or loop over contexts/profiles. Using
  privileged credentials during the audit creates a new session to audit (and usually an alert).
- Run `kubectl config use-context`, or `aws eks update-kubeconfig`: both rewrite the user's
  kubeconfig.
- Change IAM, EKS access entries, IaC, or anything in the cluster.
- Paste raw console output anywhere. An interactive console prints whatever it touches: keys,
  tokens, customer data. Redact first (Step 7), and delete raw files before you finish (Step 9).
- Post to chat, tickets or wikis without showing the user the content and getting a yes.

If the audit shows a normal role is missing something people legitimately need, write it up as a
**Proposed Change (requires IaC)**: what, why, blast radius. Don't make the change.

---

## Step 1: Ask the opening question

The user's context (if provided): $ARGUMENTS

If $ARGUMENTS is empty, open with exactly:

> **Which privileged session are we auditing?** Paste the alert (or its link), or give me the person,
> the AWS account, and roughly when it happened.

Wait for the answer.

---

## Step 2: Resolve the session, the environment, and the deadline

From the alert (read it with a chat tool if one is connected; otherwise ask the user to paste it):
**user**, **account**, **alert time (UTC)**. Set the window to alert time −1h to +2h. Sessions are
usually capped at an hour, but people switch roles before and after.

Read the alert channel for about 30 minutes either side, too. People often narrate what they're hitting,
and that's evidence of intent.

Then discover the environment live. Don't assume names:

```bash
grep '^\[profile' ~/.aws/config                       # pick the read-only profile for the account
aws sts get-caller-identity --profile <ro-profile>     # session live?
aws eks list-clusters --profile <ro-profile> --region <region>
aws eks describe-cluster --name <cluster> --profile <ro-profile> --region <region> \
  --query 'cluster.logging.clusterLogging[?enabled].types'   # is "audit" enabled?
aws logs describe-log-groups --profile <ro-profile> --region <region> \
  --log-group-name-prefix /aws/eks/<cluster> --query 'logGroups[].[logGroupName,retentionInDays]'
kubectl config view -o json | jq -r '.contexts[]|.name+" -> "+.context.user'   # pick a non-privileged one
kubectl --context <ctx> get svc -A | grep -iE 'loki|log'    # find the log aggregator
```

Ask the user for anything you can't discover: the log aggregator's retention, and how interactive
consoles are launched (for example, `kubectl run <name> -it` with the app image, and the pod naming).

**State the deadline out loud:** the earliest-expiring source's cutoff, which is alert time plus the
shortest retention. Pod logs are often kept for days, not months. If the cutoff is within a day, say
so first.

---

## Step 3: Pod logs, the console transcript (usually the shortest retention)

An interactive console started with `kubectl run … -it` is a pod whose stdout is a TTY. Most log
shippers (Alloy, Promtail, Fluent Bit) collect that stream, and for a TTY that is the **whole terminal,
typed commands included**. It's often the only command-level record that exists.

If you don't know the console pod's name, get it from the EKS audit log (Step 4's query, filtered to
`verb = "create"` and `objectRef.resource = "pods"`). That takes seconds, so then come straight back
here.

Loki example (adjust for your aggregator):

```bash
kubectl --context <ctx> port-forward -n <logs-ns> svc/<loki-gateway> 31000:80 &
PF=$!
curl -s -G http://127.0.0.1:31000/loki/api/v1/query_range \
  -H 'X-Scope-OrgID: <tenant, if multi-tenant>' \
  --data-urlencode 'query={namespace="<ns>", pod="<console-pod>"}' \
  --data-urlencode "start=<epoch ns>" --data-urlencode "end=<epoch ns>" \
  --data-urlencode 'limit=5000' --data-urlencode 'direction=forward' > <scratch>/podlogs-raw.json
kill $PF
```

Save raw output to a scratch directory, never a repo. Read it to reconstruct the session, but don't
paste it unredacted.

**Coverage limits; state them in the record:**
- `kubectl exec` into an already-running pod usually does **not** reach pod logs. Exec output is
  streamed to the client, not written to the container's stdout. Test this in your cluster before
  relying on it either way.
- Very short-lived pods can be missed by the shipper's discovery.

---

## Step 4: EKS audit log, every kubectl action

CloudWatch Logs Insights on `/aws/eks/<cluster>/cluster` (read-only profile), over the window:

```
fields @timestamp, user.username, verb, objectRef.resource, objectRef.subresource,
       objectRef.namespace, objectRef.name, responseStatus.code
| filter user.username like /<user>/
| filter verb not in ["get","list","watch"] or objectRef.subresource in ["exec","attach","log","portforward"]
| sort @timestamp asc
```

The result shows pod create, attach, exec and delete, the role each ran as (with IAM Identity Center:
`AWSReservedSSO_<PermissionSet>_…/<user>`), and the result code (403 refused, 201 created, 101
attach/exec upgraded). Then rerun it filtered to the privileged role, from the session end to now, to
confirm nothing ran later as that role. A kubeconfig left pointing at it would show up here.

It does **not** show container arguments or anything typed inside a session.

---

## Step 4b: Database statements (Performance Insights + pg_stat_statements)

If the app uses PostgreSQL, check its statement stats, and do it before CloudTrail: Performance Insights
often keeps only 7 days. Treat it as **corroboration**, not proof:

- `pg_stat_statements` keeps cumulative counts per **normalized** statement (constants become `$1`),
  per DB role, **per instance**. It has no timestamps, no session or client, and no parameter values.
  If consoles connect as the app's own DB role, an ORM write from a console looks exactly like the
  app's normal traffic. When the view fills up (`pg_stat_statements.max`) it evicts the rarest
  statements first, which are exactly the one-off console queries. A restart or failover resets it.
  Per-entry `stats_since` exists only on PG 17+; on older versions use
  `pg_stat_statements_info.stats_reset` (PG 14+).
- **RDS/Aurora Performance Insights** adds time: per-minute SQL stats (built on `pg_stat_statements`)
  through a read-only AWS API. But it only lists statements caught by its load sampling, so a fast
  one-off `UPDATE` usually isn't there.

Read-only Performance Insights query against the instance that was the writer at the time:

```bash
aws rds describe-db-clusters --profile <ro-profile> --region <region> \
  --db-cluster-identifier <cluster> --query 'DBClusters[0].DBClusterMembers[].[DBInstanceIdentifier,IsClusterWriter]'
aws rds describe-db-instances --profile <ro-profile> --region <region> \
  --db-instance-identifier <writer> --query 'DBInstances[0].[DbiResourceId,PerformanceInsightsEnabled,PerformanceInsightsRetentionPeriod]'
aws pi describe-dimension-keys --service-type RDS --identifier <DbiResourceId> \
  --profile <ro-profile> --region <region> --start-time <start> --end-time <end> \
  --metric db.load.avg --group-by '{"Group":"db.sql_tokenized","Limit":25}' \
  --additional-metrics db.sql_tokenized.stats.calls_per_sec.avg
```

Look for statement shapes matching the transcript's writes (the same tables), and for anything that is
not ORM-shaped (hand-written SQL). Also try `--group-by '{"Group":"db.user"}'`.

A direct `pg_stat_statements` query needs a DB connection. This skill's read-only path doesn't
include one, so only run it with the user's OK, over their DB access route:

```sql
SELECT stats_reset, dealloc FROM pg_stat_statements_info;   -- dealloc > 0 means entries were evicted
SELECT r.rolname, s.calls, s.rows, left(s.query, 200) AS query
FROM pg_stat_statements s JOIN pg_roles r ON r.oid = s.userid
WHERE s.query ILIKE '%<table from the transcript>%'
ORDER BY s.calls ASC LIMIT 50;                              -- rare shapes first
```

Record it as **"checked: found / not found"**, with these limits written next to it.

**What would make the database layer real evidence:** a dedicated DB role for console sessions.
Then `pg_stat_statements` filtered to that role is everything a console ran, and pgaudit's `write`
class can be enabled for that role alone.

---

## Step 5: CloudTrail, AWS calls and role switches

```bash
aws cloudtrail lookup-events --region <region> --profile <ro-profile> \
  --lookup-attributes AttributeKey=Username,AttributeValue=<user> \
  --start-time <start> --end-time <end> --max-results 200 --output json > <scratch>/cloudtrail.json
jq -r '.Events[] | (.CloudTrailEvent|fromjson) as $e | [.EventTime, .EventName,
  ($e.userIdentity.arn // "-" | split("/") | .[-2:] | join("/")), ($e.userAgent // "-")[0:40]] | @tsv' \
  <scratch>/cloudtrail.json | sort
```

With IAM Identity Center the username is the Identity Center user name. `lookup-events` covers 90 days
of management events. Older or data-plane events need your organization trail in S3.

---

## Step 6: Interpret the signals

| Signal | Meaning |
|---|---|
| `AssumeRoleWithSAML` | A role sign-in, which is what most break-glass alerts trigger on |
| `aws-cli` `GetCallerIdentity` right after it, as that role | A deliberate CLI switch (a profile script confirming identity) |
| `Go-http-client` `GetCallerIdentity` | EKS authenticating a kubectl token. **Shows which role kubectl really ran as.** |
| kubectl 403 as the normal role, then 201 as the privileged role | Their kube credentials didn't follow their AWS switch at first |
| No `eks:DescribeCluster` from the user | `update-kubeconfig` wasn't run, so any fix was local |
| Privileged `GetCallerIdentity` later in the session, with no new `AssumeRoleWithSAML` | Cached credentials reused. If alerts fire per sign-in, **this use raised no new alert.** |

Classify the session as **read**, **write** (any ORM save/update/destroy, SQL DML, or task runner
invocation in the transcript) or **debug**. Mark every write with its time and the records it touched.
Flag calls to **external systems** made with stored credentials (integration clients, API tokens),
because they reach outside the account and outside these logs.

Decide **intentional vs accidental** from the evidence plus what the person said. Say which parts
you're inferring.

**Database audit logs:** check what your DB audit is configured to capture before citing it. For
example, `pgaudit.log = ddl,role` logs schema and role changes, **not** data writes. If it's empty for
the window, record "checked: none". Don't present it as evidence of writes.

---

## Step 7: Redact, then build the evidence set

Strip terminal escapes and redact before anything leaves the machine:

```bash
jq -r '[.data.result[].values[]] | sort_by(.[0]) | .[][1]' <scratch>/podlogs-raw.json \
  | perl -pe 's/\e\[[0-9;?]*[A-Za-z]//g; s/\e\][^\a]*\a//g; s/\r//g;
      s/((?:key|password|secret|token|api_key)[^:=\n"]*[:=]\s*")[^"]*/$1\[REDACTED\]/gi' \
  > <scratch>/podlogs-redacted.txt
grep -cE '"[0-9a-f]{32,}"' <scratch>/podlogs-redacted.txt   # bare hex secrets the pattern missed; expect 0
```

(perl, not `sed -I`: BSD sed on macOS has no case-insensitive flag.) Then **read the redacted file**
for what the pattern missed: bare keys, personal data, tokens in URLs. Fix them by hand and re-check.
The pattern is a floor, not a guarantee.

The evidence set is the CloudTrail JSON, the audit-log query results, and the redacted transcript.
CloudTrail includes source IPs, so note that wherever the record is shared.

---

## Step 8: Write the audit record

Ask the user where it goes (wiki page, ticket, or a local file). Use this structure:

!`cat ~/.claude/templates/breakglass-audit.md`

Fill in only what the evidence supports. Leave decisions as questions for people unless the user
gives you the answer. Attach the evidence set. Show the user the draft before publishing anything.

---

## Step 9: Clean up and report

```bash
rm -f <scratch>/podlogs-raw.json <scratch>/cloudtrail.json <scratch>/*audit*.json
```

Keep only what's attached to the record; those attachments are the durable copy. Confirm out loud
that the unredacted console output was deleted.

Finish with the outcome in one line, the deadline for any evidence not yet captured, and the open
decisions for the user.
