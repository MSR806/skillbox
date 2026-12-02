---
name: herdr-live-processes
description: Use when starting live servers, watchers, workers, or long-running scripts inside herdr-app (HC_TERMINAL_ID is set); runs them in a visible pane beside the caller with hc, preserves project context and focus, and verifies readiness.
---

# Herdr Live Processes

Run persistent processes in their own herdr-app pane so they stay visible, controllable, and in the current project. herdr-core's `hc` runs the terminal; labels put it in the caller's tab.

## Before Starting

Check that you are inside herdr-app:

```bash
test -n "${HC_TERMINAL_ID:-}"
```

If this fails, say that Herdr is unavailable and stop. `hc --skill` is the full, current manual; read it when something here is not enough. Ignore `HERDR_ENV` and the `herdr` CLI: they belong to the older Herdr TUI.

Read the caller's space and tab from its labels:

```bash
hc get "$HC_TERMINAL_ID"
```

Use `.labels["herdr.space"]` and `.labels["herdr.tab"]`. Keep the process in that space and tab unless the user asks for another place.

## Start the Process

Pick a short unique name (`a-z 0-9 - _`, at most 32), such as `web` or `worker`. Check `hc ls` so it doesn't clash with a live terminal.

```bash
hc run --bg --name web --outlive-parent --cwd "$PWD" \
  --label herdr.space=<space-id> --label herdr.tab=<tab-id> \
  -- <command> <args...>
```

- The labels make it a new pane in the caller's tab. Focus stays with the caller.
- `--outlive-parent` keeps it running after you exit, like a pane the user opened.
- Pass a whole shell line as one quoted argument: `-- "cd app && bun dev"`.
- Pass non-secret overrides inline (`"PORT=3001 bun dev"`). Prefer inherited credentials. Never print secret values.

## Verify Readiness

When the exact ready text is known and stable, wait for it:

```bash
hc wait web --output "<ready-text>" --timeout 120
```

It matches only output printed after the wait starts, so run it straight after `hc run`. Don't guess ready text from framework conventions. A timeout is inconclusive: read the output before deciding.

```bash
hc read web --lines 80
```

Then verify independently:

- HTTP server: take the URL from the output and call it or its health endpoint. Don't assume a host or port.
- Worker, watcher, or script: `hc get web` (state, exit code) and recent output.
- On failure, read the output and fix the cause instead of starting more panes.

Report the terminal name, its address (`t…`), the command's status, and the URL or readiness signal.

## Stop, Restart, or Remove

```bash
hc kill web && hc rm web    # stop it and close its pane
```

To restart, stop it as above, then run the same `hc run` again and verify readiness again. To let it shut down gracefully first, send `hc keys web ctrl+c`, then `hc wait web`; the terminal usually ends with its program, so still `hc rm` it before running again.

You get a note when a process you started exits (`<hc>t7 web exited …`). Treat an unexpected one as a crash: `hc read` its last lines and report them. Remove only panes created for this task, and only when cleanup is requested.

## Rules

- Never sleep or poll for readiness: use `hc wait`, one per tool call.
- Don't create a space or tab unless asked (`herdr-app --skill` covers that).
- Don't steal focus while starting background work.
- Don't expose credentials in commands, output, or summaries.
- Don't report success until readiness is verified.
