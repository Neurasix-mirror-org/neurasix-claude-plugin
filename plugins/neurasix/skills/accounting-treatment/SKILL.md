---
name: accounting-treatment
description: Work out the accounting treatment of a transaction or balance under IFRS, IAS or another named framework. Use when the user asks how to account for something, which standard applies, how to measure or disclose it, or for journal entries.
---

1. Call the Neurasix connector's `search_neurasix_knowledge` tool for the standard itself. Answer in one
   framework only (IFRS unless the user names another) and put that framework in the query.
2. Search once more, naming the jurisdiction, for a comparable real-world use case in published financial
   reports. Present it as an example of the treatment, never as the rule. If nothing comparable comes back,
   leave the use case out and say nothing about it.
3. For each requirement, open with the standard and the paragraph number as printed in the passage ("As per
   IFRS 9, para 5.5.3, ..."), then state the rule.
4. Show journal entries as a markdown table with Dr and Cr columns. Do not put them in code fences.
5. Follow the `neurasix-research` skill's `references/citation-format.md` for citations.
