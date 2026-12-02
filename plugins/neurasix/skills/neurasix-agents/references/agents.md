# Which Neurasix agent to use

| Agent id | Use it when the user wants |
|---|---|
| `neurasix-rag` | A researched regulatory or accounting answer with citations, in conversation |
| `accounting-opinion` | A formal accounting opinion on a transaction or treatment |
| `regulatory-impact-assessment` | An assessment of how a new or changed regulation affects the institution |
| `policy-review` | A review of an existing policy against regulation |
| `policy-prepare` | A new policy drafted from regulation |
| `contract-review` | A review of a contract against regulation and risk |
| `contract-prepare` | A contract drafted |
| `financial-analysis` | An analysis of financial statements |
| `financial-tabulate` | Financial data tabulated into a structured table |
| `financial-trend-analysis` | A trend analysis across periods |
| `fsr-v5` | A financial statement review |
| `casa-pricing` | CASA (current and savings account) pricing analysis |
| `earnings-misstatement` | A check of earnings for misstatement |
| `vega-related-party` | Related-party identification and disclosure work |
| `vega-held-for-sale` | Held-for-sale classification and measurement work |
| `vega-effective-interest` | Effective interest and fees under IFRS 9 / Ind AS 109 |

The list returned by `get_agentos_config` is authoritative. If it differs from this table, trust the list.
Never run an agent on a task it does not describe, and never run one again only to rephrase an answer you
already have.
