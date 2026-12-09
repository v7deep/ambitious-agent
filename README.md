# Ambitious Agent

Goal-driven engineering skills for AI agents. **v0.1 — experimental.**

Turn a request into a bounded outcome, select real professional methods, explore ambitious alternatives, and deliver independently checkable evidence. Inspired by Felix Rieseberg's work on ambition; this is an independent implementation, not an Anthropic product.

## Quick start

1. Copy the entire [skills/ambitious](skills/ambitious) directory into your harness's configured skill directory. Keep its references and assets together.
2. Enable or invoke the skill using your harness's documented mechanism. If native Skills are unavailable, explicitly ask the agent to read SKILL.md and its relevant references.
3. Give it a real task, e.g. “Use ambitious: reduce end-to-end render latency without sacrificing quality. Establish a baseline and show evidence.”
4. Review the outcome and evidence, not the length of its plan.

No additional runtime or paid API is required by the skill itself. Available tools and permissions determine what can actually be executed. Native loading, tool access and isolation have not been tested across harnesses.

## What changes?

| Instead of | Aim for |
| --- | --- |
| Implementing a guessed solution | Achieving the authorized underlying outcome |
| Asking for an expert persona | Applying expert methods to real inputs |
| Optimizing only locally | Exploring alternatives within a bounded budget |
| Self-reported completion | Evidence against protected acceptance criteria |
| Repeating past mistakes | Capturing useful, non-sensitive lessons |

Small, clear requests remain small. The skill is not a compulsory seven-stage workflow.

## Repository

- [Core skill](skills/ambitious/SKILL.md) — adaptive decision procedure
- [Goal contract](skills/ambitious/assets/goal-contract.schema.json) — optional portable task state
- [Examples](examples/) — illustrative engineering tasks
- [Evaluation protocol](evals/README.md) — controlled comparison, not measured results
- [Philosophy](docs/philosophy.md), [sources](docs/sources.md), [roadmap](docs/roadmap.md)
- [简体中文](README.zh-CN.md)

Status: experimental; no effectiveness claim or cross-harness compatibility certification. Repository licensing is pending an explicit owner decision.
