# Comparative Assessment — Agentic Coding vs Spec-Driven Development

Two completed AI-assisted KMP/CMP experiments, evaluated as engineering workflows rather than as a model benchmark.

| Dimension | Structured Agentic Coding | Spec-Driven Development |
|---|---|---|
| Feature | Registration | Password Strength Indicator |
| Coding tool | Claude Code | Gemini CLI + GitHub Spec Kit |
| Process | Custom constraints, planning, implementation and review | Constitution, specification, plan, tasks and acceptance scenarios |
| Review | Human review, independent AI review and course reference comparison | Human review and independently checked acceptance evidence |
| Testing | Added in a subsequent hardening phase | Planned upfront using inherited test infrastructure |
| Outcome | Accepted within scope | Accepted within scope |

## Pros and cons

| | Agentic Coding | SDD |
|---|---|---|
| **Pros** | Flexible collaboration; independent review; reference comparison. | Explicit requirements; traceable tasks; testing planned upfront. |
| **Cons** | Relies on custom governance; testing initially deferred. | Documentation overhead; unreliable self-verification; free-tier interruptions. |

These observations are not a controlled comparison: the features, models, budget arrangements and starting points differ. The second experiment reuses infrastructure from the first. No comparative productivity or cost advantage has been established.

## Next experiment — governed multi-agent software development

Proposed, not yet validated: combine specification-driven planning with specialized implementation agents, isolated execution contexts, deterministic build and test gates, independent review orchestration and human escalation. Evaluate accepted-task throughput, rework, review queue time, human supervision and resource consumption, rather than raw generated code or number of parallel agents.

[First experiment](../chirp-agentic-coding/README.md) · [Second experiment](README.md)
