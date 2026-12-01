# TraceMind: Decisions

Record changes as new entries. Don't silently edit or contradict earlier ones.
Status: Accepted | Superseded by D-xxx

## D-001 Modular monolith (2026-12-01, Accepted)
- Decision: One codebase with clear module boundaries. No microservices.
- Why: Solo developer, 8-10 h/week. Distributed systems cost more than they return at this stage.
- Revisit when: Measured scaling, reliability or team needs justify extracting a service.

## D-002 One supervisor, focused specialists (2026-12-01, Accepted)
- Decision: One orchestration workflow in control. Specialists do bounded tasks and return structured results. Start with typed functions, add agent autonomy only where it measurably helps.
- Why: Avoids runaway complexity and keeps behaviour testable.
- Revisit when: Evaluation (Weeks 9-10) shows single-agent vs specialist results.

## D-003 LangGraph for orchestration (2026-12-01, Accepted)
- Decision: LangGraph handles state, routing, retries, checkpoints and approval pauses. Business logic and integration code stay outside graph nodes.
- Why: Durable, resumable workflows without building our own state machine.
- Revisit when: It blocks a requirement or adds more friction than value.

## D-004 MCP for external tools only (2026-12-01, Accepted)
- Decision: Use MCP where it gives a useful standard interface to external systems. Internal modules use plain typed interfaces.
- Why: MCP between our own modules adds overhead for no benefit.
- Revisit when: Week 3-4, once we see whether MCP helps the Jira integration.

## D-005 Evidence before confident conclusions (2026-12-01, Accepted)
- Decision: Generated explanations are hypotheses. Keep provenance (source, timestamp, link to hypothesis). The verifier flags unsupported claims.
- Why: The product is only useful if its conclusions can be checked.

## D-006 Durable, resumable, idempotent investigations (2026-12-01, Accepted)
- Decision: Investigation state is persisted. Steps can be retried without duplicating side effects.
- Why: Needed for recovery now and for any future write actions.

## D-007 Tenant isolation and security in the backend (2026-12-01, Accepted)
- Decision: Tenant context in the data model from the start. Authorization is enforced in backend and database logic, never by LLM instructions. Retrieved content is untrusted. Secrets stay out of code, prompts and logs.
- Why: Prompt-based security is not security.

## D-008 Read-only initial product (2026-12-01, Accepted)
- Decision: No write operations or production access in the demonstrator. Synthetic or authorized data only.
- Why: Limits risk while the foundations are built.
- Revisit when: Only after Weeks 9-10 safety work, and only with explicit human approval design.

## D-009 Scale on evidence (2026-12-01, Accepted)
- Decision: Add an async worker or queue only when duration or concurrency requires it. No Kubernetes in the first phase.
- Why: Premature infrastructure eats the 12-week budget.

## D-010 AI Development Factory deferred (2026-12-01, Accepted)
- Decision: Not part of the TraceMind roadmap. Tracked in the CURRENT_STATUS.md parking lot only.
- Why: Scope and focus.
