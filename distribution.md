# Distribution payload optimization — interview preparation

Prepared December 10, 2026. Based on repository code/history, saved logs, and the supplied team-chat account. Local branches do not establish deployed versions.

## How to use this story

Use this for technical problem-solving, simplifying a design, cross-team collaboration, and a lesson from a regression. Start with the two-minute answer; explain internal names and infrastructure only when asked.

The behavioral guide recommends STAR, emphasizes your actions, and says: “If you don't know the answer to a question, it's better to admit it than to make something up.” See [the guide](awesome-behavioral-interviews/README.md).

Strengthen explanations and structure, but do not invent measurements, stakeholder conversations, implemented safeguards, or production outcomes. Proposed improvements below are explicitly distinguished from past work.

## Two-minute answer

“At Qualcomm, I worked on Coral, our internal CI/CD platform. Its backend, Orion, submits workflows to WaaS, which handles infrastructure and execution. Some teams with large software-image configurations were encountering failures because the distribution inputs became too large.

“Before submission, Orion fetched CopySpecs—rules describing which build outputs to distribute—and embedded resolved selection patterns in the workflow inputs. For on-prem distribution, this included expanding prefixes against regexes. These instructions were then carried through job setup, although they were only needed when the distribution step ran.

“My responsibility was to change this contract while preserving artifact selection and supporting both cloud and on-prem workflows. I identified that the expanded selections could be reconstructed from a small set of inputs: the software image, format names, an optional lookup identifier, custom paths, and exclusions. I changed Orion to send those compact inputs and updated the workflow templates so distribution resolved the selections during execution.

“I worked with the WaaS team on the storage integration. The existing archive primitive required resolved artifact definitions, so it could not directly consume the new identifier-based contract. We moved the cloud invocation to Storage CLI and preserved the archive-to-download handoff. Validation covered cloud and on-prem scenarios, formats, custom paths, and exclusions.

“The resulting submission no longer contained the large CRM-derived selection lists. A later production rollout exposed a second issue: the intermediate cloud path passed expanded filters through command-line arguments. The team corrected that using an artifact JSON file. The lesson I took away was to review every boundary carrying large data, including the interfaces inside the execution stage.”

This result deliberately avoids claiming that every large configuration was permanently fixed or that the corrective file solution was deployed to production by December 10.

## Thirty-second answer

“I redesigned artifact distribution in our CI/CD platform. The backend was embedding large resolved CopySpec selections in workflow submissions. I replaced those lists with compact identifiers and moved distribution resolution into execution, coordinating changes across the backend, templates, and storage integration. This removed selection-list growth from the submission contract. A later runtime argument-size regression led to a file-based handoff, reinforcing the need to trace large data through the whole system.”

## Technical expansion when asked

### What was the original flow?

1. Orion obtained software-image metadata and CopySpec content from CRM.
2. On-prem generation expanded each format’s prefixes against its regexes, unioned custom paths, and generated a specification per download site.
3. The on-prem JSON was base64-encoded into a hidden workflow input. The cloud archive specification was a dictionary containing nested artifact regexes; it was not the same base64 input.
4. Orion submitted the workflow to WaaS.
5. Before launching the Jenkins pipeline, WaaS constructed execution files and sent their names and contents to the job-payload storage APIs. In cloud these were copied to red/yellow EFS; on-prem jobs also use site filers. Files include the dynamic pipeline, setup scripts, per-task environment and payload files, and realized files. Execution hosts subsequently consumed them.
6. Distribution selected workspace files. On-prem used direct filer copying; cloud archived and uploaded to S3 before a download step transferred artifacts to the filer.

The old cloud primitive itself used `baas storage artifact --file payload.json`. It bypassed huge execution arguments, but the file contents still crossed earlier job-setup APIs.

### Why not write all job files directly into a task workspace?

For the platform's general execution payload, the dispatcher copies files before it launches the Jenkins pipeline. At that point the eventual build/task workspace may not exist or be ready. In particular, Jenkins first reads `dynamic-pipeline.json` to learn the task graph and compute requirements. It then requests resources; each task's Jenkins agent/workspace is allocated later, and the runner copies that task's files from job storage into its workspace. The job-payload store provides a stable, job-scoped location across these stages. A task command reads its `payload.json` from a configured job-payload path such as `/wfworkspace/jobs/{jobId}/{taskName}/payload.json`.

Could Jenkins have started first and fetched the file afterward? In principle, yes—but the current Jenkins pipeline needs the staged task graph to know what to run and which resources to request. Starting a bootstrap pipeline that fetches its own definition would be a different architecture, with a bootstrap contract, access/retry behavior, and a place to fetch the definition before task provisioning.

This does not mean every later file has to live on EFS. Once the build workspace exists, generating a large archive-spec file locally and passing its filename to Storage CLI is a good solution to a runtime argument-size problem. The later cloud artifact-file design uses that pattern. Distinguish the **pre-execution job payload** from the **runtime artifact specification**.

The current WaaS architecture notes describe job payloads being copied to red EFS, yellow EFS, and an on-prem NFS location, then cleaned up after completion. Explain this as the observed architecture, not a claim that each individual job always needs every copy in every deployment.

### What was the architectural problem?

The launch contract carried derived selections whose size depended on CopySpec content. The backend did not need those selections to express the distribution request. It needed the identity and selection parameters from which execution could reconstruct them.

For format f with P_f prefixes and R_f regexes, old on-prem expansion generated up to P_f × R_f patterns, or R_f patterns when prefixes were absent. Deduplication used sets. String lengths, workflow configurations, and site duplication also affected payload size.

The compact contract removes dependence on resolved pattern count. It is not universally constant-size: user-supplied paths, exclusions, identifiers, formats, and sites can still grow.

### What was the migration?

The design evolved rather than landing as one change:

| Stage | Resolution | Handoff |
|---|---|---|
| Original | Orion during input generation | Resolved selections in workflow inputs |
| Initial migration | Storage CLI during execution | Software-image/format flags |
| Intermediate | Coral resolver during execution | Expanded filters through Context and argv |
| Corrective cloud path | Coral resolver during execution | Expanded selections in artifact JSON |

The Coral resolver preserved per-format prefix expansion and unioned custom paths. Storage’s native multi-format/flatten behavior had selection and layout differences that required attention.

### Why move away from the archive primitive?

The primitive accepted nested resolved artifact definitions, not the software-image/format lookup contract. Storage CLI copy/zip supported runtime lookup. Changing the invocation enabled the compact launch contract.

Do not describe the primitive as obsolete or incapable of handling file input. It already used a file-based storage command. The final cloud fix reused the storage artifact file interface while moving selection construction to execution.

### What happened at the EFS/Lambda boundary?

Verified: WaaS sends execution-file contents through ArtifactV2 APIs to write them into EFS. Documentation describes Lambda-backed artifact services.

Not yet verified: the exact affected endpoint’s deployed Lambda backing, invocation mode, request size, and original error.

Safe phrasing: “The large selections propagated through the job-setup payload-writing path. We removed those selections from the submitted contract.”

If deployment evidence confirms the synchronous Lambda failure, use: “The filesystem-writing service was backed by a synchronous Lambda invocation, and the serialized request exceeded its payload limit.” This is a Lambda invocation limit, not an EFS storage limit. Do not use this stronger sentence without that evidence.

### What changed in the diagram?

See [before/after diagram](distribution-payload-before-after.svg).

- Keep Orion → WaaS → ArtifactV2 writing API → EFS job files → execution host.
- Put the payload-size problem on a request arrow, not on EFS capacity.
- The code shows WaaS calling the writing API, not the workspace calling Lambda.
- Separate an execution host/workspace from EFS job-configuration storage; do not imply every build workspace is an EFS directory.
- In the new flow, EFS and job setup can still exist. Expanded selections no longer need to pass through them.
- Add runtime resolution → CRM and local artifact JSON → Storage CLI to the new execution stage.
- Draw root/child workflow dependencies separately only if asked. Multiple child workflows are not necessary to explain this failure, and the inspected evidence does not establish one universally shared filter file for all children.

## Separate sixty-second regression answer

“The migration solved the submission contract problem, but the intermediate cloud implementation introduced a different bottleneck. It resolved filters during execution, stored the whole collection using a context command, and later passed thousands of filters into the storage command. Moving the data to execution was necessary, but that did not make the command-line interface suitable for megabytes of data.

“The team’s investigation identified Linux argument-size failures. One saved failing command contains approximately 4.2 MB of filter text. Passing the collection as one quoted argument can hit the per-string limit; passing thousands of separate filters can hit the aggregate argument limit. The corrective cloud implementation generated an artifact JSON file and invoked Storage CLI with its filename. I would now validate both output correctness and the largest data handoff at every stage before broad rollout.”

Do not claim sole ownership of the final fix. The file-based corrective work is attributed to Anshul Lahoti in local Git history. Your compact backend contract and runtime migration are attributable to ashamoon/Arib Shamoon.

## Questions and defensible answer anchors

### Architecture and decision-making

1. **What exactly did you optimize?** The representation and timing of distribution selection data. Artifact contents and total transfer size were separate concerns.
2. **What is a CopySpec?** Rules for selecting outputs from a build workspace, including regexes and prefixes, resolved for a software image and format.
3. **Why were there so many patterns?** Prefix × regex expansion per format, plus multiple formats and repeated site/configuration specifications. Explain with two prefixes and two regexes.
4. **Why not increase the limit?** The safer architectural change was to remove derived selections from launch. If discussing Lambda, its request payload limit is non-adjustable; the exact affected boundary still needs evidence.
5. **Why not compress?** Compression can reduce bytes but still transports derived selections and requires compatible decoding. It can be a tactical option, but runtime resolution better matched when the information was needed. Do not claim compression was experimentally evaluated.
6. **Why not put the spec in S3 and send a URL?** That is a valid alternative for a large immutable snapshot. It adds storage, access, lifecycle, and consistency considerations. Runtime resolution reused existing lookup capability. Do not claim you benchmarked both approaches.
7. **Did you just move the same work?** Yes, necessary resolution still occurs. The benefit is removing expanded results from launch transport. Total runtime CPU work was not eliminated.
8. **Why a CLI?** Execution workflows already integrated with Storage CLI. It provided copy/archive and lookup capability. Coral Utilities handled cases requiring the existing selection behavior.
9. **Why different cloud and on-prem flows?** They used different transfer paths: direct filer copy versus archive/S3/download. The common goal was consistent downstream selection and layout.

### Correctness and behavior

10. **What happens with multiple formats?** Union per-format expanded selections and custom paths. Direct Storage flatten behavior required parity checks because independent merging of prefixes/regexes can introduce cross-format combinations.
11. **Does flatten discard directory structure?** No. It removes the extra format-level destination directory, while retaining relative paths within the selected workspace.
12. **What happens without formats?** Custom-path-only handling remains. The later empty-selection path uses `(?!)` to match nothing, avoiding an accidental whole-workspace archive.
13. **What about missing formats?** The resolver warns and skips missing/empty format content; CRM API errors fail the resolution. Do not claim strict all-format rejection.
14. **What about exclusions?** Preserve explicit exclusions and CRM red paths. Prefix expansion and exclusion semantics are separate concerns; security-relevant red paths cannot simply be discarded.
15. **Can the CopySpec change between launch and execution?** Yes, mutable lookup can change the selected rules. Pinning a repository revision or persisting a snapshot would make retries reproducible. That is a proposed improvement, not a verified implemented feature.
16. **Did you remove all CRM calls from Orion?** No. The inspected current code still performs a legacy prefetch. Distribution no longer serializes its resolved selections; eliminating the unused prefetch is a separate cleanup.
17. **What did the archive primitive provide that migration might lose?** Artifact records/status, expiry behavior, and UI integration may depend on the managed primitive. Those need an explicit compatibility review; do not claim all lifecycle behavior was preserved without evidence.

### Testing and reliability

18. **How did you test parity?** Compare selected relative file sets and downstream paths across cloud/on-prem, prefixes, formats, custom paths, exclusions, and empty selections. Historical notes document scenario tests; do not invent exhaustive matrix results.
19. **Why did the large regression escape testing?** Functional scenario success did not establish behavior for a multi-megabyte filter collection. The old cloud primitive and new cloud resolver also had different selection representations.
20. **Was 128 KiB the only limit?** No. A single-string limit affects the quoted Context argument; an aggregate argv/environment limit affects thousands of storage arguments. The saved zip failure does not by itself prove a single oversized argument.
21. **Why does a file solve it?** Expanded data is read from file contents; the process receives a small filename argument. Files do not remove earlier API limits if the same huge contents are still sent through those APIs.
22. **How would you make retries safe?** Proposed improvements: pin the CopySpec revision, use job-scoped file/object paths, publish S3 locations only after upload succeeds, and make repeated execution idempotent. Do not say all these were implemented.
23. **How would you roll this out now?** Proposed plan: compatible template/Utilities/CLI versions first, selection parity checks, one representative large workflow, canary promotion, metrics, and rollback. Describe actual past rollout only from confirmed records.
24. **Which metrics matter?** Serialized submission bytes, generated pattern count/bytes, payload-writing failures, resolver failures/latency, archive/download success, and selected-file parity. These are recommended metrics, not claimed existing dashboards.
25. **Why not put the task payload directly into the workspace?** The dispatcher stages the task graph before Jenkins starts. Jenkins reads it to determine tasks and resource requirements; task agents/workspaces are created later, and then their files are copied from job storage. After a workspace exists, local artifact JSON is appropriate; the corrective archive path uses that distinction.

### Behavioral ownership

26. **What did you personally do?** Identified and implemented compact Orion distribution inputs, changed execution templates/runtime resolution, and worked through integration compatibility. Cite concrete changes rather than claiming the whole platform.
27. **Where did you collaborate?** Storage CLI capabilities/version availability, the primitive contract, cloud archive behavior, and archive/download integration. The chat contains those cross-team discussions; do not invent a disagreement or stakeholder quote.
28. **What would you do differently?** Include a realistic largest-CopySpec case earlier, review every transport boundary, and treat backend/template/Utilities/CLI compatibility as one migration.
29. **What was the business result?** The change targeted teams whose large configurations were failing and removed expanded selections from submission. Claim particular customers unblocked or a failure-rate reduction only with run/incident evidence.
30. **Is it fully deployed?** The supplied account says the corrective file changes were being promoted toward UAT as of December 10, 2026. Local cached refs do not establish a completed production rollout.

## Measurement and claim ledger

| Claim | Evidence/status | Safe use |
|---|---|---|
| Compact backend contract implemented | Source and Arib’s commits | State confidently |
| Old on-prem expansion is prefix × regex | Historical generator/tests | State confidently |
| Original cloud generator performed the identical expansion | Contradicted by inspected historical code | Do not say |
| On-prem hidden JSON is base64 | Hidden input generator | State confidently |
| Every distribution payload was base64 | False; archive was a dict | Do not say |
| Original launch failure was exactly synchronous Lambda 6 MB | Deployment/error not yet available | Conditional only |
| EFS has a 6 MB storage limit | Incorrect | Do not say |
| Saved failing zip command has about 4.2 MB of filter text | archive.logs line 2928 | State with runtime qualifier |
| Original full dispatch payload measured 4 MB | Not independently established | Do not equate with runtime measurement |
| Entire workflow request became a few bytes | Incorrect | Say compact identifier fields replaced expanded lists |
| All launch-time CRM calls removed | Contradicted by current generator | Do not say |
| File handoff handles large selections | Source and historical synthetic transport test | Distinguish mocks from real upload |
| Final file fix was solely your implementation | Git attributes corrective work to Anshul | Separate your work and team work |

Measured locally from the saved zip log: command text 4,213,187 bytes; filter substring 4,212,357 bytes; approximately 36,527 whitespace-separated tokens. These are measurements of logged text, not an exact captured argv array or original dispatch request.

## Evidence to revisit before the interview

- `Orion.Service/app/services/workflow_inputs/distribution_spec.py`: compact archive/on-prem contract.
- `Orion.Service/app/services/workflow_inputs/workflow_hidden_inputs_generator.py`: on-prem base64 serialization.
- `Orion.Service/app/services/workflow_inputs/workflow_inputs_generator.py`: surviving CRM prefetch and red exclusions.
- `waas/stormchaser-microservices/src/Messaging/Qswat.MqMessage.Consumer.JobQueued/Services/JobMqMessageConsumerService.cs`: execution-file contents sent to EFS APIs.
- `waas/stormchaser-microservices/src/Workflow/Qswat.Workflow.Infrastructure/ReadModels/Dao/WorkflowDao.cs`: old archive payload file.
- `git_repos/coral-workflow-templates/common/cloud-distribution.yaml`: intermediate resolver/Context/argv path.
- Template commit `d141ae9d`: later feature path generates artifact files and calls `storage artifact --file`.
- Utilities staging `archive-inputs-cli.py`: file generator and shared resolver.
- `archive.logs:2928–2930`: saved argument-size failure.
- `plans/copySpecFormat.md`: historical scenarios and superseded designs; not all entries describe deployed behavior.

## Safer resume wording

“Redesigned workflow artifact distribution by replacing backend-expanded CopySpec selections with compact identifiers resolved during execution, reducing submission payload growth and addressing large-spec launch failures.”

Add exact before/after sizes and eliminated failure classes only after verifying the original serialized request and incident evidence.

## Questions we clarified in preparation

Use these responses to handle foundational questions and challenges to the design. Keep the distinction between confirmed architecture and the still-unverified original Lambda failure.

### Why base64 if it makes the content larger?

Base64 converts arbitrary bytes into predictable text characters, which can be easier to embed in workflow inputs and transport through text-oriented interfaces. It is not compression or encryption. It increases encoded size by about one-third (three input bytes become four encoded characters), so it compounds a payload-size problem. The inspected Orion code base64-encodes the on-prem hidden JSON; it does not base64-encode every distribution field—the archive spec is a dictionary. We have code evidence for the encoding, but no decision record proving the original motivation. Say “it appears to have been used for safe text transport” rather than presenting the reason as confirmed.

### What is EFS, and what is the file-writing API?

EFS is a shared AWS filesystem. The “EFS-writing API” is WaaS’s application endpoint for writing job files into EFS; it is not itself an AWS service/API name. The queued-job consumer fetches the job execution payload, sends file names and contents to the ArtifactV2 APIs, and only then starts the Jenkins pipeline. WaaS architecture docs describe payload copies to cloud EFS locations and site filers for on-prem execution.

The file stored there is generally job configuration: `dynamic-pipeline.json`, bootstrap/setup scripts, per-task `payload.json` and `.env`, container configuration, and realized files. The Jenkins job pipeline consumes `dynamic-pipeline.json` to obtain the graph. It then requests resources; task agents/workspaces are created later. A task runner copies that task’s files into its workspace, where the primary container runs a command such as `baas storage artifact --file .../payload.json`. That Storage CLI command consumes the archive specification and selects the build artifacts. EFS stores the job instructions; it is not where the selected build artifacts are stored.

### What is Lambda, and what does invocation payload limit mean?

AWS Lambda runs a function in response to a request/event without the service team managing its host machines. An invocation is one execution of that function. Its invocation payload limit constrains the request or response body passed to Lambda; it is not an EFS file-size/storage quota.

AWS currently documents a 6 MB request and response limit for synchronous Lambda invocations and a 1 MB event limit for asynchronous invocations. Synchronous calls wait for the function result; asynchronous calls queue the event and return an acknowledgement before the function finishes. Increasing memory or timeout does not increase the invocation payload quota. Some AWS quotas can be raised; hard service limits cannot. For this story, however, we have not verified the affected ArtifactV2 endpoint’s deployed Lambda integration, invocation mode, or original error. State the limit as a suspected explanation only until deployment or incident evidence confirms it.

### Why use EFS instead of putting every file in the build workspace?

The dispatch sequence stages the job definition before Jenkins starts. In particular, Jenkins needs `dynamic-pipeline.json` to know the task graph and compute requirements. A task’s execution workspace is prepared later, after Jenkins has read that graph and requested an agent/resource. WaaS then copies task files from job storage into that workspace. In the current architecture, “put the file directly into the workspace” is too late for files required to describe and start the job.

This is not a claim that EFS is the only possible architecture. A small fixed bootstrap pipeline could start first, fetch the full definition from an API or object store, and then create task workspaces. That would require a new bootstrap contract, credentials/access, failure and retry behavior, and another staging path. The existing job-payload store already handled pre-execution files for cloud and on-prem runners.

Keep two files/stages distinct: the **pre-execution job payload** is staged for Jenkins; the **runtime artifact specification** can be generated locally once the build workspace exists. The later cloud fix writes that artifact JSON in the workspace and invokes Storage CLI with the file path.

### Could Jenkins start first and receive the file afterward?

Technically yes, if “start Jenkins” means starting a new bootstrap job that does not need the task graph. In the inspected WaaS flow, the dispatcher writes job files before calling `StartJobPipeline`, and the Jenkins pipeline reads `dynamic-pipeline.json` to learn what work to run. Starting the existing pipeline without that file would remove an input the current pipeline expects. A bootstrap pipeline that fetches the graph is possible, but it is a design change rather than simply reordering two existing calls.

### Why not split the payload into chunks?

Chunking can get around a per-request limit if every chunk is below it, so it is a technically valid option. It does not reduce the total bytes. The receiver needs chunk identifiers, ordering/count metadata, integrity checks, retries, duplicate handling, cleanup of incomplete uploads, and a rule for publishing the assembled file only when all chunks arrive. Parallel uploads can reduce latency, but introduce coordination; sequential uploads add round trips. Correct chunking need not lose data, but the receiver must detect missing/corrupt chunks and retry safely. Compact identifiers plus runtime resolution avoided shipping the large derived collection at all.

### Interview-ready answer to the workspace/EFS challenge

“Yes—a running task container can read a file from its workspace, and our later archive path does exactly that for the large artifact spec. The general WaaS job payload is a different stage: the dispatcher places the task graph and startup/task files in shared job storage before launching Jenkins. Jenkins reads the graph to decide what resources and workspaces to create, then task files are copied into the workspace. We kept that existing pre-execution contract, made the CopySpec inputs compact, and generated the large runtime artifact file only after the workspace existed. A bootstrap-first design or chunked upload was possible, but each would add a new protocol and failure handling.”

If challenged further, acknowledge the tradeoff: the existing EFS route still stages some payload data, and only the expanded selection list was removed from that launch-time data. Do not claim the overall WaaS payload became empty or that EFS was the only viable choice.



**Situation:** One of the most challenging projects I worked on was fixing distribution failures for workflows with very large CopySpecs. Orion expanded the CopySpec formats into detailed file-selection patterns before submitting a workflow. Those patterns were then carried through the workflow infrastructure, making the launch payload very large and causing some jobs to fail before distribution even began.

**Task:** I worked on changing the design so we could keep the workflow request small while still selecting the correct files for both cloud and on-prem distribution. The tricky part was that the selection logic crossed several components, and the existing archive primitive didn’t accept the compact software-image and format inputs we wanted to use.

**Action:** I traced how the CopySpec data moved from Orion through the workflow templates to the distribution step. I helped change the contract so Orion passed compact inputs—such as the software image, format names, and custom paths—instead of sending the fully expanded patterns. We moved resolution closer to the point where the files were actually needed and used the Storage CLI for that runtime work. I also worked through integration issues between Orion and the templates, including mismatched artifact fields and context keys, and validated the flow with multiple formats, custom paths, and exclusions across cloud and on-prem scenarios.

**Result:** The change removed the large expanded CopySpec list from the workflow launch request, and the exercised cloud and on-prem scenarios passed. Later, production exposed a separate limit: the runtime-expanded filters could themselves become too large when passed as command-line arguments. That was a different bottleneck from the original launch-payload problem. The team addressed it with a file-based approach. The experience taught me to follow large data through every boundary—not just the initial API request—and to distinguish a fix that moves a bottleneck from one that removes it.
