---
name: regulatory-change-check
description: Establish what a regulatory requirement is in force now, or was in force on a given date, and whether it was amended, relaxed, extended, withdrawn or superseded. Use when the user asks if a rule is still current, what changed, or what applied as of a past date.
---

1. Call the Neurasix connector's `search_neurasix_knowledge` tool with `country` set. For the position today,
   use words such as "latest", "amended" and "current effective version". For a past date, search that period
   only and prefer instruments dated on or before it.
2. Search again for any amendment, relief, suspension, extension or withdrawal that touches the subject.
3. Build a table of the instruments found: title, issue date, effective date, and status (operative,
   superseded, draft or consultation). State which one governs now, or on the requested date.
4. Use the effective date, not the issue date, for in-force status. Never present a draft, consultation paper
   or superseded text as current. If only provisional material came back, say the status is uncertain rather
   than saying the final instrument does not exist.
5. Follow the `neurasix-research` skill's `references/citation-format.md` for citations.
