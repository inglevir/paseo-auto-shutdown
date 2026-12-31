# Decision log

[Home](../README.md) · English · [Русский](decisions_RU.md)

These decisions explain the [requirements](requirements.md) and [architecture](architecture.md).
The numbers match in both languages. A decision sets a design direction, not a claim of tested
support. Later entries refine earlier ones. D18 and D20 identify choices to revisit.

## Host and controls

### D01. Shut down the daemon host

**Choose:** a standalone plugin for Windows hosts only. A desktop, mobile or web client controls
its selected daemon. Do not target the client computer or broadcast to every connected host.
The user may go offline with a phone while work continues on a laptop. Supporting Linux and macOS
would add platform work outside the intended use case.

### D02. Arm once

**Choose:** manual activation in server memory, initially off. No monitoring when off and no
restoration after restart. A persistent preference could unexpectedly power off the machine on
a different day. Closing the client is not disarming. D15 explains the separate OS timer.

### D03. One switch, no settings page

**Choose:** a sidebar footer switch with the actual host name, status, countdown and details
about blockers. Prefer fixed intervals over a configurable control panel. Naming the machine
even when off helps prevent mistakes when switching hosts.

## Power and timing

### D04. Prevent automatic sleep only while armed

**Choose:** hold the system awake during work and countdown. A shutdown-only timer cannot help
if the machine sleeps mid-build. A permanent keep-awake mode would change normal behavior.
Do not hold the display on or override manual sleep. D18 defers implementation.

### D05. Forced shutdown, no other power actions

**Choose:** force applications to close so an unattended program cannot veto shutdown all night.
Warn users about unsaved work. Reject graceful-only shutdown and a menu of sleep, hibernate or
custom commands. This is a shutdown plugin, not a general power manager.

### D06. Require both AI and human inactivity

**Choose:** 5 minutes of observed AI idle time and 15 minutes without user input on the host.
AI idle alone could interrupt someone still working. Merely checking Paseo from a phone should
not postpone shutdown. The clocks run independently; see D16 for sessions and D21 for timing.

## What counts as work

### D07. Distinguish waiting for a person from waiting for a result

**Choose:** a question or approval alone does not block shutdown. A running command, tool or
subagent does. Treating every unfinished conversation as work would keep the host on overnight;
treating every permission prompt as proof of idleness could interrupt a parallel build.

### D08. Count attempts, not retry delays

**Choose:** an actual request blocks shutdown, including a retry. A known wait for quota or a
network retry does not. Waiting for every possible automatic recovery could take hours. The
ordinary idle interval already covers brief pauses. D13 covers ambiguous provider signals.

### D09. Count current work, not future triggers

**Choose:** count a schedule or heartbeat when it runs, not while it waits. Otherwise a recurring
trigger could keep the host on forever. Do not promise that scheduled jobs will run after power
is turned off. Verify how the provider reports the transition from queued to executing.

### D10. Bound how long a silent agent can block

**Choose:** 60 minutes rather than the proposed 30 minutes or indefinite trust in `running`.
This gives slow models time to respond without letting a stalled request hold the host all night.
Only change the shutdown decision, never terminate the agent. D19 defines the evidence required.

### D11. Observe background work through Paseo

**Choose:** use work the daemon reports, even if the parent is idle. A reported development
server can block indefinitely. Do not reconstruct a Windows process tree: detached processes
may not be attributable, especially if launched before activation. A process outside Paseo's
view is different from a failed attempt to read Paseo's data.

### D12. Combine events and snapshots

**Choose:** initial snapshot, immediate events, reconciliation every 5 minutes instead of every
30 seconds, and a separate final check. Polling alone reacts late; events alone may be lost.
A known observation failure blocks shutdown and invalidates the countdown. D14 covers undetected
loss.

## Observation limits and platform choices

### D13. Trust structured provider signals

**Choose:** rely on Paseo rather than matching error strings or integrating directly with each
provider. If monitoring is healthy and `running` is the only signal, count it as work subject
to D19. An unrecognized wait may keep the host on longer. Add complexity only if actual failures
justify it.

### D14. Accept missed short tasks

**Choose:** keep the monitoring model in D12. Do not shorten the polling interval or add a
second reconstruction algorithm based on historical timestamps. If a task starts and finishes
between polls and both events are lost, the observed idle period can exceed the real one.
This does not permit ignoring a detected monitoring gap or skipping the final check.

### D15. Give Windows the final minute

**Choose:** start the native countdown, preferably `shutdown /s /t 60`. This uses a familiar
warning and permits manual cancellation with `shutdown /a`. A plugin-owned countdown followed
by immediate shutdown would stop on a plugin crash, but would need its own warning mechanism.
With the chosen option Windows can still shut down after a crash. While alive, the plugin must
keep checking for reasons to abort its request.

### D16. Include all active interactive Windows sessions

**Choose:** use the latest input across console and RDP sessions, not just the daemon's session.
A Windows service may not share a session with the person using the computer. Reject a blanket
veto for every additional signed-in user: connection alone is not activity. Missing necessary
input data must block shutdown.

### D17. Target current Paseo

**Choose:** use the current official plugin and SDK interfaces. Do not maintain a second path
through older CLIs. The primary deployment stays up to date. Verify the daemon's capabilities
without a client connected and document the version actually tested before release.

### D18. Defer the sleep hold; mechanism provisional

**Choose the order now:** implement sleep prevention last, after shutdown works. The primary
machine does not normally sleep automatically. This does not postpone input monitoring.
**Revisit the mechanism:** try direct Windows API access from Node.js first. A temporary
PowerShell helper avoids native dependencies but adds a child process whose lifetime must be
managed. No library has been selected.

### D19. Measure silence only while observation is reliable

**Choose:** count from the last meaningful event or the start of reliable observation. Restart
after a detected gap. Polls and UI refreshes are not progress. Even a genuine, slow model request
can be discounted after an hour without events; this risk is accepted. An active tool, subagent
or background job still blocks. If the last blocker clears, the ordinary 5-minute wait follows.

### D20. One daemon per computer — provisional

**Choose for simplicity:** one daemon with multiple clients. Local project filters can keep
people's sidebars separate while every agent on the daemon still counts. Filters are not access
controls. Do not detect or coordinate a second daemon for now. Its work would be invisible;
revisit detection or coordination before supporting that deployment.

### D21. Use the later deadline

**Choose:** wait for both clocks in D06 to expire, without adding their durations together.
Start the Windows countdown 60 seconds before the later deadline, not another minute afterward.
At activation credit past Windows inactivity, but never backdate AI idle time before the first
reliable snapshot. This preserves a full observation window even when arming an idle machine.
