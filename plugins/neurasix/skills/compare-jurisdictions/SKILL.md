---
name: compare-jurisdictions
description: Compare how two or more countries or regulators treat the same regulatory, tax, accounting or compliance topic. Use when the user asks how X differs between countries, wants a cross-border or multi-country comparison, or asks for a jurisdiction table.
---

1. Run the Neurasix connector's `search_neurasix_knowledge` tool once per jurisdiction, setting `country` each
   time and naming the regulator in the query.
2. If a jurisdiction returns thin or off-topic results, search it again with a retargeted query before
   concluding anything about it.
3. Present a table with one column per jurisdiction and rows for the instrument, the requirement, the
   threshold or deadline, and the effective date. Then add a short note on the differences that matter in
   practice.
4. Write "not in retrieved sources" for anything not found for a jurisdiction. Do not fill it in from memory.
5. Follow the `neurasix-research` skill's `references/citation-format.md` for citations, with the source
   numbers in a `Sources` column.
