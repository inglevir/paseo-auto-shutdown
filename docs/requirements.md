# Requirements

[Home](../README.md) · English · [Русский](requirements_RU.md)

These are target behaviors, not claims about a released plugin. The [architecture](architecture.md)
explains the proposed implementation. The [decision log](decisions.md) records the trade-offs.

## R1. Scope and control

- Target only the Windows host of the selected Paseo daemon. Support both an interactive
  daemon and a daemon running as a Windows service. Target the current Paseo release.
- Assume one daemon per physical computer for now. Multiple clients can share it. Each
  daemon has its own switch; selecting another host must not transfer an activation.
- Show the host name even when off. Provide one switch at the bottom of the sidebar, status,
  time remaining when known and expandable reasons for waiting or blocking. No settings page.
- Warn about forced closure and possible data loss before activation. Shutdown is the only
  action. No sleep, hibernate or user-supplied command.

## R2. One-shot lifecycle

- Start off. Arm manually on the server for one shutdown. Keep activation in memory only.
  A plugin or daemon restart starts a new, disarmed instance. See R6 for the OS timer exception.
- While off, do not monitor agents or input, run idle timers or hold the computer awake.
- Closing or disconnecting a client does not disarm the plugin while the daemon keeps running.
  No client, external service, database, model call or telemetry is needed to decide.
- Turning the switch off stops monitoring and releases any sleep hold. During the Windows
  countdown, also request cancellation as specified in R6.

## R3. What blocks shutdown

Evaluate all projects and workspaces on the daemon, including hidden agents, existing work at
activation and work started by other clients. One active item is enough to block shutdown.

| Observation from Paseo | Effect |
| --- | --- |
| Initialization, generation or an actual model request, including a retry | Blocks, subject to R4 |
| A tool, command, subagent or reported background job still running | Blocks, even if the parent is idle or awaiting approval |
| Waiting for a running command to finish | Blocks |
| Only waiting for user input, approval, a quota reset or the next retry | Does not block when explicitly identifiable |
| Finished, failed or stopped with no other work | Does not block |
| A future schedule or a heartbeat waiting to fire | Does not block; its actual run does |
| Reliable `running` status without a more specific signal | Blocks, subject to R4 |
| Observation failed or is known to be incomplete | Inhibits shutdown under R5 |

A reported development server can block indefinitely. Do not scan the Windows process tree,
parse error messages or query providers directly. Unreported detached processes are outside
the guarantee. A pending permission is not evidence that all work for that agent has stopped.

## R4. Silent agents

For each `running` agent, count **60 minutes of continuous reliable observation** since the
last meaningful event, or since observation began if none was seen. Polls, metadata refreshes
and UI updates are not progress. Restart the observation window after a detected gap.

After an hour of silence, ignore that agent as a blocker only if no tool, subagent or background
job is active for it. This applies even to a model request that may still be open. Do not kill or
restart the agent. Count it again on renewed work. If it was the last blocker, start the normal
5-minute AI idle period at that point, not at the start of the silent hour.

## R5. Observation and eligibility

- On activation obtain a current snapshot. React to events immediately, reconcile every
  **5 minutes**, and check again before shutdown independently of the polling schedule.
- Require both **5 minutes of observed AI idle time** and **15 minutes without user input**.
  The clocks run concurrently. New activity resets only the corresponding clock and invalidates
  the previous shutdown deadline. All intervals are fixed.
- Credit Windows idle time before activation. Never credit unobserved AI idle time. If already
  idle, start the AI clock at the first reliable snapshot.
- Use the most recent input across all active interactive Windows sessions, including console
  and RDP. Viewing Paseo from another device is not Windows input on the host. A task launched
  remotely still counts as AI work.
- If required data cannot be trusted, block shutdown, discard the countdown and show why.
  Recover automatically with fresh observations. A detected gap is not a silent agent.
- A short task entirely missed between snapshots can shorten the actual idle interval. This
  accepted limitation does not waive the final check or allow ignoring a known monitoring fault.

## R6. The last minute

Windows must start its **60-second** shutdown countdown one minute before the later deadline
in R5. The warning appears on the daemon host. That minute is included in the wait.

Keep monitoring. On new work, input, OFF or loss of reliable data, immediately try to abort the
shutdown initiated by this plugin. Recheck before expiry while cancellation is still possible.
A user can also abort on the host with `shutdown /a`. Do not claim success if cancellation fails.

**Windows owns the pending shutdown.** A crash, restart or late cancellation can still result
in forced closure. A successful check cannot prevent work from starting immediately afterward.

## R7. Automatic sleep — last implementation phase

After the rest works, prevent automatic sleep during work and the countdown, only while armed.
Do not change the power plan, keep the display on or prevent manual sleep. Release the hold on
deactivation or process exit, including a crash. Revisit the mechanism before
implementing it. This phase does not defer the Windows input checks in R5.

## Acceptance scenarios

Use a simulated clock and a substitute for the Windows shutdown action. These checks do not
require powering off a real computer. Unless specified, the user idle condition is satisfied.

| Scenario | Expected result |
| --- | --- |
| Already idle for an hour when armed at 22:00 | First reliable snapshot at 22:00: no shutdown before 22:05 |
| One agent awaits approval, another runs tests; GUI closes | Tests still block; after they finish, approval alone does not |
| A reported server started before activation; parent is idle | Blocks for as long as it runs, even beyond an hour |
| Only a known retry delay remains; retry starts during countdown | Delay does not block; the request invalidates the countdown |
| Last agent goes silent at 21:00 with no independent work | Stops blocking at 22:00; earliest shutdown 22:05 |
| Observation fails at minute 59 of silence | Block; after recovery require a new full hour of silence |
| Service sees recent RDP input but no console input | Use the RDP input; if session data is unavailable, block |
| Input or OFF arrives during the final minute | Attempt immediate cancellation; OFF also disarms |
| Plugin crashes after Windows accepts the timer | The OS timer may finish; restarting the plugin shows no restored activation |
| Two distinct hosts; client switches from one to the other | Neither activation nor shutdown moves to the other machine |
