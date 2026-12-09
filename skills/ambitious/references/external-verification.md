# External verification

Define acceptance before production. Prefer a verifier whose observations do not depend on the producer's self-report: executed tests, benchmark instrumentation, actual rendered media, deterministic invariants or a reviewer with a fixed rubric.

Independence is a property of the evidence, not merely a different agent name. LLM reviewers are useful for subjective judgments but are fallible; calibrate against labeled examples or human review when needed.

Protect fixtures, acceptance thresholds and benchmark conditions. If a test is genuinely incorrect, explain and review a separate correction; rerun both relevant checks where possible. Never silently relax a gate. For performance, compare like-for-like environment, workload and output quality; report repeated measurements and variability when practical.

Record each criterion, method, observed outcome, artifact or command, and status: passed, failed, blocked, not-run. A blocked or not-run mandatory gate prevents a fully verified completion claim. Distinguish partial verification from failure.

For dangerous or irreversible operations, use a dry run or isolated environment and respect approvals.
