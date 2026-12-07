---
"mattpocock-skills": patch
---

`implement-batch` now prints each ticket's numbered decisions (D1, D2, …) as soon as that ticket finishes. A question about a decision goes back to the implementer that made it; a change goes onto an open ticket whose scope covers it, or else to a fresh background fixer subagent, so the orchestrator never fixes code itself.
