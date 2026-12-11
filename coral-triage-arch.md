# Coral triage system: end-to-end interview guide

Analysis date: December 11, 2026. Based on the checked-out code, not a live production inspection.

- Agent repository: `coral-triage-agent`, commit `76b3ac0` (December 1, 2026).
- Knowledge repository: `coral-system-workflow-triage-skills`, commit `a14404c` (December 1, 2026).
- Neither repository was modified. This guide is a separate study artifact.

Some README text and design documents describe older behavior. Where they disagree, this guide follows executable code and current diagnostic skills. Configuration values below are tracked defaults, not proof of the running deployment's settings.

## 1. The explanation to give first

> Coral triage is an asynchronous, evidence-driven diagnostic service for CI workflows. Given a workflow run ID, its Python backend reconstructs the workflow hierarchy, identifies actionable failures, and collects bounded logs and authoritative run metadata. It then routes each failed workflow template to a versioned diagnostic skill. A headless agent follows those runbooks, requests additional log or source evidence when necessary, and produces a classified report with findings and actions. Python reconciles that report against the real failed runs, stores structured and human-readable results, and streams progress to the UI. Production uses Kubernetes, Redis for distributed scheduling, shared storage for transcripts and skills, and Orion/Nova for durable results. Optional team agents provide team-specific diagnosis using separately consented credentials.

The important design is **deterministic orchestration and evidence collection around an agentic reasoning layer**. It is neither just a regex classifier nor an unconstrained chatbot reading all logs.

Distinguish three mechanisms:

| Mechanism | Question answered | How it works |
|---|---|---|
| Template routing | Which runbook applies? | Exact template-path lookup from skill frontmatter. |
| Ownership routing | Who should investigate/pay for this failed step? | Regular-step catalogue plus the trigger's team specification. |
| Issue classification | What failed, and who should act? | Mostly model reasoning under ordered, evidence-gated runbook rules; a few Python short circuits. |

There is no observed training pipeline, embedding index, vector database, or automatic learning from feedback in these repositories. Skills are authored Markdown, not learned classifier weights.

## 2. How the repositories divide responsibility

`coral-triage-agent` contains the service: FastAPI routes, scheduling, workflow and log helpers, subprocess management, MCP configuration, credential handling, persistence, streaming, React UI, deployment manifests, and tests.

`coral-system-workflow-triage-skills` contains the diagnostic policy: the global workflow dispatcher, template-specific skill indices, symptom/failure-mode references, common evidence rules, taxonomy, escalation guidance, and evaluation examples.

The inspected skills repository has 38 skill directories, 46 registered template paths, 110 Markdown files, and 18 evaluation cases. Not every skill is a template entry point: some provide shared guidance.

The split allows diagnostic knowledge to change without rebuilding the backend image. It also separates plumbing ownership from domain-expert ownership.

Primary sources: [runner.py](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py), [workflow dispatcher](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/SKILL.md), [template routing table](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/routing.md).

## 3. One request, end to end

```mermaid
flowchart TD
    Trigger[Manual request / RMQ HTTP bridge / A2A] --> Admission[Validate ID and provider; active/cache checks]
    Admission --> Queue[Redis queue and active claim]
    Queue --> Worker[Worker on one backend pod]
    Worker --> Preflight[WaaS tree + ODS enrichment + bounded step logs]
    Preflight --> Certain{Deterministic disposition?}
    Certain -->|Established WaaS infrastructure failure| Short[Report without LLM]
    Certain -->|Unresolved empty hierarchy| Unknown[UNKNOWN report without LLM]
    Certain -->|Needs investigation| Route[Template skills + step ownership]
    Route --> A[Platform agent]
    Route -->|Consented and configured| B[Team agent]
    A --> Merge[Reconcile findings and merge]
    B --> Merge
    Merge -->|When applicable| C[Summary aggregator]
    C --> Result[Markdown + HTML + structured JSON]
    Merge --> Result
    Short --> Result
    Unknown --> Result
    Result --> Nova[Orion REST writes / Nova durable results]
    Worker --> Events[Shared PVC event transcript]
    Events --> UI[SSE and report UI]
    Nova --> UI
```

### Admission and triggering

Manual trigger: `POST /api/v1/triage/{guid}`. It normally returns HTTP 202 with queued, resumed, or cached information. Repeated requests do not automatically create repeated model runs. A completed persisted report can be returned from cache. `force=true` bypasses completed-result reuse; it does not interrupt an already active triage.

Automatic trigger: `POST /api/v1/triage/process_rmq`. An upstream RabbitMQ bridge posts an event envelope; **the service does not itself implement a RabbitMQ consumer**. The GUID comes from `EventArgs.WorkflowRunRootId`. Do not claim this endpoint itself selects only particular workflow failures: upstream selection is outside these two repositories. `ai_spec.auto_triage:false` is explicitly acknowledged as skipped without queueing or spawning an agent.

The start path validates the ID, provider/model configuration, cluster-wide activity, completed-result reuse, and whether the ID corresponds to a known workflow before spending on a new investigation. The queue claim happens before clearing an old report, protecting against concurrent forced reruns.

For RMQ, provider selection follows query overrides, event fields, `ai_spec`, then defaults. The direct manual endpoint can accept provider/model/reasoning selection, but it is not equivalent to the RMQ team-agent handoff path.

A2A support exposes discovery at `/.well-known/agent-card.json` and a hand-written JSON-RPC subset at `/a2a`, including send, stream, get, and cancel operations. It extracts a workflow ID from message text and invokes triage. Its optional bearer configuration and PVC/in-process state behavior should not be described as identical to every REST guarantee.

Sources: [request admission](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/routers/triage.py:710), [RMQ endpoint](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/routers/triage.py:882), [A2A server](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/a2a_server.py).

### Queue and worker

Production uses a shared Redis queue. Lua atomically claims the active GUID, saves model/provider/reasoning selection, and enqueues it. Backend workers consume the list with `BLPOP` and track processing start times. A local asyncio queue is available when Redis is not configured.

The default concurrency limit is one workflow triage slot per pod. Ten tracked replicas therefore provide roughly ten workflow execution slots, assuming all are healthy. This is not a guarantee of ten total model subprocesses: a workflow can run platform and team agents concurrently, and incident analysis is separate.

A periodic reaper releases terminal/zombie activity, marks overdue processing failed after the execution timeout plus a grace period, and sweeps scratch/cache state. Cancellation uses Redis pub/sub to reach the owning pod.

This is not an exactly-once durable queue. Redis is a single transient instance with persistence disabled; pending jobs need reposting after Redis loss. The dequeue-to-processing transition is not one atomic transaction. Team specification/trigger side metadata is attached after the atomic enqueue, creating another possible handoff race.

Sources: [queue.py](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/queue.py), [Redis manifest](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/k8s/redis.yaml).

## 4. Preflight: build the evidence before asking the model

The runner first checks that the required skills catalogue is usable. It then waits briefly for workflow terminal state, using bounded backoff; it does not wait indefinitely for an actively changing run.

The preflight collector has a soft budget of 280 seconds, a hard budget of 300 seconds, and a 45-second log reserve. These are collection limits, separate from agent execution time.

### Reconstructing the workflow hierarchy

The authoritative tree source is the WaaS `/template/run/<guid>` API. ODS provides enrichment and some narrow ancestor lookup fallback; it is not the main tree backend. The main investigation is also not a broad Splunk or Grafana query.

The walker memoizes run bodies, understands multiple child-link formats, follows reusable workflow links and dynamic/fanout jobs, and uses visited/depth/deadline guards.

If the user supplies a child GUID, the service ascends to the true root to understand context. **The focal diagnostic scope remains that supplied run and its descendants.** It does not casually include unrelated sibling failures from elsewhere in the root tree.

### Selecting actionable failures

The service does not treat every red node as an independent cause:

- Async/non-gating children are excluded from gating failure analysis.
- Failed descendants beneath a successful controlling ancestor can be excluded.
- Real failed steps are surfaced.
- Failed/error runs with no step records can receive synthesized failure markers.
- Synthesized ancestor failures are pruned when a real descendant explains inherited failure.
- A root-only failure remains actionable when no useful child explains it.

Consequently, a surfaced "leaf" means an actionable failure unit, not necessarily a strict graph-theory leaf.

### Enrichment and bundle contents

The bundle includes root/focal IDs and ancestor chains, run status, template identity and revision, input values, failed steps, host/IP, run/configuration links, shared-host groups, ownership context, partial-data markers, phase timings, and available static-analysis/test output.

ODS access uses SQL Server/pyodbc with Kerberos. Batch queries reduce per-leaf round trips. Multiple ODS rows for a GUID are resolved conservatively toward the worse observed outcome. Host assignment prefers consistent WaaS runner identity; ambiguous evidence stays unknown.

Organization context is resolved once from the true root through Orion/Nova. It is used in links and CI output access. Static-analysis and test-result output is fetched through the CI Output API to avoid delayed ODS mirrors. Missing tokens/context, null outputs, and incomplete results are recorded rather than converted into invented evidence.

Root/template and WaaS job-mirror requests overlap with tree collection. Per-leaf template enrichment is parallelized, and log work is batched.

### Deterministic short circuits

Established WaaS infrastructure failure can produce a `CORAL INFRA ISSUE` report without an LLM. If a failed/nonterminal run has an empty hierarchy, the runner retries after 5 and 15 seconds; a still-contradictory empty result produces `UNKNOWN FAILURE` without an LLM. Missing telemetry alone is not proof of infrastructure failure and must not become `NO FAILURE`.

Sources: [execution pipeline](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:5180), [collection budget](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:1115), [collector](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:4771), [WaaS walker](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:752).

## 5. Exactly how logs are acquired and analyzed

### Log acquisition

The helper obtains an OAuth client-credentials token through Apigee and caches it in-process for approximately 50 minutes. It asks the per-step WaaS log API for an envelope, normally containing a signed archive URL. The archive is downloaded and the relevant `.log` member extracted.

Fallbacks cover several shapes of failure:

| Response/problem | Next action |
|---|---|
| Standard signed archive URL | Download archive, validate gzip, decode the log. |
| Non-dictionary/job-not-found response | Resolve WaaS job/task IDs and try task-specific logging. |
| No archive URL, but observability log path/query present | Read Elasticsearch-backed observability pages, preserve line ordering/gaps, repoll within bounds. |
| Completely empty envelope | Retry six attempts with 1, 2, 4, 8, 16-second delays. |
| HTML/XML redirect, expired signed URL, corrupt archive, failed fetch | Record a log-fetch error and evidence gap. |

The fallback logic is not a guarantee that every expired historical log can be recovered.

### Cheap initial evidence

Default preflight includes at most three failed-step logs per surfaced leaf and the last 80 lines of each. The bounded reader scans at most 20 million decoded characters per log, maintains a tail deque, and extracts representative errors. Batch size decreases for wider fanout; an aggregate roughly 300 Mi-character guard protects memory. Deadlines and partial markers constrain collection.

The decoded text is bounded, but compressed archive bytes can still be buffered in memory. Do not describe this as a fully constant-memory streaming archive pipeline. Also, a truncated `log_full_chars` value is the scanned size, not proof of the entire source log's size.

### Representative error extraction

Python identifies candidate lines; it does not assign the entire issue taxonomy through those regexes. The error accumulator:

- Skips shell xtrace/echo and routine prefixes or benign warnings.
- Uses a stronger case-sensitive error regex, with weaker fallback evidence.
- Retains up to four recent specific strong lines separately from generic propagation noise.
- Deduplicates/clusters the result into a bounded approximately 600-character excerpt.
- Avoids presenting `Process exited`, retry wrappers, or a final make/CLI exit code as the underlying cause when better evidence exists.

This matters because the last line of a build log is often only the shell reporting that an earlier operation failed.

### Targeted full-log investigation

The agent can call helpers rather than paste megabytes into its context:

| Helper | Purpose | Bounded output |
|---|---|---|
| `log_digest(run, step)` | Find decisive error regions in the available full log. | Last two error windows, approximately ±6 lines; 40-line tail; about 6,000 characters. |
| `log_grep(run, step, literal)` | Verify a specific symptom anywhere in the available full log. | Case-insensitive literal matching, count, up to ten hit windows with approximately ±3 lines; about 4,000 characters. |

Full decoded logs are cached on disk beneath `/tmp/triage-log-cache`. Complete files and partial files are distinguished; partial cache entries have a short lifetime. Bounded preflight does not write an incomplete tail as though it were a complete log.

`log_grep` distinguishes searching all available full-log content from an incomplete search. "Not present in an 80-line tail" is not the same as "not present in the full log." Even a complete search may be limited to the log evidence still available from the upstream service.

### What the model does with logs

It compares observed symptoms with the selected runbook, requests the decisive context, verifies relevant paths/hosts/source identities, distinguishes cause from wrappers and propagation, and applies the category's evidence gate. If evidence is unavailable or does not establish a catalogued cause, it reports the gap and uses `UNKNOWN FAILURE` when appropriate.

Sources: [bounded fetch](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3427), [error accumulator](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3763), [digest](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3805), [grep](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3930).

## 6. How the correct skills are selected

Every triage uses the global `triage-workflow` contract and its reporting conventions. Template-specific `SKILL.md` files declare supported template paths in `templates:` frontmatter. The backend scans this frontmatter dynamically.

The routing key is the exact template repository/path with the `@commit` suffix removed. A registered leaf template takes precedence; a registered root skill can provide fallback context. Distinct resolved templates are grouped rather than loading the entire catalogue indiscriminately.

Each skill is an index to relevant symptom/failure-mode references. The agent is directed to read the applicable reference, not every file. Common guidance—disk exhaustion, cancellation, test policy, source investigation—has a shared home.

Families include standard build/execution, CRM and continuous-integration CRM, BI CRM, SmartCSI, LINT preflight/dispatcher, AU/eCRM/lookahead, component tagging/promotion, Gerrit merge/review operations, downloads/uploads, test fanout, manifest sanity, CR movement, RTI/SBA, and lost-artifact generation.

The generated routing table and backend derive routing from the same declarations. Adding a supported template currently means updating skill frontmatter and regenerating/checking the table, not editing a historical Python `_TEMPLATE_TO_SKILL` dictionary.

Source: [dispatch implementation](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:47), [routing generator](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/scripts/gen-routing.py).

## 7. Classification: all 18 current categories

These are action-oriented diagnostic buckets. They distinguish failing systems and ownership, not just English error strings. The skill's Markdown table is the current taxonomy; the API parses it to expose category metadata.

| Category | Evidence/meaning | Typical next owner/action |
|---|---|---|
| GERRIT INFRA ISSUE | Proven Gerrit replication/ref/SHA failure, concurrency limits, or exhausted fetch retries with established Gerrit source mapping. | Gerrit/IT support. |
| IT INFRA ISSUE | Explicit network, DNS, TLS, authentication/gateway failures; non-CI on-prem own-disk/daemon failure. | IT support. |
| CORAL INFRA ISSUE | WaaS/platform launch, resource/setup, expired workspace, or orchestration failure. | Coral infrastructure. |
| TEST DEVICE ISSUE | Observed offline/lost device, boot/flash/connectivity/hardware evidence. | Test/device team. |
| TEST FAILURE | Other observed failing test results; not an inferred code regression. | Test team. |
| WORKFLOW CONFIG ISSUE | Wiring/inputs, undersized cloud workspace, or specifically proven registry/configuration patterns. | Fix workflow configuration. |
| CUSTOMER CONFIG ISSUE | Validations reject PCM, manifest, component/SI mapping, tagging data, or required CR coverage. | Component/configuration owner. |
| USER INPUT ISSUE | Launch-user permissions/lists, unknown CRT, or stale CRT with no promotable commits. | Correct user launch inputs. |
| LINT CONFIG ISSUE | Missing/wrong BOM, PLS, platform mapping in LINT. | LINT/BOM owner. |
| CI INFRA ISSUE | CI-owned filer disk/permission failure; CI task-host own-disk/daemon/registry infrastructure. | CI support. |
| SA INFRA ISSUE | Static-analysis tool/environment service failure. | SA/tooling team. |
| EXTERNAL SYSTEM ISSUE | Non-CI team filer disk exhaustion; named CSDS missing-revision and VerifySrc timeout modes. | Owning external/team service. |
| TEST SERVICE INFRA ISSUE | Test launch/results service crashes or HTTP 5xx, not an ordinary NotAvailable rejection. | Test service support. |
| MERGE FAILURE | Actual merge/cherry-pick rejection, outdated patchset, or branch movement. | Change/workflow owner rebases or resolves conflict. |
| COMPILE FAILURE | Genuine build/compile/link/build-input failure after ruling out applicable infrastructure modes. | Build/change owner. |
| SKIPPED TRIAGE | No investigation was performed for that scope. | Supply consented setup if investigation is wanted. |
| UNKNOWN FAILURE | Available evidence cannot establish the cause. | Obtain missing evidence or investigate manually. |
| NO FAILURE | Successful run or clean user abort without a genuine failure. | No failure action. |

Not every arbitrary external outage is `EXTERNAL SYSTEM ISSUE`: current policy reserves that label for specified modes; uncatalogued external failures can be `UNKNOWN FAILURE`.

### Ordering and mixed failures

Cancellation is examined before classification. Historical controlling workflow inputs, fail-fast configuration, and failure/termination timing matter. Merely being the earliest-started job does not prove a job caused cancellation. Downstream skipped/cancelled jobs are not automatically separate incidents.

The runbook distinguishes developer-fixable steps from platform-owned steps. A genuine platform-owned failure prevents reducing the entire run to `COMPILE FAILURE` or `NO FAILURE`. However, it still requires positive system evidence: an unexplained platform-step failure is not permission to guess an infrastructure category. Specific configuration exceptions also exist.

Mixed reports preserve multiple findings but carry one overall metadata category. Current infrastructure ordering is Coral, CI, SA, IT, Gerrit, test service, external; apply specific exception rules before generic ordering. For example, CI-host ownership can override a generic Coral infrastructure interpretation. The lead finding should explain the overall action, while independent compile findings appear later.

This action-based platform/developer distinction is **not** the same as the regular-step catalogue used for team routing and billing.

### What Python enforces versus what the prompt requests

Python extracts exactly one `**Issue Category:**` metadata line before the first `## Finding`. Finding-level categories do not compete with the overall metadata category. It accepts a syntactically valid uppercase value without requiring every API pod to have the same freshly synced vocabulary.

Therefore, the prompt's allowed-category contract is stronger than the extraction function's validation. Do not claim a strict server-side semantic classifier or confidence score. There is also an old Python category/precedence list used by compatibility paths; it is not the current run-report selection algorithm.

Sources: [full classification and reporting policy](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/reporting-conventions.md:90), [category parsing](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/issue_categories.py:42), [metadata extraction](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/issue_categories.py:93).

## 8. The best classification example: disk exhaustion

Suppose a log contains `No space left on device`. That string is a symptom, not a complete category. The system first establishes **the destination that ran out of space**, then host ownership where relevant.

| Established failing destination | Category |
|---|---|
| CI-owned `/prj/qct/orion/scratch/builds/PROD/CORAL/` or `lv_builds/PROD/CORAL/` filer | CI INFRA ISSUE, regardless of compute host. |
| Another team's filer tree | EXTERNAL SYSTEM ISSUE. |
| Own disk of an EC2 `i-...` host | WORKFLOW CONFIG ISSUE: allocate a larger workspace. |
| Own disk of a `coral-task-host*` / `ci-task*` host | CI INFRA ISSUE. |
| Own disk of another on-prem host | IT INFRA ISSUE. |
| Destination cannot be established | UNKNOWN FAILURE. |

If the tail lacks the destination, use digest/grep/context and run inputs to establish it. Never classify a shared-filer failure from the identity of the machine mounting it.

The recommended workspace input is template-specific: standard flows use `workspace.sizeGb`, CRM uses `workspace.size-gb`. Reusing an already allocated small workspace does not necessarily resize it; a new allocation may be required.

This is an excellent interview example because it demonstrates domain policy, evidence gathering, and action ownership—not simplistic keyword matching.

Source: [disk-exhaustion matrix](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/disk-exhaustion.md).

## 9. Source investigation: when a compiler error is not enough

A compiler diagnostic establishes a failure class, but claiming a culprit requires source evidence. The current shared policy requires source investigation for genuine compile findings in linked build skills, including secondary compile findings in mixed reports.

The agent resolves the affected asset and the historical revision actually built from recorded `changeSpec`, `sourceSpec`, or `syncSpec`, manifest data, and client mapping. It selects VCS by **compiled source ownership**, not by the repository hosting the workflow template. A GitHub workflow can build Perforce source; mixed builds require per-asset routing.

For Gerrit it reads exact patchset details/files/diffs and relevant relationships. For post-merge source it must pin the built commit rather than inspect today's HEAD. GitHub helpers similarly inspect the actual commit/PR patch. Perforce requires the recorded owning server, depot/client-view mapping, revision, and bounded history/diff evidence; a changelist number is not a server identity.

CRM continuous integration adds a mandatory `versioned.yaml` evaluated-manifest/label-delta procedure. It compares component labels on their mapped servers and includes an aggregate delta table. SmartCSI evaluation details help separate changes under evaluation from dependency changes.

The final claim must connect the changed file/symbol/input to the actual diagnostic. One candidate in the batch is not proof of causality. When historical revision/diff evidence is inaccessible, report the gap rather than name a culprit.

MCP means a tool protocol: the agent asks a configured server for a structured operation, receives the result, and incorporates it into its next reasoning turn. It is not an extra model and does not by itself supply a diagnosis.

Source: [mandatory compile-source investigation](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/compile-source-investigation.md).

## 10. Test-result handling and its limits

CI output identifies test jobs. The agent can use the configured Axiom interface to retrieve job metadata and unfiltered paginated results. The runbook uses a page size of 200 and a bounded overall retrieval limit; totals and partial markers matter. Filtering only to `Failed` would miss `Error` and other adverse outcomes.

The platform agent reports observed outcomes, test/device identities, available retry evidence, and result links. It does not automatically diagnose regression, flakiness, or culprit code from failed test results. Observed device failure can support the device category, but does not justify inventing a regression explanation.

Keep three situations separate:

- Missing launch trigger/meta-build input: workflow configuration.
- Launch/results service HTTP 5xx or crash: test-service infrastructure.
- Launched/completed test job with adverse results: test failure, or device issue when observed device evidence supports it.

User-facing prose is normalized to "test"/"test job" where the reporting policy requires it; step identifiers and real URLs remain useful evidence. Team-specific runbooks may permit deeper domain diagnosis than the narrow platform policy.

Source: [test-failure policy](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/test-failure-policy.md).

## 11. Agent runtime, tools, cost, and provider choice

The default runtime launches a headless Claude CLI subprocess, not a custom in-process reasoning loop. Python builds a bounded prompt, workspace, credentials, selected skill context, and MCP configuration. The CLI performs reasoning/tool turns; Python consumes its stream of events.

The tracked Claude command uses print mode, `--bare`, stream JSON with partial messages, explicit model selection, a per-process dollar budget, and permission bypass. Workspace instructions and generated prompts are intended contracts; their exact discovery behavior depends on the pinned CLI version. Do not infer it from an unrelated older local CLI.

The tracked default is Sonnet 4-6 through QGenie; explicit alternate model aliases are supported. Default platform cap is $5, with an execution timeout of 3,600 seconds and a configured thinking budget of 8,000 tokens. The execution timeout starts around agent consumption/spawn, not at initial queue submission; it is not a one-hour end-to-end SLA.

Configured tools include Gerrit, Orbit/CR metadata, optional Perforce sidecars, and a test service when configured. Main workflow/log evidence is provided by helper APIs and filesystem tools, not automatically by Splunk/Grafana servers available in some separate chat environment.

MCP credentials are written to per-GUID/per-payer configuration files with restrictive permissions and cleaned up. Platform and team currently receive the same configured server set, not a comprehensively payer-specific capability allowlist.

An optional log-scout tier is disabled by default. The Opus "judge" setting is explicitly dead configuration, not an active third-stage judgment pipeline.

### Optional Codex provider

Provider/model/reasoning can be chosen per request. Codex uses `codex exec --json` against a QGenie Responses-compatible endpoint. The model identifiers in configuration are gateway identifiers, not claims about public model availability.

Each run/payer gets a private `CODEX_HOME`; MCP configuration is translated into TOML. A local buffering proxy waits for a full upstream response turn, retries selected 429 cases, and adapts events to the common runner pipeline.

Codex cost is estimated from configured token rates or marked unavailable. The code does not provide an equivalent to Claude's hard `--max-budget-usd` enforcement. Provider support therefore does not imply identical budget/sandbox semantics.

Sources: [settings](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/config.py), [CLI construction](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:582), [Codex proxy](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/codex_proxy.py).

## 12. Optional platform + team + aggregator path

RMQ `ai_spec` can declare automatic-triage consent, billing mode, organization ID, a secret reference, team skill repositories mapped by step, a general fallback skill repository, and provider selection.

The regular-step catalogue is fetched from the template dashboard and cached. Routing operates at failed **step** granularity, not merely whole-leaf granularity. Missing catalogue data does not cause guessed team billing: work defaults to the platform path. Team skill matching uses case-insensitive, longest matching step-key behavior with a general fallback.

### The three roles

| Agent | Scope | Credentials and role |
|---|---|---|
| A: platform | Assigned platform failures | Base Coral skills, service payer. |
| B: team | Assigned regular/team failures | Team runbooks and consented team credential, or explicitly selected demo service billing. |
| C: aggregator | Already produced A/B reports | Tool-less summary reconciliation, separate small service budget. |

Team B gets a filtered bundle and separate workspace. Team skills take precedence, with base Coral skills available except the global platform dispatcher. The platform bundle redacts assigned team-step log evidence to avoid duplicate investigation, although preflight collected the original evidence once.

Team repositories are cached on the PVC with a one-hour TTL; a prior successfully fetched tree can be retained during refresh failures. GitHub installation access is obtained through the configured Apigee path.

### Consent and secrets

The team token is a reference such as `{{secrets.qgenie.auth-token}}`, resolved at spawn through Vault AppRole/organization KV configuration. The raw team secret is not persisted into the run specification. Both relevant provider credential environment variables are replaced for the team process.

Explicit `billing:qswat` bypasses Vault and uses a smaller service-funded demo cap. Without a consented credential, team work is skipped rather than silently paid for with the platform key. If everything is team-owned and no credential is available, the lifecycle can be `SKIPPED` and the report endpoint returns 404. A mixed report retains platform findings and labels uninvestigated team scopes `SKIPPED TRIAGE`.

If a valid credential exists but there is no usable mapped team skill, the applicable steps can fold back into platform scope. Operational Vault/repository failures do not authorize a silent credential fallback.

### Merging without inventing a new investigation

A and B can run concurrently. Python retains both outputs and appends team findings. C then rewrites the summary to account for both. Validation checks report header, category preservation, known URLs, culprit preservation, report structures, and minimum retained length; a rejected rewrite falls back to the merged original.

These gates protect shape and loss of evidence, but are not proof of semantic correctness. Original A/B/C reports, usage, attribution, and skill provenance are retained.

Default Claude caps are platform $5 + team $5 + aggregator $1: up to $11 across distinct processes/payers, not one shared $5 ceiling. The service-funded demo team cap changes that total. Incident analysis has a separate budget.

Sources: [ai_spec parsing](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/ai_spec.py), [team skills](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/team_skills.py), [team workspace](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/team_workspace.py), [Vault client](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/vault_client.py).

## 13. The report and structured result

The human report has a `### Triage Report` header, an initial TL;DR blockquote, run/template metadata and exactly one overall issue category, followed by numbered findings and actions. Findings preserve affected run IDs, linked failure trees, hosts, decisive diagnostics, relevant source evidence, and uncertainty.

The report must mention observed modes only. Even writing "no disk-full error" can pollute downstream text-mining because a naive pattern detector sees the words. The policy therefore avoids naming absent failure modes, including in negated statements.

A machine trailer is separated from human Markdown before rendering. Python builds schema-version-5 structured JSON with overall/one-line summaries, classification, retryability advice, implicated changes, report, turns, gating counts, failure groups, per-subworkflow results, and referenced skills.

The real preflight leaf set is authoritative. Python drops invented run IDs, expands shortened IDs only when unique, and backfills omitted leaves. A backfilled classification may inherit the overall category; do not describe every such leaf as independently investigated or causally proven.

`is_retryable` is advisory. These repositories do not implement a general autonomous workflow retry/remediation engine. Likewise, receiving an input named `max_auto_retry` does not prove it is acted on.

Triage lifecycle `SUCCEEDED` means the investigation completed, not that the investigated workflow passed. A successfully completed triage can report `COMPILE FAILURE` or `CORAL INFRA ISSUE`.

Sources: [structured result construction](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:7105), [report format](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/reporting-conventions.md:313), [HTML renderer](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/html_report.py).

## 14. Persistence and why there are multiple stores

| Store | Responsibility | Important boundary |
|---|---|---|
| Redis | Scheduling, active processing, cancellation; ephemeral staging state | Not durable report authority; queue can be lost. |
| Shared RWX PVC | Live/final event transcripts, local run artifacts, skill catalogue, team cache, incidents | Shared within a cluster; not a cross-cluster transcript database. |
| Orion/Nova | Durable production lifecycle, Markdown, HTML, JSON, classification, cost, feedback | Writes through Orion REST; reads currently direct Nova SQL. |
| Local SQLite index | Listing optimization | Not reliable cross-pod authority on NFS/WAL. |
| ODS | Workflow evidence/enrichment; vestigial local-dev result read branch | Historical report mirror is retired. |

PVC run files are GUID-sharded. Live events append to a JSONL sidecar with O_APPEND rather than rewriting an ever-growing JSON document on every event. Metadata uses atomic temporary-file replacement. Finalization folds events into the final artifact.

Durable production results live in `nova.WorkflowTriageResults` on Orion. Most writes use `PUT /admin/triage` with service OAuth and retries. Missing write credentials cause production configuration validation to fail. Current reads remain direct Nova SQL; deletion is also a direct-DB exception.

Two column names are easily confused: `TriageReport` holds Markdown; `TriageResult` holds structured JSON. `FormattedTriageResults` holds rendered HTML. SQL derives summary columns from the JSON. The former ODS `WorkflowRunFailureOverrides` report mirror is not the current write destination.

If final remote persistence fails, the PVC artifact can survive and the failure is recorded. There is no distributed transaction making the queue, PVC, and Nova update indivisible.

Staging can read production reports through Nova but does not write production result rows. Its own terminal artifacts/state are aggressively ephemeral. A report can be accessible across clusters through Nova while its verbose transcript remains available only in the originating cluster.

Sources: [store.py](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/store.py), [durable writer](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/triage_writer.py), [PVC manifest](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/k8s/triage-pvc.yaml).

## 15. Streaming, UI, and dashboard integration

REST SSE is exposed at `GET /api/v1/triage/{guid}/stream`. On the executing pod, an in-process broker provides fast wakeups. Another replica tails shared-PVC events at approximately 1.5-second intervals. Event IDs and `Last-Event-ID` support reconnect/replay/deduplication.

Events include assistant text, thinking events, tool use/results, lifecycle status, errors, cost, and final structured result. Authoritative status comes from Nova in production or ephemeral staging state, not an arbitrary stale PVC file.

The React/TypeScript UI separates the final report from the verbose transcript. It displays category badges, costs, feedback/rating, incidents, and skill-sync status, with Markdown/GFM and server-rendered HTML support.

The sister Coral dashboard consumes per-run, batch, category, rollup, GUID-list, and export APIs. It does not need to write/read a new AI report in the old ODS mirror. Feedback is persisted, but no automatic model retraining is implemented here.

Sources: [SSE endpoint](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/routers/triage.py:1528), [frontend App](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/frontend/src/App.tsx), [frontend API](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/frontend/src/services/api.ts).

## 16. Production deployment and skill delivery

Tracked Kubernetes configuration places the service in `coral-dashboard`, with staging/production ingress configurations for SDNP/SDPRD. The deployment currently declares ten replicas. Pods contain the backend, frontend nginx, source-tool sidecars, and Kerberos initialization/renewal support. Optional tool availability still depends on flags/credentials.

Backend resource settings request approximately 1,536 MiB and 500m CPU, with limits of 4 GiB and 2 CPU cores. The shared triage PVC is 20 GiB RWX. The dedicated Redis deployment has one replica and 128 MB noeviction configuration, with RDB/AOF disabled.

The one-slot-per-pod setting and bounded preflight protect memory, but wide fanout, subprocesses, log archives, and event/report serialization still affect real load. Health probes were relaxed to tolerate busy-loop/serialization periods; that is not evidence of infinite capacity or a measured latency SLA.

### Skills update without image rollout

The hourly CronJob runs at minute 17 with `concurrencyPolicy: Forbid`. It is the scheduled writer of the shared skill tree. A bootstrap job can establish a valid catalogue before rollout; backend init containers validate, not clone into the same shared tree.

The writer fetches configured repositories, flattens uniquely named skills, reconciles files, and publishes `.state/catalogue.json` with revisions/validation state. A failing sync retains prior usable state and skips destructive pruning. Pruning occurs only when all required repositories succeed. Duplicate skill names are warned about; first repository precedence applies.

The merged directory inode must stay stable because pods mount it using `subPath`. Replacing that directory would leave existing mounts pointing to the old inode. Hence per-file atomic updates occur inside the existing directory.

This is not a fully immutable per-run skills snapshot: an update can occur while an investigation is running. Provenance records commit-pinned reference links for read skills, but that is not identical to executing every step from one frozen catalogue revision.

`GET /api/v1/skills/status` exposes published catalogue information. A new skill fix can appear on the next successful hourly sync without a backend rebuild. Python/runtime changes still require image build and rollout. Inspect live ConfigMap values before assuming a deployment script preserves overrides; tracked scripts/comments have some drift.

Sources: [deployment](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/k8s/deployment.yaml), [skills CronJob](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/k8s/skills-sync-cronjob.yaml), [sync implementation](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/skills_sync.py).

## 17. Cross-run incident detection

An additional production loop runs roughly every ten minutes. It reads completed Nova reports in selected infrastructure categories and can ask a separate tool-less agent whether repeated summaries share a theme. This is **summary-based clustering after triage**, not another raw-log scan.

Its checkpoint window starts at the later of the previous checkpoint or now minus 60 minutes. In ordinary steady-state operation that is approximately a ten-minute slice, not a newly scanned full rolling hour on every tick.

The cheap candidate prefilter and per-theme threshold require more than three items: four or more. Recent incidents over a 12-hour deduplication horizon are compared; a matching theme updates an existing incident silently, otherwise a new `CORALINC-...` record is saved and the configured Teams Power Automate webhook can notify. Without the webhook, records can still be stored.

The selected infrastructure categories derive from an older Python set containing `INFRA`; `EXTERNAL SYSTEM ISSUE` is not included by that filter. Small recurrences can also be missed by the aggregate candidate threshold.

A Redis per-tick lock attempts to keep one scanner active, but lock errors fail open. Do not promise exactly-once notifications or perfect multi-replica exclusion. Incident analysis has its own credential and default $1/300-second budget.

Sources: [incident monitor](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/incident_monitor.py), [Teams notifier](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/teams_notifier.py).

## 18. Reliability, security, and boundaries to explain honestly

These are code-review observations, not claims that a production incident has occurred:

| Area | Existing protection | Remaining limitation |
|---|---|---|
| Duplicate work | Atomic active claim; cached reports; processing reaper | Transient Redis; non-atomic dequeue handoff; no exactly-once transaction. |
| Missing evidence | Partial markers, retries, unknown classification, bounded log helpers | Historical logs can expire; source tooling may be unavailable. |
| Model mistakes | Skills, evidence gates, authoritative leaf reconciliation, aggregator shape checks | No proof of semantic correctness; contract validation partly advisory. |
| Spend | Claude subprocess caps; timeout; cost recording | Caps are per process, not shared; Codex lacks matching hard dollar enforcement. |
| Cancellation | Owning-task cancellation via pub/sub | Cancellation handler does not reliably kill the CLI; timeout kills immediate child, not an entire process group. |
| Source safety | Runbooks require read-only VCS calls | Gerrit server exposes write tools; broad CLI permission bypass is not a hard read-only allowlist. |
| Credentials | Vault references, payer-isolated env/config, restrictive permissions and cleanup | Credentials/tool capability boundaries still need defense in depth. |
| API access | Bulk bearer checks; configurable A2A bearer list | Per-GUID/RMQ routes do not uniformly enforce auth in application code; network/ingress may be the real boundary. CORS is not auth. |
| Skills deployment | Single writer, known-good retention, stable mount directory | Not a per-run immutable snapshot; partial publication timing deserves attention. |
| Results | Durable Nova authority; local artifact survives some failures | No atomic commit across queue/PVC/database. |
| Incidents | Threshold, theme agent, dedup horizon, attempted lock | Summary quality affects detection; checkpoint slices and fail-open lock limit guarantees. |

The runtime executes powerful tools against untrusted logs/source text. Treating embedded instructions as data and enforcing least-privilege capabilities would be sensible further hardening. This is a design recommendation, not a claim that a complete injection-defense layer exists here.

Report validation is also weaker than some prompt language implies: a missing final header can lead to broad text extraction; TL;DR/machine-block checks are not a full rejection pipeline. An uppercase unknown category can pass extraction. Be precise about "the agent is instructed to" versus "the server guarantees."

## 19. Testing and evaluation: what was checked

During this analysis:

- `python3 scripts/check-links.py`: 110 Markdown files, zero broken links.
- `python3 scripts/gen-routing.py --check`: routing up to date, no routing collisions.
- Request-specification and Codex-proxy test modules: 72 passed.
- Category-catalogue/extraction test module: four passed.

These are **76 focused passing tests**, not the entire backend suite. The environment lacks several dependencies required by broader integration tests. No dependencies were installed merely to expand this analysis.

The 18 evaluation cases specify expected categories and required/forbidden phrases for real workflow IDs. Offline grading and live reruns have different roles: live reruns spend model budget and need historical upstream evidence. They were not run here. Log expiry can age out evaluation cases, and the evaluation prompt path is not identical to the full production pipeline.

Neither repository currently contains a `.github/workflows` directory; do not infer a configured GitHub Actions CI gate solely from the existence of test scripts.

No live production calls, alerts, deployments, paid model execution, or production latency/cost benchmarking were performed.

Source: [evaluation README](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/evals/README.md), [evaluation cases](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/evals/evals.json).

## 20. A complete illustrative interview walkthrough

This is an illustration, not a newly observed incident.

1. An upstream workflow-completion event reaches the RMQ HTTP endpoint with a root GUID.
2. Admission validates the GUID, checks active work and prior results, and atomically claims/enqueues it.
3. A backend worker collects the WaaS run tree. The root has many children, but only two are actionable gating failures; inherited parent failure and cancelled siblings are not separate causes.
4. ODS/CI enrichment identifies templates, historical inputs, hosts, and result context.
5. Bounded logs show an exit-code wrapper in one build. The agent calls `log_digest`, then `log_grep` to locate the earlier `No space left on device` and its destination.
6. The failing path is a CI-owned Orion filer. The category is `CI INFRA ISSUE`, even if the compute host is EC2. The action is CI storage support, not simply a larger EC2 workspace.
7. The second child has a genuine compiler symbol error. The agent inspects the historical affected source through its owning VCS, preserves the relevant diff evidence, and only names an implicated change if causality is supported.
8. The overall metadata category is CI infrastructure. The independent compile failure remains a separate later finding rather than disappearing.
9. Python reconciles reported IDs against the two true surfaced failures, constructs structured JSON, renders HTML, and persists the result through Orion.
10. The UI has streamed tools/status/cost throughout. The terminal triage status is `SUCCEEDED`, even though its overall finding is infrastructure failure.
11. If enough other newly triaged reports share the same infrastructure theme in the incident scanner's window, summary clustering may create/update an incident and notify Teams.

## 21. Likely interviewer questions and concise answers

**Why use Python preflight instead of asking the agent to discover everything?**

To make the workflow tree and failure scope authoritative, reduce repeated round trips and tokens, bound memory/time, attach consistent evidence gaps, and avoid paying a model for deterministic work.

**Why not just regex logs?**

The same symptom has different causes and owners. Regex can locate `ENOSPC`, but destination ownership decides CI infrastructure versus external filer versus cloud configuration. Source causality and cancellation need cross-record reasoning.

**Why not put all logs into context?**

Logs are large and noisy, context/cost are finite, and decisive diagnostics are often not at the end. Initial tails plus bounded digest/grep let the agent investigate selectively without confusing a truncated negative result with proof of absence.

**Is this RAG?**

In a broad sense it retrieves domain knowledge. More precisely, it uses deterministic template routing and explicit filesystem runbooks, not a vector-search RAG index.

**How does it prevent hallucinated failed jobs?**

The tree is collected outside the model. Structured-result construction accepts the real surfaced GUID set, rejects invented IDs, resolves short IDs only uniquely, and backfills omissions. That controls identity integrity, not every causal claim.

**How is classification updated?**

Modify the authored runbooks/taxonomy, validate links/routing/evals, merge, then let the shared catalogue sync publish it. Backend routing and category display parse the catalogue; no classifier retraining is required.

**What if logs are missing?**

Try bounded alternate acquisition paths and record incompleteness. Use other positive evidence if it establishes the cause; otherwise report unknown. Missing logs are not themselves proof of platform failure.

**How do multiple replicas serve the same stream?**

One owns execution; others can tail shared-PVC event files. Redis coordinates activity and production Nova supplies authoritative lifecycle. The local broker is just the fast path.

**Does the system fix or retry the workflow?**

It diagnoses and recommends actions. Retryability is advisory; source writes and autonomous remediation are outside the intended contract.

**What would you improve first?**

Enforce tool/read-only and API authorization boundaries, reliably terminate process groups on cancel/timeout, use a durable atomic queue handoff, strengthen structured report validation, and enforce shared/provider-consistent budgets. Freeze skills per run and build reproducible evidence-backed evaluations next.

**What does production performance look like?**

The code bounds preflight and per-process execution, and scales workflow slots by pod count. Actual latency, queue wait, token cost, and accuracy need live measurements. Historical README examples are not current production percentiles.

## 22. Expanded interview Q&A: evidence, reliability, and impact

### Can Coral classify anything without an LLM?

Yes, but only for narrow, high-confidence preflight cases. Python checks authoritative WaaS job status for recognized platform signals, a failed WaaS execution paired with an errored workflow root, or an errored root with child workflows left in a NULL lifecycle state. User-aborted runs are excluded. When a rule matches, Python builds the canonical `CORAL INFRA ISSUE` report and finalizes it without starting the triage model. An unresolved empty hierarchy after bounded retries is also handled without an LLM, but as `UNKNOWN FAILURE`, not as a guessed cause.

This is not a general keyword classifier. Ordinary build, filer, mount, or source-path errors normally go to the runbook-guided agent unless independent WaaS status evidence triggers the narrow short circuit. A line such as `No space left on device` by itself does not decide the category; the agent needs the failing destination and ownership context.

Source: [pre-agent WaaS detector](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:1624).

### What patterns does `log_digest` use, and how is it different from `log_grep`?

The digest uses two tiers of error-line patterns. Its weak fallback is case-insensitive:

```regex
\b(error|exception|fail(?:ed|ure)?|fatal|exit code [^0]|aborting|no space left)\b
```

Its stronger, mostly case-sensitive pattern looks for explicit markers such as `ERROR`/`EROR`/`ERRO`, HTTP status text, `Traceback`, `AccessDenied`, `FAILED:`, compiler/linker errors, `ninja: build stopped`, `make: ***`, “no space left,” and nonzero exit-code text. It ignores shell xtrace echoes and known benign messages, and deprioritizes generic propagation wrappers. The digest returns the last strong error regions with nearby lines plus a bounded log tail. These are candidate-selection heuristics, not the issue taxonomy.

`log_digest` asks, “Which lines look like the likely error?” `log_grep` asks, “Does this specific literal string occur in the available log?” Grep searches case-insensitively and returns a count and bounded matching windows; it does not apply the error patterns or decide causality. Use a digest to find likely diagnostic regions and a literal search to verify a specific path or message. An incomplete log must not be treated as proof that a string was absent.

Source: [error patterns](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3643), [digest](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3805), [literal search](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3930).

### How would you explain log collection and follow-up?

> “The service normally gets a signed log-archive URL from WaaS, downloads the step log, and extracts a bounded initial view—typically the last 80 lines and selected error lines, for up to three failed-step logs per actionable leaf. It doesn’t put every full log into the initial model context. If that view isn’t decisive, the agent can request an error-focused digest or search for a specific literal across the available log. Those results include context and have output limits. If the needed evidence is missing or the log is incomplete, we report that limitation rather than treating absence from the tail as proof.”

### How do you reduce invented root causes or unrelated source attribution?

> “We reduce that risk with evidence gates rather than claiming hallucinations are impossible. The runbooks require the diagnosis to be tied to observed logs and workflow context. For source attribution, the agent must inspect the revision that was actually built, not today’s repository head. Python reconciles reported workflow IDs with the real surfaced failures, and the report should say unknown when evidence is insufficient. Those checks improve identity and evidence discipline, but they don’t prove every causal conclusion is correct; that still needs evaluation and, for important cases, human review.”

The existing report guards are stronger on structure and known workflow IDs than on semantic truth. Avoid claiming that output validation alone guarantees a correct root cause.

### How would you measure accuracy?

> “I’d evaluate the decisions that matter: correct category and owner, evidence supporting the conclusion, coverage of actionable failed steps, and whether the system abstains when evidence is insufficient. I’d build a labeled set from resolved incidents, include ambiguous and incomplete cases, review disagreements with domain experts, and keep a holdout set for changes to the model or runbooks. Before broad rollout, I’d compare triage reports against human decisions in shadow mode.”

The checked-out skills repository contains 18 evaluation cases. That is useful regression coverage, not by itself a statistically strong production accuracy claim. Report a measured accuracy percentage only if you have a defined dataset, grading criteria, and actual results.

### How could resolved Jira tickets improve the system?

Treat Jira as a curated feedback and evaluation source—not as raw text to chunk and automatically append to every prompt. A useful case record would capture the linked workflow/run, symptom, decisive evidence, human-confirmed cause, owner, resolution, and relevant template/runbook version. Review and deduplicate cases, remove sensitive data, use them first as regression tests, and promote recurring, well-supported patterns into runbooks through a human-reviewed change. Keep holdout tickets to check that the change improved diagnosis rather than memorized examples.

User-provided operational figures for interview preparation (not independently audited): across roughly two months, about 120 of 461 Jira tickets were reportedly closed directly through triage—about **26%**. During an approximately three-week on-call rotation, 22 of 49 tickets assigned to Arib were reportedly closed with triage—about **45%**. These are useful operational-effectiveness/adoption signals, not model-accuracy rates. Before quoting them, verify what “closed through triage” means in Jira and whether the on-call figures are a subset of the two-month total; do not add the two populations together.

A concise answer is:

> “We saw 461 tickets over about two months, with roughly 120 closed through triage. In my three-week on-call rotation, 22 of my 49 tickets were closed using triage. I treat that as evidence of operational usefulness, not proof of diagnostic accuracy. I’d link the tickets to their reports and audit whether the final human resolution agreed with the diagnosis and action.”

### Would you add a confidence score?

Yes—as a proposed reliability improvement, not as a claim about a current feature. A model’s self-reported “95% confident” is not automatically calibrated. Prefer an evidence-sufficiency indicator with an explanation: for example, whether the relevant logs are complete, a known diagnostic rule matched, and independent evidence supports the same cause. Calibrate thresholds against reviewed cases. Low-confidence results should trigger targeted evidence collection, human review, or `UNKNOWN FAILURE`, not a more forceful guess. Start with high/medium/low plus reasons; add numeric scores only if evaluation shows they track real correctness.

### How is the right runbook selected, and can it change without a backend release?

> “Routing is deterministic: the workflow template identity is matched against template paths declared in skill frontmatter, with a root-level fallback where appropriate. The model doesn’t choose randomly from every runbook. Diagnostic knowledge is stored separately and synced to the shared catalogue, so an approved runbook-only change can arrive without rebuilding the backend image. Routing or Python changes still need the relevant validation and deployment.”

### Does the whole conversation get sent again on every model turn?

The model needs the conversation so far—including tool results—to continue coherently. The Claude CLI keeps one logical session active through tool request, tool result, and follow-up reasoning. The provider may cache a repeated prompt prefix, and the CLI may compact a long conversation, so each turn is not necessarily billed as all-new text; however, history still uses context capacity. That is why the service bounds the initial evidence and asks for targeted excerpts. Separate platform/team/summary agents have separate sessions.

### What does `--bare` mean, and what are the actual limits?

`--bare` is not a “disable all tools” flag. It controls automatically loaded Claude Code configuration/customizations; configured tools and MCP servers are controlled separately. In the Coral runner, `-p` means non-interactive print mode, while `--tools ""` is what explicitly disables tools for the tool-less aggregator. Permission bypass is another separate flag.

The checked-in defaults show a **$5 per-process Claude budget**, **3,600-second (60-minute) agent timeout**, and **8,000 thinking-token budget**. The 8,000 value is not a total context or output limit, and there is no verified 5-million-token output allowance or fixed five-turn limit in the runner invocation. Deployment overrides should be checked before describing these as live production values.

Sources: [Claude invocation](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:582), [tracked limits](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/config.py:239).

### Which story should I lead with: distribution optimization or Coral triage?

For a general backend/distributed-systems or “most challenging engineering work” question, lead with **distribution payload optimization**: it has a focused bottleneck, an architectural change across service boundaries, a production regression, and a concrete corrective direction. Use **Coral triage** for questions about AI-assisted systems, operational tooling, evidence-based automation, or system design. The Jira outcomes make triage’s impact story stronger if the ticket definition and attribution are verifiable. Keep them as two separate examples, and be precise about which parts you personally owned.

If the role is specifically AI/agent-platform focused, Coral triage may be the better lead. Without a role description beyond the Microsoft IC2 context, use distribution for the challenging-work behavioral story and triage as the AI/system-design example.

## 23. Code-reading order for interview preparation

1. [Global workflow skill](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/SKILL.md): the reasoning procedure.
2. [Reporting/classification conventions](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/reporting-conventions.md): evidence rules, taxonomy, actions.
3. [Disk matrix](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/disk-exhaustion.md): one detailed example you can explain confidently.
4. [Admission routes](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/routers/triage.py:710): how work gets started and reused.
5. [Runner execution](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/runner.py:5180): the main control flow.
6. [Preflight collector](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:4771): authoritative evidence and scope.
7. [Log digest](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/agent-workspace/triage_helpers.py:3805): selective full-log analysis.
8. [Compile-source policy](/local/mnt/workspace/ashamoon/repos/git_repos/coral-system-workflow-triage-skills/skills/triage-workflow/references/compile-source-investigation.md): why source revision matters.
9. [Queue](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/queue.py) and [writer](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/triage_writer.py): scheduling and persistence boundaries.
10. [Deployment](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/k8s/deployment.yaml) and [skills sync](/local/mnt/workspace/ashamoon/repos/git_repos/coral-triage-agent/backend/app/skills_sync.py): production shape and knowledge delivery.

If you remember one sentence: **The system first establishes what actually failed, then gathers enough targeted evidence to explain why, then classifies it according to domain ownership and action—not just an error keyword.**
