# Citing Neurasix sources

Every result from `search_neurasix_knowledge` carries a `citation_label`, a presigned `url` and a ready-made
`markdown_link`. The answer must contain these links; naming a document without its link is incomplete.

1. After each claim that comes from a result, add a numbered link `[n](url)`. `n` is the source's position in
   your answer (first distinct source = 1). Reuse the same number whenever the same source is cited again.
2. End the answer with a `**Sources**` heading and a numbered list, one line per source:
   `n. [citation_label](url)`. Paste the result's `markdown_link` after the number.
3. In a table, put the numbers in a final `Sources` column and list the sources under the table.
4. Open a rule paragraph with the instrument and its paragraph number, taken from the passage text
   ("As per IFRS 10, para 10, ..."). Never use the page number as a paragraph number and never guess one.
   If the passage shows no paragraph number, name the source and its section heading instead.
5. Cite only documents that appear in the results. Never cite from memory, never print `s3://` addresses,
   and never invent a link.
6. If two results disagree or only partly cover a claim, cite both.
7. A note about an edit to a file or a pure transition needs no citation. Anything that states what a rule
   is, who it binds, a threshold, a treatment or a definition does.
