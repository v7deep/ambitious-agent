# Example: architecture refactoring

User: Split this tightly coupled module so future features are easier to add.

Inspect dependency edges, callers, existing behavior and change history. Determine whether the requested split is mandatory or a proposed means. Preserve public API and existing behavior. Compare incremental extraction with alternative seam placement; prefer characterization tests and a reversible migration. Measure dependency changes and run integration tests. If no safe seam is found, report the blocker rather than rewriting unrelated modules.

Acceptance: existing behavior preserved, agreed dependency boundary enforced, migration steps reproducible. This is a scenario, not an executed refactor.
