# DXM — Deux Ex Machina

**Author and maintainer:** `_lybyd0`  
**Skill version:** 1.8.0  
**Runtime:** Python 3.10+ · SQLite · MCP · optional Docker/Caddy deployment  
**Primary language:** Brazilian Portuguese

> A modular architecture for coordinating AI-assisted work through explicit specialization, persistent documentary memory, explainable routing, bounded execution, and evidence-based validation.

DXM is more than a prompt or a collection of personas. The distribution combines an operational Skill, a Python runtime for deterministic functions and persistent state, and MCP integrations that expose selected capabilities. Its internal vocabulary—Metatron, Sávia, Akasha, Vislumbre, Gnogenêse, and TRIONI—names software components and operational roles; it does not imply conscious agents or independent processes by itself.

## Technical overview

DXM addresses four concerns:

1. **Governance and specialization:** identify the task, retrieve relevant specialties, estimate scope, and select a minimal team.
2. **Memory and provenance:** persist facts, relations, events, and results with classifications, sources, and audit trails.
3. **Bounded execution:** dispatch allowlisted handlers, durable-queue workers, or explicitly enabled providers under configured limits and approvals.
4. **Verification and delivery:** validate schemas, integrity, artifacts, and outputs; distinguish implementation, local tests, simulation, and production deployment.

## Main subsystems

| Subsystem | Technical role | Implementation |
|---|---|---|
| DXM Skill | Operational contract, governance, evidence standards, and delegation rules. | `SKILL.md`, `references/` |
| Vislumbre | Ontology/profile-based specialty retrieval. Semantic review remains with the host model. | `runtime/vislumbre.py` |
| Gnogenêse | Explainable heuristic task sizing and checkpoint proposals. | `runtime/gnogenese.py` |
| Metatron | Planning and synthesis of routing/context signals; a brief is not execution. | `runtime/metatron.py` |
| Akasha | Local SQLite persistence, integrity, and audit events. | `runtime/audit.py`, memory modules |
| Sávia | Context retrieval, semantic memory, and temporal facts. | `runtime/savia.py`, `semantic_memory.py`, `temporal_memory.py` |
| TRIONI | Durable queue, leases, heartbeat, bounded retries, and worker-driven schedules. | `runtime/trioni.py`, `trioni_workers.py` |
| Resonance / Second Brain | Explicit provider delegation, budgets, usage ledger, and untrusted-output handling. | `runtime/resonance.py`, `second_brain.py`, `providers.py` |
| MCP | Local stdio and remote Streamable HTTP transports with tool allowlists and request controls. | `runtime/dxm_mcp_server.py`, `dxm_mcp_http.py` |
| Game Development | Specialized game-design domains, simulations, and supporting tooling. | `game-dev/`, `references/34-*` to `36-*` |

## Conceptual model

DXM deliberately separates **role**, **executor**, and **evidence**. A Persona is a documented area of specialization, not automatically an independent agent. Metatron is a coordination function, not a second model. Akasha is persistent only where its database is actually available. Heuristic scores are signals, not probabilities. TRIONI executes registered handlers only while a worker process is running. External model output remains untrusted until reviewed.

## Security and operational boundaries

- MCP tools and mutations have separate gates.
- The remote MCP service exposes a restricted tool allowlist.
- Remote providers require explicit policy and environment configuration.
- Secrets belong in environment variables, never in version control.
- File operations validate paths and restrict sensitive files.
- Provider responses are treated as untrusted external content.
- Workers and schedulers run only while their process is active.
- Docker/Caddy deployment files do not mean that a public service is already deployed.

The `AUDITORIA-VALIDACAO-*.md` documents describe implementation scope, local test evidence, and host/infrastructure dependencies.

## Validation

```bash
python scripts/validate_package.py

for test_file in tests/test_*.py; do
  module="tests.$(basename "$test_file" .py)"
  python -m unittest "$module" -q || exit 1
done
```

The reviewed distribution contains 49 Python files, 18 JSON artifacts, seven Claude Code subagent definitions, and 11 test modules. Static validation passed; all 11 test modules passed when run independently (174 tests). The suite uses mocks and local services. It does not prove a connected Claude account, live third-party provider, or public production deployment.

See [`README-INSTALACAO.md`](README-INSTALACAO.md) for the detailed installation and configuration guide. `CHANGELOG.md`, `UPDATE-*.md`, and `AUDITORIA-VALIDACAO-*.md` preserve release history and limitations.

## Author

**`_lybyd0` — project author and maintainer.** References to Claude, MCP, Ollama, and other services identify target platforms and integrations, not authorship by those vendors.
