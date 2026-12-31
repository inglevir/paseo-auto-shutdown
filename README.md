# Paseo Auto Shutdown

English · [Русский](README_RU.md)

Paseo Auto Shutdown is a planned plugin for [Paseo](https://paseo.sh/). Its goal is to let you
start several AI tasks, go to bed, and have your computer shut down once no agent can make
further progress on its own.

## Why a timer isn't enough

You rarely know when the last agent will finish. A shutdown timer set too early can interrupt
work. Set it too late, and the computer may spend hours doing nothing. A task can also remain
unfinished all night simply because an agent needs your approval.

## How it should work

Turn on auto shutdown for the night. The plugin will monitor all agents managed by the local
Paseo daemon across projects and workspaces. As long as the daemon is running, you won't
need to keep a client connected.

For example, one agent is waiting for permission while another is running tests. The computer
should stay on until the tests finish. If the only thing left is your decision, the shutdown
countdown should begin. **Waiting for your input is not active work.**

If work resumes, the countdown resets. Before shutting down, the plugin will check again that
no work is running. If it can't verify that, the computer stays on.
