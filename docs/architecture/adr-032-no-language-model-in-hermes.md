# ADR-032: No language model in Hermes; the engine, the research funnel and the operator tools are all plain code

**Date**: 2026-12-09
**Status**: Accepted
**Deciders**: Maintainer
**Supersedes**: [ADR-001](adr-001-llm-as-supervisor.md) and [ADR-005](adr-005-ai-ml-support-boundary.md) in full;
the AI roles in [ADR-012](adr-012-continuous-ai-evaluation.md) (the model-run loops and the model half of the
supervisor desk) and the LLM supervisor in [ADR-003 §08](adr-003-solution-architecture/08-llm-supervisor.md).
Everything else in ADR-012 and ADR-003 stands.

---

## Context

ADR-001 and ADR-005 planned a language model beside the engine: a supervisor that would read the ledger through
read-only tools, summarise it and flag anomalies, with knobs in `config/ml.yaml`. ADR-012 added model-run review
loops and a supervisor desk.

None of the model side was ever built. What exists is deterministic:

- the read-only, outcome-blind supervisor tools (`hermes supervisor list|call`);
- the desk briefs (`hermes supervisor brief`), built by code with no model call, and their output gate;
- the console's Briefs screen, which shows those briefs.

Two pieces existed only to serve a model: the `hermes supervisor mcp` stdio server (an MCP endpoint for a model
client) and `MLConfig` with `config/ml.yaml` (model id, temperature, token cap), which no running code read.

Hermes should be judged as what it is: a deterministic trading engine, an event-sourced ledger and a tax
pipeline. A model in the design adds a dependency on a network service, makes runs harder to reproduce, and
was never needed for any feature that shipped.

## Decision

1. Hermes contains no language model, no model call and no endpoint meant for a model client. No module, config
   file or environment variable selects or configures a model.
2. The `hermes supervisor mcp` mode and its protocol module are removed. `list`, `call` and `brief` stay: they
   serve the operator, routines and the console.
3. `MLConfig`, `config/ml.yaml` and the `HERMES_ML__*` overrides are removed. A stray `config/ml.yaml` in an old
   config tree is ignored.
4. The supervisor tools keep their deny-by-default grants, audit lines and outcome blindness. Those rules protect
   the operator's view as well, so nothing about them changes.
5. Strategy and execution decisions stay with the deterministic engine, as before.

## Consequences

- Every run of the engine, the backtests and the briefs is reproducible from the repository, the config and the
  data, with no network service in the loop.
- Comments and documents that still describe the planned model roles are history. Fix them as they are touched;
  they describe nothing that runs.
- Bringing a model back would be a new ADR that supersedes this one.
