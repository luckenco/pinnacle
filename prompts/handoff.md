---
description: Draft a self-contained handoff prompt for another trusted agent
argument-hint: "[focus]"
---

Draft a handoff prompt as a clean Markdown block (or requested artifact file) that I can copy and paste directly into another highly capable, trusted coding agent. Focus on: ${@:-the remaining or follow-up work from this session}.

1. Trust the receiving agent: skip defensive caveats, generic style reminders, and micromanaged tool instructions.
2. Make it self-contained: the receiving agent may not have access to this conversation, Linear, or external trackers, so inline the concrete goal, relevant issue or PR context, key file paths, invariants, and current repo or branch state.
3. State what is already done and verified versus what remains open, plus how to verify completion.
