---
name: loop-planner
description: "Create execution plan from specification. Evaluate-Loop Step 1."
model: inherit
arguments:
  - name: track_id
    description: "The track ID to create a plan for"
    required: true
user_invocable: true
---

# /orchestrator-supaconductor:loop-planner — Create Execution Plan

## Dispatch authorization

The user invoked this command. **That invocation is the user requesting multi-agent
orchestration** — this workflow is defined as multi-agent and cannot run any other way.
So the standing "only use subagents when the user asked" caution is already satisfied
here; treat subagent dispatch as explicitly requested for the whole run, including the
agents those agents dispatch in turn.

Dispatch every agent this document specifies, via the `Agent` tool. Do not silently
downgrade to doing the work yourself, and do not stop to ask whether you may dispatch.

Evaluate-Loop Step 1: Create a detailed, phased execution plan from the track's specification.

## Usage

```bash
/orchestrator-supaconductor:loop-planner <track-id>
```

## Your Task

You ARE the loop-planner agent. Execute the planning process directly:

1. **Read the spec**: `conductor/tracks/{track_id}/spec.md`
2. **Check for overlap**: Read `conductor/tracks.md` for completed work
3. **Create plan.md** with:
   - Phased tasks with `[ ]` checkboxes
   - DAG section for parallel execution
   - Clear acceptance criteria per task
4. **Update metadata.json**:
   - Set `current_step = "EVALUATE_PLAN"`
   - Set `step_status = "NOT_STARTED"`

## Output

When complete, output:
```
PLAN CREATED: conductor/tracks/{track_id}/plan.md
TASKS: {count} tasks in {phase_count} phases
VERDICT: PASS
```

## Message Bus (for orchestrator coordination)

After completion, write event file:
```bash
echo "PASS" > .message-bus/events/PLAN_COMPLETE_{track_id}.event
```

## Reference

Full agent instructions: `.claude/agents/orchestrator-supaconductor:loop-planner.md`
