# Keep long-running Editor work responsive

Use this workflow for read-only or mutating tasks whose cost can grow with project data: mesh matching, scene-wide scans, asset imports and bulk authoring. Protect the Editor session before running unfamiliar workloads.

## Plan and bound the workload

1. Target the intended project with `--project-path`. Check Editor readiness and unsaved scenes. Start with a read-only inventory and preserve a recoverable checkpoint before persistent writes. Use an isolated checkout and Editor for unfamiliar or hard-to-interrupt workload tests. Keep the user's active session available for editing.
2. Choose a unit that actually bounds cost. For spatial matching, count vertices, maximum bucket and neighbor occupancy, and estimated candidate comparisons. Sample the densest group and a case with few matches. A cap on mesh count alone can miss one pathological mesh. Reduce candidate counts with a suitable index or partition while preserving the required tolerance and duplicate handling.
3. Separate extraction, validation, and application. Read Unity objects and apply changes on the Editor main thread. Move expensive pure computation to an external worker when practical, using copied data and checking the source again before applying results. Otherwise split the work by elapsed time and operations, including checks inside the expensive inner loop. Yield between short batches so the Editor can process other work. A single blocking API call cannot yield or be stopped by a timer around it.
4. Give each unit a finite wall-clock budget and operation limit. Record the current unit, completed and expected counts, elapsed time, and the last successful checkpoint. Stop with a clearly incomplete result when a limit is reached. Resume from a verified checkpoint. Successful execution of a sample does not validate unchecked items.

Use `script eval` for small, bounded probes or data extraction. A file passed via `--file` runs with the same semantics as inline code. `--dry-run` checks compilation only. For reusable or heavy in-Editor work, prefer a registered asynchronous command. Check `cmd.CancellationToken` inside expensive loops, between batches and after each yield. Use a supported frame yield such as `await Task.Yield()` in a registered command, and keep cleanup brief in `finally`. Use the cancellation API for any Unity operation that exposes one. Review the specific effects and recovery route for files and scene changes.

When an eval needs more than one short slice, check `Unity.Pipeline.PipelineCancellation.ThrowIfCancellationRequested()` inside the bounded work and after each yield on versions that expose it, including 1.0.1. Keep the script's own elapsed-time and operation limits.

## Track the existing job after timeout

For work designed to run across frames, keep the job ID from `unity command ... --detach`. Use project-scoped `unity job status` or `unity job wait --timeout <seconds>` to follow it, and `unity job cancel` to request cancellation when needed. Detaching gives a job handle. The command can still run on the main thread.

In Pipeline 1.0.1, an eval can continue after its request times out or the terminal disconnects. The eval timeout is a wait limit. A detached job marked cancelled or timed out can still have work or side effects to reconcile, especially if the script ignores cancellation. Treat a missing reply as an unknown outcome. Pause additional heavy calls and writes to that Editor, and avoid submitting a duplicate. Check the same job, the tool's progress log, and the Editor log. Verify main-thread responsiveness with a short `editor status` probe when it can answer. Once the Editor responds, verify the scene and file state before resuming or retrying. If the Editor stays blocked, report the last confirmed progress and any risk to unsaved work before escalating recovery.

Eval telemetry, when enabled, records results after execution and writes them asynchronously. A missing completion record can support a timeline. Use independent progress and Editor evidence to distinguish running, interrupted, and unrecorded work.

## When to relax limits

Keep explicit targeting, finite budgets, verified completion, and the no-blind-retry rule. Tune batch size, candidate caps, and wall-clock limits for the specific tool and project once a representative worst-case run shows bounded work and a responsive Editor.

Before allowing a larger workload in a user's active Editor, verify that it finishes at the intended scale, cancellation during the heaviest phase actually stops work within the agreed budget, the next Editor command responds, and scene and file state match the expected outcome. Exercise normal completion, budget exhaustion and explicit cancellation on the intended Editor and Pipeline versions in isolation first. Include dense inputs, repeated values and missing matches for matching algorithms. Keep work with unbounded or uninterruptible sections isolated or external.

Revisit the timeout rule only if Unity documents a change for the relevant Pipeline and command and a reproduction shows that work has stopped, including post-timeout side effects. A version bump, a faster run, or a terminal job status alone is insufficient. Recheck when the relevant implementation, versions, or workload shape change.

[Pipeline script commands](https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/commands/scripts.html#script-eval) · [Writing commands and handling cancellation](https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/creating-commands.html#handling-cancellation) · [Editor observability](https://docs.unity3d.com/Packages/com.unity.pipeline@1.0/manual/commands/editor-lifecycle-and-observability.html)
