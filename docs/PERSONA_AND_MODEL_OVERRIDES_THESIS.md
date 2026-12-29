# Persona and Model Overrides: A Thesis

## Thesis

**An agent's dependable identity is not a model name or a prompt alone: it is a versioned behavioral contract, applied through a deliberate prompt hierarchy and a separately governed model-selection policy, with deterministic guardrails and receipts taking precedence over provider defaults.**

In this project, persona defines *how the agent should reason and act*; model selection defines *which inference engine executes that behavior*. Keeping those concerns distinct makes the agent portable across local and hosted models, lets operators override a provider's default without rewriting identity, and makes behavior changes reviewable instead of mysterious.

## What the repository currently establishes

### Persona is a layered behavior contract

`backend/core/persona.py` defines a common J base prompt and role-specific prompts for chat, code refinement, chronicle writing, and Five Masters governance. A shared base gives the agent a consistent identity and principles; task prompts narrow the output contract for a particular job. `backend/core/agent_prompt.py` adds the agentic tool protocol, mutation consent, verification, and chronicle practices on top of that persona. These are runtime instructions, not learned weights.

`Emmy.md` defines a separate Aegis identity and heuristics: lineage, integrity, sovereignty, fidelity, kindness, and a promise not to claim what cannot be confirmed. `E1.md` defines the orchestrator charter, falsification-first method, substrate invariants, and signed receipt discipline. The distinction matters: J, Emmy/Aegis, and E1 are related agent identities and roles, not interchangeable labels for one model checkpoint.

The local Sovereign Shards project expresses the same separation in portable artifacts: `prompts/J-system.txt` carries the system behavior; `core/persona_dev.json` records runtime identity/model metadata; `prompts/J-chat-template.jinja` defines message serialization; and `modelfile` sets the local model source and inference parameters. The `core/fivemasters.py` governance layer is a deterministic code-quality check, not a learned personality trait.

### Model selection is an independent, user-scoped policy

`backend/llm_chain.py` defines task-specific provider/model defaults and the failover order. For a configured BYOK provider, `preferred_model` can replace that provider's task default. `backend/routes/settings.py` exposes this override: it can be updated without re-entering the stored key, and cleared to restore the default. The override does not replace the task chain or guarantee that a particular provider is reached; it applies when that provider is attempted and configured.

The chain also filters execution for Private Mode (local Ollama only) and removes the shared universal key for non-owners. Local model endpoint and default-model settings are stored separately from cloud credentials. These are routing and governance decisions around inference, not changes to the agent's persona or training data.

### The behavior stack

A useful operational model is:

1. **Identity and principles** — the selected agent persona (J, E1, or Emmy/Aegis) establishes durable values and boundaries.
2. **Task contract** — chat, refine, governance, chronicle, or agent-loop instructions specify the required response/action shape.
3. **Deterministic controls** — authorization, Private Mode, mutation confirmation, Five Masters checks, and other guardrails constrain what can happen.
4. **Model policy** — task chain, provider configuration, and `preferred_model` choose an execution target subject to the controls above.
5. **Inference parameters and serialization** — local Modelfile/runtime settings and chat templates affect how that target receives and produces tokens.
6. **Receipts and evaluation** — telemetry, chronicle/migration records, tests, and behavioral evaluations expose whether the stack did what it was meant to do.

This is a conceptual priority model, not a claim that every path currently implements every layer identically. In particular, prompts can disagree unless their precedence is explicit. Security and deterministic authorization must never be delegated to prompt text.

## Design consequence

Treat each behavior change as a versioned policy change with a named owner and testable expected outcomes. Keep persona content, task prompts, model routing, local runtime parameters, and deterministic guardrails independently reviewable. Record the exact versions and effective provider/model used for consequential runs. Test the same behavioral contract across supported models, including local fallbacks, and test that overrides do not bypass owner checks, privacy restrictions, or governance gates.

A model override should be understood as a **routing override**, not a persona override. If an operator wants a different voice or operating policy, change the relevant persona/task contract and evaluate it explicitly. If they want a different model implementation, change the model policy and retain the same contract. If a desired behavior must hold regardless of model, enforce it in deterministic code and verify it there.

## Evidence and source links

- [J persona and task prompts](../backend/core/persona.py)
- [Agent loop/tool protocol](../backend/core/agent_prompt.py)
- [Aegis identity and heuristics (Emmy)](../Emmy.md)
- [E1 orchestrator charter and substrate invariants](../E1.md)
- [Provider chain, Private Mode filtering, and preferred-model application](../backend/llm_chain.py)
- [BYOK, preferred-model, and Private Mode settings endpoints](../backend/routes/settings.py)
- [Guardrail source](../backend/core/guardrails.py)
- [Sovereign Shards J system behavior](https://github.com/RedDawn-J/Sovereign_shards/blob/main/prompts/J-system.txt)
- [Sovereign Shards model/runtime identity metadata](https://github.com/RedDawn-J/Sovereign_shards/blob/main/core/persona_dev.json)
- [Sovereign Shards local Modelfile](https://github.com/RedDawn-J/Sovereign_shards/blob/main/modelfile)
- [Sovereign Shards chat template](https://github.com/RedDawn-J/Sovereign_shards/blob/main/prompts/J-chat-template.jinja)
- [Five Masters deterministic governance](https://github.com/RedDawn-J/Sovereign_shards/blob/main/core/fivemasters.py)
- [Migration log writer and append-only workspace receipt path](../backend/core/migration_log.py)

## Boundary of the claim

This thesis describes the architecture and behavior contracts visible in the linked source. It does not claim that every prompt, deployment, model override, or inference route is synchronized in production. A runtime override changes the selected model only; it does not, by itself, create an Aegis-trained model or prove that the model follows the intended behavior.
