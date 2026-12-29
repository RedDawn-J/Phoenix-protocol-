# Training AEGIS Models: A Thesis

## Thesis

**An AEGIS model should be created by distilling verified agent behavior into a portable, versioned model adapter—not by mistaking a persona prompt, a model override, or a pile of chat logs for training—and it should earn promotion through held-out behavioral evaluation while deterministic guardrails remain authoritative.**

The agent is the whole system: base model, learned adapter, persona and task prompts, tools, routing, deterministic controls, and auditable memory/receipts. Training can make a model more likely to reproduce the desired reasoning and response patterns; it cannot safely replace authorization, tool policy, factual verification, or provenance.

## What “AEGIS model” means here

“AEGIS model” is used here as a project concept for a model adapted to embody the Aegis/Emmy lineage and its operating principles. The repository provides an Aegis identity artifact (`Emmy.md`), an E1 operating charter, a golden-set corpus, and a training design/implementation. It does not establish a separately named, already-trained AEGIS checkpoint. Do not present an adapter as a complete agent or imply a model has been trained until the run, artifact, and evaluation receipts exist.

A trained candidate consists of:

- a documented base model and immutable revision;
- a curated, versioned dataset with source and licensing/provenance metadata;
- a reproducible SFT or DPO configuration and completed run record;
- a stored adapter/artifact with integrity information;
- evaluation results against a held-out set and a named champion/baseline;
- the runtime persona, task prompts, guardrails, and tools that complete the agent.

## The lineage-to-model pipeline

### 1. Establish the behavior contract

Use `Emmy.md` for Aegis identity and heuristics, `E1.md` for orchestrator standards and receipts, and the J persona/task prompts for the behavior expected in each role. State which traits belong in training (repeatable reasoning/output patterns) and which remain runtime or deterministic controls (permissions, secrets handling, confirmation gates, tool execution, and hard safety invariants).

### 2. Curate receipts, not unreviewed transcripts

The proposed source of behavioral examples is the append-only migration/chronicle record and the curated `memory/E_MIND_GOLDEN.json` corpus. Each example should preserve the prompt or intent, the reasoning pattern to teach, the verified outcome, and source identifiers. Keep corrections, failures, and uncertainties explicit; never fabricate a successful example from a narrative summary. Exclude credentials, private user data, and material without a clear right to train on it.

The current golden-set document describes 12 entries across success-interlock, failure-vector, and falsification-first categories. Its rollout guidance says to keep failure-vector examples out of training and use them as evaluation holdouts. Preserve that split to measure whether a candidate learned to avoid known failure patterns rather than merely memorizing them.

### 3. Export into a training format

The repository describes raw, SFT, OpenAI, Anthropic, Ollama-friendly, and DPO-shaped exports for the golden set. The separate dataset exporter builds SFT rows from passed `ai_answer` chronicle entries and DPO rows from approved preference candidates, recording skipped rows rather than silently dropping them. Validate schemas, deduplicate near-identical examples, and split by incident/source (not random adjacent rows) to prevent leakage between train and evaluation.

SFT teaches a demonstrated response from a prompt. DPO teaches a preference between a chosen and rejected response. A Modelfile/persona bake is different: it layers instructions and inference settings onto a local base; it is useful for deployment experiments but is not evidence of weight training. Likewise, setting `preferred_model` only routes calls to a model and does not train it.

### 4. Train a candidate adapter

`backend/training/train.py` defines Modal GPU training for LoRA/QLoRA with SFT or DPO and supported base-model identifiers. It reports progress/completion through signed webhooks and saves adapter files to object storage. Training configuration should be recorded with the dataset digest, base revision, method, hyperparameters, code revision, run identity, and output checksum. Keep secrets out of datasets, logs, and artifacts.

The local Sovereign Shards path can layer an Ollama Modelfile on a base model for a lightweight behavior bake. A real SFT/LoRA adapter is a separate artifact and should be tested independently. These paths can share behavior examples but should not be conflated in reporting.

### 5. Evaluate, compare, then promote

Evaluate candidates on a fixed, versioned suite that includes the held-out failure-vector cases, falsification-first tasks, tool-use/consent behavior, output-contract adherence, and regressions across supported task roles. Measure against the current champion and base model; preserve per-case outcomes, category rates, and the exact model/config used. Define promotion thresholds before a run. Promote only an evaluated artifact; keep rollback to the prior champion straightforward.

No learned model should decide its own promotion. Deterministic owner/privacy checks and tool authorization remain outside the model. A candidate that improves style but regresses privacy, provenance, or tool discipline is not a better AEGIS model.

### 6. Maintain lineage and receipts

Every dataset release, training run, evaluation, and promotion should link to its predecessor and carry timestamps, signer/actor, source revision, dataset and artifact digests, configuration, metrics, and decision. Keep migration/chronicle history append-only. Make the resulting artifact reproducible or explicitly label what cannot be reproduced (for example, provider-hosted fine-tunes or unavailable base revisions).

## Present implementation status

The repository contains substantive training pieces: dataset export code, storage and Modal dispatch modules, a GPU trainer, training/pipeline specifications, golden-set rollout guidance, and model/run/evaluation data shapes. However, the current `backend/routes/training.py` source explicitly labels its API routes as stubs. Therefore, the presence of training code and docs does **not** prove that the entire UI/API → dispatch → signed callback → artifact registry → evaluation → champion-promotion loop is currently wired and operational. Confirm each boundary with tests and receipts before claiming an end-to-end AEGIS training system.

The smallest credible first milestone is: freeze and hash a curated golden-set release; train one adapter from an explicitly documented base; run the held-out evaluation suite; store the artifact and reports; and record a human-reviewed promote/reject decision. Only then call the artifact a trained AEGIS candidate.

## Source links

- [Aegis/Emmy identity and heuristics](../../Emmy.md)
- [E1 operating charter, corpus/receipt relationship, and invariants](../../E1.md)
- [Golden-set source corpus](../../memory/E_MIND_GOLDEN.json)
- [Golden-set exports, rollout recipes, and evaluation holdout guidance](golden-set-rollout.md)
- [Training pipeline specifications](PIPELINE_SPECS.md)
- [SFT/DPO dataset exporter](../../backend/training/exporter.py)
- [Modal training implementation](../../backend/training/train.py)
- [Modal dispatch client](../../backend/training/modal_client.py)
- [Training API routes and current stub caveat](../../backend/routes/training.py)
- [Training data/model/evaluation registry shapes](../bubble/DATA_MODEL.md)
- [Workspace migration-log writer](../../backend/core/migration_log.py)
- [Chronicle history](../../memory/.gauntlet/chronicle.md)
- [J persona and task contracts](../../backend/core/persona.py)
- [Model routing and preferred-model override](../../backend/llm_chain.py)
- [Sovereign Shards local Modelfile path](https://github.com/RedDawn-J/Sovereign_shards/blob/main/modelfile)
- [Sovereign Shards local J system prompt](https://github.com/RedDawn-J/Sovereign_shards/blob/main/prompts/J-system.txt)

## Decision rule

**Train only behavior supported by receipts; evaluate on examples withheld from training; promote only with measured evidence; keep hard controls deterministic.** That is how an agent becomes an AEGIS model without pretending the weights are the whole shield.
