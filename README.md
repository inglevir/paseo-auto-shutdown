# Paseo Auto Shutdown

English · [Русский](README_RU.md)

Start a few AI tasks in [Paseo](https://paseo.sh/), turn on auto shutdown for the night, and
close the app. The goal is to **shut down the Windows computer running the Paseo daemon**
when both the agents and the people using that computer are idle. A remote phone or PC is
just a controller.

**Status: design only.** This repository describes the planned plugin. There is no release to
install yet.

## Why not just set a timer?

You don't know when the last test will finish. One agent might still be running a build while
another needs your approval. The build should keep the computer on. An unanswered question
shouldn't keep it on all night.

The plugin will watch all work reported by the selected daemon, including workspaces hidden
by your sidebar filters. As long as the daemon is running, no client needs to stay connected.
If the plugin can't verify activity, it won't start a shutdown.

## What an evening looks like

1. Check the computer name in the sidebar and enable auto shutdown for this session.
2. The plugin waits for **5 minutes without observed AI work** and **15 minutes without
   user input** across the host's interactive Windows sessions, including Remote Desktop.
   The two clocks run in parallel.
3. Windows handles the final 60 seconds. If work or input resumes, the plugin must try to
   cancel the pending shutdown. You can also cancel it on the host with `shutdown /a`.

For example, you leave at 22:30. Tests finish at 23:00 and the only remaining agent needs
permission. Windows starts its countdown at 23:04 and shuts down at 23:05, unless cancelled.

> **Save your work first.** Shutdown forcibly closes applications and can discard unsaved
> changes for any user. Once Windows accepts the countdown, it can finish even if the plugin
> or daemon stops. Closing the Paseo app is not a way to cancel it.

## Limits worth knowing

- Windows hosts only. The initial design assumes one daemon per computer, with any number
  of clients. It cannot see tasks owned by another daemon or processes Paseo doesn't report.
- A reported background job can keep the host on indefinitely. A model silent for an hour
  with no other reported work can stop blocking shutdown, even if its request is still open.
- Future schedules and known retry delays do not keep the host on. A running task does.
- Preventing automatic sleep is planned last. Until then, Windows sleep settings still apply.

## Documentation

- [Requirements](docs/requirements.md) — what counts as activity and how to check the behavior.
- [Architecture](docs/architecture.md) — server lifecycle, timing, Windows integration and failures.
- [Decisions](docs/decisions.md) — alternatives, trade-offs and choices to revisit.
