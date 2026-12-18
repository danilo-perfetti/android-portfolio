# Chirp — Spec-Driven Development Experiment

**Completed · December 2026**

A practical experiment in AI-assisted feature delivery for a Kotlin Multiplatform and Compose Multiplatform application, using Gemini CLI and GitHub Spec Kit.

## Objective

Extend the existing registration flow with a real-time, informational password strength indicator while preserving validation rules and registration behavior. Evaluate how a specification-driven workflow formalizes requirements and task-level traceability, supports automated testing and human-controlled acceptance, and builds on the custom rules, feature-specific skill and review process of the earlier experiment.

## Technology

- Kotlin Multiplatform and Compose Multiplatform
- Clean Architecture, MVVM, Coroutines and Flow
- GitHub Spec Kit and Gemini CLI
- Kotlin unit tests, Coroutines Test and Compose UI testing on Android and iOS

## Results

- 14/14 planned implementation and verification tasks accepted.
- 18/18 operational checkpoints completed, including final human review and comparative assessment.
- 78 distinct Auth tests with 156 passing executions across the selected Android and iOS targets, including inherited tests.
- Scope and exceptions documented in the case study; no claim of global regression-free behavior.

## Documentation

- [Case study: workflow, implementation and verification](CASE_STUDY.md)
- [Comparative assessment: Agentic Coding vs SDD](COMPARATIVE_ASSESSMENT.md)
- [Previous experiment: structured Agentic Coding with Claude Code](../chirp-agentic-coding/README.md)

## Attribution

Chirp originates from Philipp Lackner's Kotlin Multiplatform course ([reference project](https://github.com/philipplackner/Chirp)). This portfolio entry documents my independent experimental extension, workflow design, verification and engineering review. It does not redistribute the course implementation or the full private experiment repository.
