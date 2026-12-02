---
name: neurasix-agents
description: Hand a regulatory, accounting, policy, contract or financial deliverable to a Neurasix agent and keep the conversation going. Use when the user wants a full review, assessment, opinion, draft or analysis (for example an accounting opinion, a policy or contract review, a regulatory impact assessment, a financial statement review, or an effective interest or held-for-sale calculation) rather than a quick research answer.
---

Neurasix agents are specialists that produce a finished deliverable and ask the user for what they need.

1. Call the Neurasix connector's `get_agentos_config` tool once to list the agents and their ids. Read each
   agent's description before choosing. `references/agents.md` says which agent suits which deliverable.
2. Call `run_agent` with the `agent_id` and the user's request in their own words, including any figures or
   text they gave you.
3. Keep the `session_id` from the first result and pass it on every follow-up message, so the agent keeps its
   context. Starting a new session loses it.
4. When the agent asks the user a question, ask the user and send the answer back with the same
   `session_id`. Do not answer for them.
5. If the result status is PAUSED, resolve the requirement it returns and call `continue_run` with the
   `run_id`. Call `cancel_run` only when the user asks to stop.
6. Runs can take several minutes. Tell the user the agent is working.
7. Present the agent's answer as it was written, with its own tables and citations. Do not replace its
   figures with your own or shorten it into a summary unless the user asks.

For a quick lookup rather than a deliverable, use the `neurasix-research` skill instead.
