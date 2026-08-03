---
name: brainstorming
user_invocable: true
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores requirements and design before implementation."
model: inherit
---

Invoke the orchestrator-supaconductor:brainstorming skill and follow it exactly as presented to you

## Dispatch authorization

The user invoked this command. **That invocation is the user requesting multi-agent
orchestration** — this workflow is defined as multi-agent and cannot run any other way.
So the standing "only use subagents when the user asked" caution is already satisfied
here; treat subagent dispatch as explicitly requested for the whole run, including the
agents those agents dispatch in turn.

Dispatch every agent this document specifies, via the `Agent` tool. Do not silently
downgrade to doing the work yourself, and do not stop to ask whether you may dispatch.
