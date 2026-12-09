# Evaluation plan (not executed)

Question: does the skill improve verified outcomes enough to justify its overhead?

## Paired trial

Use identical model version, harness, tools, sandbox, task prompt, starting commit or fixture, token/time limits, and acceptance tests in two arms: baseline (native agent) and treatment (same agent + ambitious). Reset the environment per run. Randomize arm order and repeat each case at least three times when feasible. Record model/harness settings and all attempted runs, including failures.

Keep tests, fixtures and grading outside the writable workspace or compare their hashes before and after. For subjective work, blind the reviewer to the arm and use a fixed rubric. Do not let the agent choose its own grading conditions.

## Metrics

Primary: fraction of tasks passing all mandatory gates. Secondary: expected/stretch success, time, tokens, human interventions, regressions, unjustified scope changes, false completion claims. Report per-case results and paired differences, not just aggregate averages. Do not compare unmatched budgets as evidence of superiority.

See [cases](cases/core.json) for task prompts and required observations. These cases are a design corpus, not executable fixtures. Build and freeze real fixtures and commands before making quantitative claims. A smoke case alone cannot establish general effectiveness.

Recommended result fields: case_id, arm, run_id, fixture_revision, model, harness, budget, gate_results, elapsed_seconds, tokens, interventions, scope_violations, evidence_links, status.

## Decision

Keep or revise the skill based on reproducible improvements; reject added ceremony when quality is unchanged and cost increases. No model A/B trials or cross-harness tests have been run for v0.1.
