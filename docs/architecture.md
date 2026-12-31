# Architecture

[Home](../README.md) · English · [Русский](architecture_RU.md)

This design implements the [requirements](requirements.md) in a standalone Paseo plugin.
The [decision log](decisions.md) records which choices are provisional. API names below are
integration points to verify, not a claim that a particular release has passed testing.

## Ownership and data flow

The server side of the plugin owns one controller per daemon. It runs on the Windows host,
not on a machine picked by a client. No extra permanent service or Paseo fork is needed.

```text
Desktop / mobile / web
  sidebar: arm, disarm, inspect status
                    | RPC and status subscription
                    v
Windows host of the selected Paseo daemon
  Paseo SDK -> activity monitor -> activity policy ---+
                                                     v
  Windows session input -----------------------> controller -> Windows shutdown / abort
                                                     |
                                                     +-------> sleep hold (last phase)
```

**Client.** Use a React Native sidebar footer item. Display the machine name supplied by the
server, not a client alias. Bind commands and status to the selected host. Losing a subscription
means the client no longer knows the state; it does not mean the server switched off. Reconnect
to the current state, not the last switch value stored by the client.

**Server.** Use TypeScript on Node.js and the public [Plugin API](https://paseo.sh/docs/reference/plugins.md).
The proposed control surface is an explicit arm/disarm request and a read-only status stream.
Keep power controls under the default `daemon.manage` permission. Do not accept a target machine,
command line or executable path from the client. Check caller permissions on control requests;
use the server-lifetime `server.paseo` interface for autonomous monitoring, not a client's RPC
context. Only a running daemon can continue monitoring after all clients leave.

## Observing work

The monitor collects facts; the policy decides whether they block shutdown. The controller
owns time and side effects. Keep these responsibilities separate so tests can substitute
observations, a clock and a Windows adapter without executing a shutdown.

1. On activation subscribe and obtain a complete initial view. Prefer subscriptions that
   supply a snapshot. Include all pages, background workspaces and hidden agents. Apply live
   changes without letting an older snapshot overwrite a newer event.
2. Track agent turns, requests for permission, running tools, Paseo child agents, provider
   subagents and background jobs separately. A parent can finish while its children run.
   Consult the [SDK](https://paseo.sh/docs/reference/sdk.md) for `pendingPermissions`,
   `providerSubagents` and `backgroundWork`; availability can vary by provider.
3. Reconcile every 5 minutes, independently of event handling and deadline checks. The
   [event stream](https://paseo.sh/docs/sdk/providers-and-events.md) is not a durable history.
   A missed start and finish may leave no evidence. Do not reconstruct activity from prose.
4. On a detected gap, unreadable required data or incomplete enumeration, invalidate the
   countdown. Recover from a fresh snapshot and restart continuous observation. A known gap
   differs from a process that Paseo never tracked at all.

### Classification order

- **Unknown:** a required observation failed. Do not interpret an empty partial result as idle.
- **Independent work:** a running tool, command, subagent or reported background job blocks
  shutdown regardless of the parent status. A registered job has no maximum duration.
- **Agent activity:** distinguish explicit waiting from actual work using structured signals.
  An otherwise unclassified `running` agent counts as active. Apply the per-agent silence
  rule in R4 only under continuous reliable observation. The rule does not stop the agent.
- **Idle:** only when nothing still blocks. Set the AI idle start once on entry, not again on
  every poll. When activity resumes discard it. Never use a workspace filter as a work filter.

## Timing and transitions

Let `A` be the start of observed AI idle time and `U` the most recent reliable input time
across interactive Windows sessions. Both are instants on the same timeline. If already idle
at activation, `A` is the first reliable snapshot; `U` may precede activation.

```text
shutdownAt = max(A + 5 min, U + 15 min)
startWindowsTimerAt = shutdownAt - 60 s
```

While work is running there is no AI idle deadline. When input changes, update only `U`.
Invalidate any pending action based on the old deadline. Use elapsed time for durations and
recheck observations after a suspended or delayed timer rather than blindly executing it.

| AI becomes idle | Last input | Start Windows timer | Planned shutdown |
| --- | --- | --- | --- |
| 23:00 | 22:30 | 23:04 | 23:05 |
| 23:00 | 23:00 | 23:14 | 23:15 |
| 23:00 | 23:10 | 23:24 | 23:25 |

### Controller model

The following are proposed internal states. A pending Windows shutdown is an external fact,
not a timer the controller can remove simply by discarding its state.

| State | Behavior and exit |
| --- | --- |
| `OFF` | No monitoring. Arm starts observation; do not assume idle before a complete snapshot. |
| `MONITORING` | Work blocks shutdown. When the last blocker clears, compute the deadline. |
| `COUNTDOWN` | Track both clocks. At the warning point refresh facts and verify the deadline is still valid. |
| `WINDOWS_PENDING` | Windows accepted the timer. Monitor for invalidation and recheck before expiry. |
| `BLOCKED` | Explain missing evidence. Resume from a fresh view when monitoring recovers. |
| `ERROR` | Report a failed OS operation, including uncertainty about a pending shutdown. |

Serialize changes to the controller. A new activation, OFF, new work or input must invalidate
obsolete callbacks and in-flight decisions. A manual OFF during the system countdown requests
cancellation before cleanup. A successful automatic cancellation on new activity keeps the
mode armed for a future deadline. Never restore an activation from disk.

## Windows boundary

### User input

A service can run in Session 0. [GetLastInputInfo](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getlastinputinfo)
only describes the caller's session. Instead, evaluate console and RDP sessions on the daemon
host. Candidate APIs are [WTSEnumerateSessionsW](https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsenumeratesessionsw)
and [WTSQuerySessionInformationW](https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsquerysessioninformationw).
Check the service account's query permissions and the validity of per-session timestamps.
A failed enumeration is not evidence that nobody is logged in. Check input independently of
the 5-minute agent poll, including during the system countdown.

### Shutdown and cancellation

At the warning point, check that the host, activation, monitoring and calculated deadline are
still valid. **Do not wait for both full idle intervals before starting the OS timer.** The
last minute is already included. The preferred Windows operation is `shutdown /s /t 60` or an
equivalent local API call. A positive timeout implies forced closure, as documented by
[Microsoft](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/shutdown).

Only enter `WINDOWS_PENDING` after Windows accepts the request. Continue observing and perform
a separate final check early enough to request cancellation. On invalidation, try `shutdown /a`
only for a shutdown this instance successfully scheduled and still believes is pending. A
rejected start does not authorize aborting someone else's shutdown. Cancellation is system-wide,
not scoped to a request ID. Never report a failed abort as a cancelled shutdown.

Windows does not wait for a final approval from Paseo. No check is atomic with new work or user
input. A crash or restart clears plugin state but not the Windows timer. That risk is inherent
in the chosen design.

### Sleep hold — deferred

First evaluate a direct Windows power request from Node.js. Release it on disarm or process exit.
A temporary PowerShell helper tied to the parent is the alternative, not a required service.
Revisit native dependency support, process lifetime, manual sleep and resume, battery operation
and [Modern Standby limits](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-powersetrequest)
when the shutdown flow works.

## What still needs validation

- Verify monitoring without a connected client on the actual daemon, both interactively and
  as a service. Check provider support for pre-existing jobs, nested agents, an approval during
  tool execution, retries before the first token and queued messages crossing into execution.
- Exercise console switching, locked and disconnected sessions, no signed-in user and missing
  permissions. Establish how to distinguish valid inactivity from missing timestamps.
- Check Windows warning visibility across sessions, cancellation latency and manual cancellation
  outside Paseo. Define recovery if another program replaces a pending shutdown or the host
  resumes after a deadline. Test the controller against simulated OS outcomes first.
