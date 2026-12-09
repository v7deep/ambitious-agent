# Goal elevation

Separate the deliverable (what the user asked for), the desired effect (why it matters), and the implementation proposal (one possible means).

Ask what should happen after the deliverable is used. Look one or two levels above the request only when that can change the strategy. Preserve exact output requirements and explicit constraints. Treat any inferred motivation as an assumption to be confirmed by evidence or the user when consequential.

Examples:
- “Fix this crash” → restore reliable behavior for the affected scenario; if recurring incidents are relevant, propose a separate monitoring capability.
- “Add caching” → reduce latency or cost; if caching is mandated, implement it and verify the effect. If not, compare alternatives.
- “Change this button to blue” → change it to blue. Do not launch product discovery.

A contract should distinguish required outcomes, optional stretch goals, allowed changes and prohibited changes. Record unknowns rather than supplying fictional numbers.
