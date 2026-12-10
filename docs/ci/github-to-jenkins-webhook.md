# GitHub → Jenkins: the correct trigger path for an internal host

First used in `Irongate-Digital/api-postpaid` (10 Dec 2026) and proven end to end: merge to `main` →
image build in Actions → webhook → Jenkins `IDSL/deploy-postpaid` **#20 SUCCESS**,
`verify OK: 4 app container(s)`. This is the recipe to follow when moving another repository onto the
IDSL Jenkins.

## 1. The rule that decides the architecture (not a preference)

| Sender | Source IPs | Allowlistable? |
|---|---|---|
| **GitHub webhook delivery** | **9 CIDRs** in `https://api.github.com/meta` → `hooks` | yes — one WAF expression |
| **GitHub Actions runner** (a `curl` step inside a job) | **~8,350 CIDRs** in `meta` → `actions` | no, impossible |

Therefore: **never call Jenkins from inside an Actions job.** Use a repository-level webhook
(`Settings → Webhooks`); Jenkins checks out the rest from SCM on its own.

Those numbers change over time — read the current list with
`curl -s https://api.github.com/meta | jq .hooks`.

## 2. WAF expression (Cloudflare)

For a zone fronted by a `jenkins-<random>.<domain>` hostname:

```txt
(starts_with(http.host, "jenkins-") and not ip.src in {<9 meta.hooks blocks>} and ip.src ne <office-ip>)
```

Also: **Browser Integrity Check** and Bot Fight Mode can block the `GitHub-Hookshot` user agent. If a
delivery returns 403 while the CIDRs are right, add a **WAF skip** for the webhook path — do not
disable BIC zone-wide. Do not put Cloudflare Access in front of the webhook path: GitHub deliveries
cannot send Access service-token headers.

## 3. Job configuration (Generic Webhook Trigger)

All three must be right at once; two out of three means the job either never fires or deploys on
every completed workflow, including failed ones.

| Field | Value |
|---|---|
| Post content parameters | `IMAGE_TAG` ← `$.workflow_run.head_sha` · `WORKFLOW_NAME` ← `$.workflow_run.name` · `WORKFLOW_CONCLUSION` ← `$.workflow_run.conclusion` · `WORKFLOW_EVENT` ← `$.workflow_run.event` |
| Filter text | `$WORKFLOW_NAME $WORKFLOW_CONCLUSION $WORKFLOW_EVENT` |
| Filter regexp | `^<build workflow name> success push$` |
| `genericRequestVariables` | **leave empty** — a `workflow_run` payload is JSON, not form/query data |
| `printPostContent` | `false` (the payload never lands in the build log) |
| Token | in the job config only; never in repo `vars` |

A GWT variable whose name matches a job parameter **fills that parameter**. That is why `IMAGE_TAG`
from `head_sha` reaches `params.IMAGE_TAG` without touching the Jenkinsfile — and why the deploy is
pinned to the commit that was actually built rather than to whatever `main` points at when the job
starts.

A wrong `regexpFilter*` or `silentResponse` is the most common cause of "why did no build appear";
check those before suspecting the network.

## 4. Rollout order (do not invert it)

1. The Jenkins job exists and runs green manually at least once.
2. Add `genericVariables` and the filter to the job.
3. Test **without deploying**, using a dry run:

   ```bash
   curl -sS -X POST -H 'gwt-dry-run: true' -H 'Content-Type: application/json' \
     -d '{"workflow_run":{"name":"<build workflow>","conclusion":"success","event":"push","head_sha":"<test-sha>"}}' \
     "https://jenkins-<random>.<domain>/generic-webhook-trigger/invoke?token=<token>"
   ```

   It must answer `triggered: true` with the variables resolved, and `triggered: false` for a
   `conclusion: failure` payload. A dry run does not start a build.
4. Create the repo hook (`workflow_run` only) — **inactive at first** if unsure.
5. Activate it, then complete one real release and check the delivery log (`200`).

## 5. Two Jenkinsfile pitfalls that fail the build *after* a successful deploy

- **`script-security` rejects some Groovy methods in sandboxed pipelines.** `takeWhile`, `findAll`
  and `join` are `staticMethod DefaultGroovyMethods`; the ones missing from the whitelist throw
  `RejectedAccessException` **mid-stage**, not at parse time. Use plain JDK constructs instead:
  `readLines()` + `indexOf()` + `subList()` + `for (def x in …)` + `List.add()`.
  `pipeline-model-converter/validate` still reports "successfully validated" for code the sandbox will
  reject later — do not rely on it.
- **A `verify` stage may only judge application images.** Comparing the whole `docker ps` output counts
  stock images (e.g. `redis:7-alpine`) as drift and fails a build whose deploy succeeded. Filter by the
  image repo prefix and report how many containers were inspected, so a missing container cannot pass
  as "OK".

To exercise either one without deploying: create a throwaway `<sandbox>true</sandbox>` job via
`createItem` that runs the block against test data (one clean case, one drift case), read the console,
then `POST /job/<tmp>/doDelete`.

## 6. Deliberately out of scope

- **Callback to GitHub** (Jenkins posting a commit status / check run) is not wired, so GitHub has no
  signal that a deploy happened.
- **Dead-man alerting** does not exist yet: if GitHub → Cloudflare → Jenkins breaks, the only symptom
  is "no deploy". A checker **cannot** run on GitHub Actions (runners stay blocked by the WAF, see §1);
  it has to run on a host inside the network (a cron on the Jenkins host) with an explicitly chosen
  outbound channel (SMTP relay, chat bot, webhook).
