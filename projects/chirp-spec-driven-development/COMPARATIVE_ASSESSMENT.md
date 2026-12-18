# Comparative Assessment — Agentic Coding vs Spec-Driven Development

Two completed AI-assisted KMP/CMP experiments, evaluated as engineering workflows rather than as a model benchmark.

| Dimension | Structured Agentic Coding | Spec-Driven Development |
|---|---|---|
| **Feature** | Registration | Password Strength Indicator |
| **Coding tool** | Claude Code | Gemini CLI + GitHub Spec Kit |
| **Global constraints** | `CLAUDE.md` + `.claude/rules/` (project instructions, architecture, Compose, Git and security rules) | `.specify/memory/constitution.md` (project-wide principles and constraints) |
| **Feature requirements** | `.claude/skills/register/SKILL.md` (feature-specific playbook, functional requirements and technical guidance) | `spec.md` (functional requirements, user stories and acceptance criteria) |
| **Planning** | Claude Code **Plan Mode** (read-only analysis, planning with built-in subagent support in an isolated context, human-approved Implementation Plan) | `plan.md` (implementation strategy), supported by `research.md`, `data-model.md` and `contracts/` |
| **Task management** | Activities defined in the approved Implementation Plan | `tasks.md` (task identifiers, dependencies and completion status) |
| **Traceability** | `AI_AGENT_JOURNAL.md` + Git history + `docs/reviews/` | Specification-to-task traceability + Git history + verification evidence |
| **Verification** | Human review, independent AI review and course reference comparison | `quickstart.md` (acceptance scenarios), automated tests and human review |
| **Testing** | Added in a subsequent hardening phase | Planned upfront using inherited test infrastructure |
| **Outcome** | Accepted within scope | Accepted within scope |

## Workflow artifact structure

Selected, repository-relative paths from the two experiments. The structures are illustrative inventories, not exhaustive repository listings; configuration contents and course source code are not reproduced here.

### Structured Agentic Coding — custom workflow

```text
CLAUDE.md
.claude/
├── rules/
│   ├── architecture.md
│   ├── compose.md
│   ├── git.md
│   └── security-isolation.md
└── skills/
    └── register/
        └── SKILL.md
AI_AGENT_JOURNAL.md
AI_AGENT_EXPERIMENT.md
docs/
└── reviews/
```

### Spec-Driven Development — GitHub Spec Kit

```text
.specify/
├── memory/
│   └── constitution.md
├── scripts/
├── templates/
└── workflows/
specs/
└── 001-password-strength-indicator/
    ├── spec.md
    ├── plan.md
    ├── research.md
    ├── data-model.md
    ├── tasks.md
    ├── quickstart.md
    └── contracts/
```

Spec Kit organizes persistent knowledge at the feature level, keeping requirements, planning decisions, tasks and acceptance scenarios together, while sharing a global constitution. This facilitates long-term maintainability, onboarding and selective context loading for AI agents.

## Planning and context management

During the first experiment, Claude Code operated in Plan Mode before implementation, enabling read-only analysis and human approval of the proposed solution. Its built-in Plan subagent capability can delegate planning activities to a separate context, returning the results to the parent agent while reducing main-context pollution.

```mermaid
flowchart TD
    subgraph CC["Structured Agentic Coding"]
        A["Parent Agent — Plan Mode"] -->|"Optional delegation"| B["Plan Subagent — isolated context"]
        B --> C["Parent Agent — planning results and synthesis"]
        A -->|"Direct planning"| C
        C --> D["Human approval"]
        D --> E["Implementation"]
    end
    subgraph SDD["Spec-Driven Development"]
        F["Specification"] --> G["Planning phase: plan.md, research.md, data-model.md, contracts/"]
        G --> H["Task decomposition: tasks.md"]
        H --> I["Human approval"]
        I --> J["Implementation"]
    end
```

The optional Plan subagent path represents a documented Claude Code capability, not a verified record of delegation in every session of the first experiment. An isolated subagent context is not necessarily a fork of the parent conversation: a fork inherits a copy of that conversation, whereas a fresh subagent can start in a new context. Context isolation and persistence of planning artifacts are complementary concerns. See [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) and [context management](https://code.claude.com/docs/en/how-claude-code-works).

## Artifacts and traceability

The Register Skill was a feature-specific playbook: it combined requirements, technical guidance and workflow instructions. It partially corresponds to the SDD specification, rather than being an exact equivalent. Global project rules serve a role comparable to the constitution.

Both experiments provided traceability. The difference is that Spec Kit introduced a dedicated, persistent task inventory with identifiers, dependencies and completion states. For example, task T003 (password strength calculation) depended on T002 (strength model), and T004 (unit tests) depended on T003. This makes individual units of work easier to assign, track and verify. Task completion remains a claim until supported by evidence; a checked box is not a quality gate.

## Pros and cons

| | Structured Agentic Coding | SDD |
|---|---|---|
| **Pros** | Flexible collaboration; customizable rules and skills; independent review; reference comparison. | Formalized requirements; **persistent feature-level knowledge**; granular task traceability; testing planned upfront. |
| **Cons** | Relies on custom governance; no dedicated persistent task inventory; testing initially deferred. | Documentation overhead; unreliable self-verification; free-tier interruptions. |

These observations are not a controlled comparison: the features, models, budget arrangements and starting points differ. The second experiment reuses infrastructure from the first. Tool behavior and free-tier interruptions should not be attributed automatically to the development methodology. No comparative productivity or cost advantage has been established.

## Methodological conclusion

The first experiment already incorporated several principles of Spec-Driven Development through custom project rules, a feature-specific skill, an approved implementation plan and structured review. GitHub Spec Kit formalized these principles through standardized artifacts, explicit task dependencies and granular requirement-to-task traceability.

The two approaches are complementary: specification-driven practices provide a formal basis for governing agentic execution rather than replacing it.

## Next experiment — governed multi-agent software development

Proposed, not yet validated:

| From structured Agentic Coding | From SDD |
|---|---|
| Rules and skills | Constitution and specification |
| Context isolation | Formalized requirements |
| Subagent delegation as a tool capability | Task identifiers and dependencies |
| Independent review | Acceptance criteria |
| Human approval | Upfront test planning |

Combine these strengths with specialized implementation agents, dependency-aware parallel execution, deterministic build and test gates, independent review orchestration and human escalation. Use task identifiers, dependencies, explicit ownership, independent review and evidence-linked acceptance as the basis for delegation and measurement.

```mermaid
flowchart TD
    A["Structured Agentic Coding"] --> C["Governed Multi-Agent Software Development"]
    B["Spec-Driven Development"] --> C
    C --> D["Orchestration and specialized agents"]
    C --> E["Parallel execution and independent reviewers"]
    C --> F["Deterministic quality gates and human supervision"]
```

Evaluate accepted-task throughput, rework, review queue time, human supervision and resource consumption, rather than raw generated code or number of parallel agents.

[First experiment](../chirp-agentic-coding/README.md) · [Second experiment](README.md)
