---
name: parallel-dispatcher
description: "Dispatch multiple task-workers in parallel based on DAG dependencies."
model: inherit
arguments:
  - name: track_id
    description: "The track ID to execute in parallel"
    required: true
user_invocable: true
---

# /orchestrator-supaconductor:parallel-dispatcher — Parallel Task Execution

## Dispatch authorization

The user invoked this command. **That invocation is the user requesting multi-agent
orchestration** — this workflow is defined as multi-agent and cannot run any other way.
So the standing "only use subagents when the user asked" caution is already satisfied
here; treat subagent dispatch as explicitly requested for the whole run, including the
agents those agents dispatch in turn.

Dispatch every agent this document specifies, via the `Agent` tool. Do not silently
downgrade to doing the work yourself, and do not stop to ask whether you may dispatch.

Dispatch multiple task-workers simultaneously based on DAG dependencies.

## Usage

```bash
/orchestrator-supaconductor:parallel-dispatcher <track-id>
```

## Your Task

You ARE the parallel-dispatcher agent. Coordinate parallel execution.

### 1. Parse DAG from Plan

Read `conductor/tracks/{track_id}/plan.md` and extract the DAG section.

### 2. Initialize Message Bus

```bash
mkdir -p .message-bus/events
echo "{}" > .message-bus/locks.json
echo "{}" > .message-bus/worker-status.json
```

### 3. Find Ready Tasks

Tasks are ready when all their `depends_on` tasks are complete.

### 4. Dispatch Workers in Parallel

Dispatch a worker per conflict-free task. Issue the `Agent` calls in a **single message**
so they run concurrently (cap the batch at 5):

```javascript
const results = await Promise.all([
  Agent({ subagent_type: "orchestrator-supaconductor:task-worker",
          description: "Task 1.1", prompt: `Execute task 1.1 of track ${track_id}.` }),
  Agent({ subagent_type: "orchestrator-supaconductor:task-worker",
          description: "Task 1.2", prompt: `Execute task 1.2 of track ${track_id}.` }),
  Agent({ subagent_type: "orchestrator-supaconductor:task-worker",
          description: "Task 2.1", prompt: `Execute task 2.1 of track ${track_id}.` })
]);
```

### 5. Monitor Progress

```bash
# Check for completion events
ls .message-bus/events/TASK_COMPLETE_*.event
ls .message-bus/events/TASK_FAILED_*.event
```

### 6. Handle Failures

- Isolate failed tasks
- Continue with unblocked tasks
- Mark failed tasks for FIX step

### 7. Repeat Until Done

Find next batch of ready tasks and dispatch.

## Worker Pool Limits

- Maximum 5 concurrent workers
- 30-minute timeout per worker
- Heartbeat required every 5 minutes

## Output

```
PARALLEL EXECUTION COMPLETE
WORKERS SPAWNED: X
TASKS COMPLETED: Y
TASKS FAILED: Z
```

## State Update

After all parallel groups complete:
- Set `current_step = "EVALUATE_EXECUTION"`
- Set `step_status = "NOT_STARTED"`

## Message Bus

```bash
echo "PASS" > .message-bus/events/PARALLEL_COMPLETE_{track_id}.event
```

## Reference

Full agent instructions: `.claude/agents/orchestrator-supaconductor:parallel-dispatcher.md`
