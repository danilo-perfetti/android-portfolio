# Case Study — Password Strength Indicator

## 1. Context and engineering objective

The second Chirp experiment builds on the registration feature and the cross-platform test infrastructure established during my earlier Agentic Coding experiment. Its goal was to evaluate structured, specification-driven delivery of an incremental feature, not to rebuild the application.

The new indicator provides immediate feedback about password strength without changing the existing registration eligibility criteria. The initial validation rules and service contract remain independent of the indicator.

## 2. Workflow and governance

The workflow was organized around GitHub Spec Kit artifacts: constitution, specification, implementation plan, tasks and quickstart acceptance scenarios. The coding agent implemented the feature under explicit scope and architecture constraints; I reviewed the specification, evidence and final code.

```mermaid
flowchart TD
    A[Constitution and constraints] --> B[Feature specification]
    B --> C[Implementation plan and tasks]
    C --> D[Implementation and automated tests]
    D --> E[Evidence verification]
    E --> F[Human code review]
    F --> G[Acceptance and documentation]
    E -->|Insufficient evidence| H[Bounded corrective pass]
    H --> E
```

Git milestones and acceptance criteria supported traceability. Test reports and diffs were checked against actual tool output rather than relying solely on the agent's completion claims.

## 3. Implementation — beyond the course

| Layer | Contribution |
|---|---|
| Domain | Stateless password strength calculation and a dedicated strength model, separate from the existing validator. |
| Presentation state | Strength stored in registration state and updated through the existing ViewModel validation pipeline. |
| Compose UI | Reusable indicator with three bars, localized labels and animated color transitions using existing theme tokens. |
| Testing | Domain boundary cases, ViewModel state updates, UI behavior and preservation of registration eligibility. |

The independent extension used the existing architecture and avoided unrelated design-system or networking changes. The indicator is informational; validation remains the authority for enabling registration.

## 4. Verification

The selected Auth suite was verified on Android Debug and iOS Simulator ARM64. Android unit tests ran on the JVM and its UI tests on an emulator.

| Test area | Android | iOS simulator |
|---|---:|---:|
| Domain unit tests | 24 | 24 |
| Presentation unit tests | 34 | 34 |
| Indicator UI tests | 4 | 4 |
| Register screen UI tests | 13 | 13 |
| Register root UI tests | 3 | 3 |
| **Total passed** | **78** | **78** |

**78 distinct tests, 156 passing executions** across the selected targets, accumulated from multiple runs. These include inherited tests, not 78 new tests or a measured code coverage percentage.

Acceptance used complementary evidence: synthetic UI state verified that strength does not independently block registration; ViewModel tests verified valid registration behavior with a fake service. Indicator color and active-bar behavior were reviewed in code rather than independently asserted in dedicated tests.

### Scope and limitations

- An Android physical-device installation restriction prevented verification on that device; the emulator tests passed.
- A broader Release test for networking log behavior remained failing. The corresponding module was unchanged relative to the experiment baseline, but the failure was not independently reproduced on the baseline.
- No live-backend end-to-end registration test or exhaustive verification of all build variants was established.

The conclusion was PASS within the agreed feature and target scope, not an assertion that all project tests passed.

## 5. Lessons learned

During acceptance, agent reports required human correction for an incorrect strength classification, inaccurate Git inventory and incomplete test evidence. Free-tier usage limits also interrupted work.

The main engineering lessons were to:

- define acceptance criteria before implementation;
- collect deterministic evidence from Git and test reports;
- distinguish test failures, infrastructure failures and missing evidence;
- keep the final acceptance decision independent of the implementation agent;
- track quota downtime, rework and human review effort in future experiments.

All 14 planned tasks and 18 operational checkpoints were accepted after human verification. No consolidated duration or token dataset was available for a reliable productivity comparison.

## 6. Outcome

The experiment demonstrated successful incremental delivery with explicit requirements, cross-platform test verification and scope-controlled human review. See the [comparative assessment](COMPARATIVE_ASSESSMENT.md) for the next steps.

[Back to project overview](README.md)
