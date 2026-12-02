# Neurasix

Regulatory and accounting research for Claude, grounded in the Neurasix knowledge base. The knowledge
base covers banking, IFRS and other accounting standards, tax, insurance, capital markets, commercial
and labour law across multiple jurisdictions. Claude searches it, reads the source passages, and answers
with numbered citations that link to the underlying documents, instead of answering rules, rates and
deadlines from memory.

## What is in the plugin

- **Connector**: the Neurasix MCP server. It provides `search_neurasix_knowledge` (read-only search of the
  knowledge base) and tools to list Neurasix agents, run them and continue or cancel their runs. You add it
  under Connectors on the plugin's page and sign in through the Neurasix sign-in flow.
- **Skills**
  - `neurasix-research`: the default workflow for any regulatory, accounting, tax or compliance question,
    including how Claude should search, judge results and cite sources.
  - `compare-jurisdictions`: compares how several countries regulate the same topic, in a table.
  - `accounting-treatment`: works out the accounting treatment under IFRS or another named framework,
    with journal entries and a real-world example when one exists.
  - `neurasix-agents`: hands a full deliverable (an accounting opinion, a policy or contract review, a
    regulatory impact assessment, a financial review) to the matching Neurasix agent and keeps the
    conversation going with it.
  - `regulatory-change-check`: establishes what is in force now or as of a date, and what was amended,
    relaxed or superseded.

## How to use it

Ask a regulatory or accounting question in plain words and name the country, for example "What is the
minimum CET1 ratio for banks in Bahrain, and has it been relaxed?". Claude loads the matching skill,
searches the knowledge base, and replies with the answer, tables where they help, and a numbered
**Sources** list. Each source links to the document the passage came from.

## Data

Access to the Neurasix connector requires a Neurasix access code, which Neurasix gives to its customers
and to directory reviewers. You enter it on the sign-in page that opens when you connect.

Each search sends the query text, the optional country, and the number of documents requested to the
Neurasix server at `agno-neurasix.trilolabs.com`. The server returns matching passages and time-limited
links to the source documents. When Claude runs a Neurasix agent, it sends the messages you give it, and
anything you share in them, to the same server, and Neurasix keeps that conversation as a session so the
agent can continue it. The plugin itself stores nothing and runs no code on your computer.
Sign-in uses OAuth with the Neurasix server.

## Privacy, terms and support

- Privacy policy: https://neurasix.ai/privacy-policy/
- Terms and conditions: https://neurasix.ai/terms-and-conditions/
- Support: info@neurasix.com, or https://neurasix.ai/contact-us/
- Publisher: Neurasix AI Pvt. Ltd., Bengaluru and Chennai, India
