# Migration Logs and Persona Overrides: A Thesis

## Thesis

**Migration history should be the verifiable memory of how an agent's behavior changes: every meaningful persona, prompt, routing, or model change should produce an append-only, machine-readable receipt that records the effective behavior contract and execution target without turning private conversations into an uncontrolled training corpus.**

The log is not just a diary of files changed. In a system where persona prompts and model overrides jointly shape agent behavior, the receipt should let an operator answer: *what changed, who authorized it, which persona and policy were active, which model actually ran, what was verified, and whether the change should become future training evidence?*

## Current shape in the repository

There are related but distinct history mechanisms:

- `backend/core/migration_log.py` writes a local `.gauntlet/migration.log.md` as an append-only, timestamped and signer-labeled workspace log. It records session starts, tool failures/milestones, audits, and manual Problem/Fix/Why/Next-step entries. It is code-driven, but its file append is not itself a cryptographic signature or hash chain.
- `backend/core/chronicle.py` describes a newer Mongo-backed project chronicle as source of truth, with a hash-linked entry representation and atomic Markdown mirrors for project and session histories. `memory/.gauntlet/chronicle.md` is an example of that rendered mirror. The legacy migration log and the Chronicle therefore should not be treated as interchangeable stores.
- Repository-level `MIGRATION_LOG.md` and `MIGRATIONLOG.md` also exist. These chronologies describe substrate/project evolution, distinct from a user's workspace history.
- The E1 charter calls for signed, append-only migration receipts and links them to the golden training corpus. The actual Chronicle code records signer and hashes, but a signer label is not a cryptographic identity proof. Claims of signature, tamper evidence, and source-of-truth status should be stated precisely per mechanism.

The persona/model side is separate today. `backend/core/persona.py` and `backend/core/agent_prompt.py` define runtime behavior contracts; `backend/llm_chain.py` resolves task/provider/model execution and applies a configured `preferred_model`; and `backend/routes/settings.py` lets a user change or clear that preference. The routes and chain provide the effective configuration, but the history entries shown above do not define a standard receipt linking a persona revision and override decision to the exact model execution and evaluation outcome.

## How the log should meet persona and model policy

Treat a behavior-affecting change as a **policy event**, not merely a file edit. A single event should link three layers:

1. **Behavior contract:** persona identity, base-prompt revision, task-prompt revision, guardrail revision, and any behavior-policy decision. Record stable version identifiers or content digests rather than copying full prompts into logs.
2. **Execution policy:** requested task, provider/model defaults, user override state, Private Mode state, authorization context, and the effective provider/model actually selected after filtering and failover. Distinguish requested from effective values.
3. **Evidence and outcome:** changed files/revisions, tests and evaluation IDs/results, tool or deployment receipts, signer/actor, timestamp, and a concise reason/next step. Link, do not duplicate, the source evidence.

This supports a causal trail: a persona or override change can be traced to runs and measured outcomes, while a migration entry remains useful even if the underlying chat transcript is private or unavailable.

## Improvements to pursue

### 1. Declare one canonical history authority per scope

Document which store is authoritative for substrate changes, project/workspace changes, and session/tool events. Define whether the legacy migration log is retained as a compatibility export, superseded by Chronicle, or still independently required. Give each stream a stable project/session identity and cross-link related records. Add a reconciliation check that detects a missing/out-of-date disk mirror without treating the mirror as a second source of truth.

### 2. Add a versioned behavior-change receipt schema

For persona, task-prompt, guardrail, provider/model preference, local model, and training changes, record structured fields such as `change_id`, `change_kind`, `actor`, `project_id`, `session_id`, `persona_id`, `persona_revision`, `task`, `prompt_digest`, `guardrail_revision`, `requested_provider`, `requested_model`, `effective_provider`, `effective_model`, `override_source`, `private_mode`, `code_revision`, `dataset_or_eval_id`, and `outcome`. Keep schema versions explicit. Use a digest/reference for prompt contents and never put API keys, raw secrets, or private user messages in the receipt.

Not every event needs every field: use typed event kinds and explicit null/omitted semantics, not an ambiguous bag of JSON. Preserve enough metadata to reproduce policy selection without logging sensitive payloads.

### 3. Make integrity and attribution claims verifiable

Keep writes deterministic and outside the LLM's authority. For hash-chained entries, verify the chain at export/backup and expose a clear failure result; ensure concurrent appends cannot fork or reuse a prior hash silently. For claims that an entry is “signed,” bind the signer to an authenticated identity or signing key and define key rotation. Retain the current atomic mirror approach, but surface mirror-write failures as operational state rather than silently losing visibility. Store immutable export/checkpoint digests for durable backup and recovery.

### 4. Capture effective routing, not just configured intent

At inference time, log the model that actually served the response and the selected override source, including failover attempts and the terminal outcome. The task chain can skip or fail over, and Private Mode and owner checks filter candidates; logging only a stored preferred model would misrepresent execution. Link telemetry to the relevant behavior-policy revision and chronicle/session entry using a correlation ID. Keep payload capture opt-in and minimized.

### 5. Separate operational history from training approval

A log entry is evidence that an event occurred, not automatic permission or quality approval to train on its contents. Add an explicit curation/consent state and source provenance before any entry enters `E_MIND_GOLDEN` or an SFT/DPO export. Preserve the existing failure-vector evaluation holdout rule. Build training rows from reviewed, redacted, verified receipts; track the source entry IDs and dataset digest; reject examples whose provenance or authorization is missing.

### 6. Evaluate overrides and persona updates as a matrix

For every behavior-policy release, evaluate relevant roles (chat, refine, governance, chronicle, agent loop) across the default model, supported override(s), local fallback, and Private Mode where applicable. Include tests that assert owner/privacy gates remain enforced regardless of prompt or selected model. Compare behavioral outcomes to a known baseline and attach evaluation results to the migration receipt before promotion. A prompt edit and a model change should be independently attributable so regressions are diagnosable.

## Suggested operating rule

**Prompt/policy changes get a versioned behavior receipt; model preference changes get both requested and effective routing receipts; neither enters training until separately reviewed, redacted, authorized, and evaluated.** The log remains deterministic provenance; the persona remains the policy being applied; the model remains an implementation that must demonstrate conformance.

## Source links

- [Legacy workspace migration-log writer](../backend/core/migration_log.py)
- [Mongo-backed Chronicle, hash chain, verification, and atomic mirrors](../backend/core/chronicle.py)
- [Example workspace Chronicle mirror](../memory/.gauntlet/chronicle.md)
- [Substrate migration chronology](../MIGRATION_LOG.md)
- [Companion migration chronology](../MIGRATIONLOG.md)
- [E1 receipt discipline and substrate invariants](../E1.md)
- [E1 golden set](../memory/E_MIND_GOLDEN.json)
- [Persona and task prompts](../backend/core/persona.py)
- [Agent-loop behavior and tool protocol](../backend/core/agent_prompt.py)
- [Provider chain, effective model selection, Private Mode, and telemetry](../backend/llm_chain.py)
- [BYOK and preferred-model settings](../backend/routes/settings.py)
- [Aegis identity and heuristics](../Emmy.md)
- [Training thesis and proposed lineage-to-model pipeline](training/AEGIS_MODEL_TRAINING_THESIS.md)

## Boundary of the claim

This is a design thesis grounded in the linked repository artifacts, not a claim that the proposed schema, reconciliation, signing, or evaluation matrix is already implemented. The current code has both a legacy file log and a newer Chronicle path; consolidation and end-to-end verification remain explicit follow-up work.
