---
name: multiplexer
description: "Open panes or tabs and inspect or control other panes, tabs, or sessions in the active terminal multiplexer (tmux, Rex, Herdr/hc). Use when the user asks to check, open, split, message, or manage another pane, tab, or session. Do not use merely because a task could run in the background or in parallel."
---

# Multiplexer

`{baseDir}` is the directory of this `SKILL.md`.

## 1. Detect the active multiplexer

Check the environment first. Inner multiplexer wins: `TMUX` -> `REX_BLOCK` -> `HC_TERMINAL_ID` -> `HERDR_ENV`.

```sh
printf 'MULTIPLEXER=%s TMUX=%s TMUX_PANE=%s REX_BLOCK=%s HC_TERMINAL_ID=%s HERDR_ENV=%s\n' \
  "${MULTIPLEXER:-}" "${TMUX:-}" "${TMUX_PANE:-}" "${REX_BLOCK:-}" "${HC_TERMINAL_ID:-}" "${HERDR_ENV:-}"
```

If `TMUX`, `REX_BLOCK`, `HC_TERMINAL_ID`, and `HERDR_ENV` are all empty and `MULTIPLEXER` is unset, tell the user you are not inside a known multiplexer and stop. Even with a custom `MULTIPLEXER` set, step 3 (inspect, read, send input) still requires one of the four backend env vars.

## 2. Open a side pane or tab

When `MULTIPLEXER` is set, use it directly. Otherwise use `harness place` if `harness` is on `PATH`, or fall back to the active backend in step 3:

```sh
$MULTIPLEXER side -- <argv...>          # new pane beside you, keep focus
$MULTIPLEXER side --focus -- <argv...>  # new pane beside you, move focus
$MULTIPLEXER tab -- <argv...>           # new tab, keep focus
```

The command starts in `$PWD`, and the pane closes when it exits. Prefix `<argv...>` with `env VAR=val` for any caller env var the program needs.

## 3. Inspect, read, send input, or arrange panes

Use the backend matching the first non-empty env var from step 1:

- **`TMUX` set:** use `tmux` directly:
  - Open pane or tab: `tmux split-window -h [-d] [-t "$TMUX_PANE"] -c "$PWD" -- <argv...>` or `tmux new-window [-d] -c "$PWD" -- <argv...>` (omit `-d` to focus; wrap a single-word `<argv...>` with `env --` so tmux does not pass it to `sh -c`)
  - List panes: `tmux list-panes -a -F '#{session_name}:#{window_index}.#{pane_index} #{pane_id} #{pane_current_command} #{pane_current_path}'`
  - Read pane: `tmux capture-pane -p -t <pane> -S -200` (omit `-S` for alternate-screen TUIs)
  - Send text: `tmux send-keys -t <pane> -l -- <text>` then `tmux send-keys -t <pane> Enter`
  - Kill pane: `tmux kill-pane -t <pane>`
- **`REX_BLOCK` set:** read `{baseDir}/../rex/SKILL.md` if present, or run `rex skill show`.
- **`HC_TERMINAL_ID` or `HERDR_ENV` set:** read `{baseDir}/../herdr/SKILL.md` if present, or inspect `hc --help` / `herdr --help`. Always check `HC_TERMINAL_ID` before `HERDR_ENV` (a stale `HERDR_ENV=1` can linger inside `hc`).

## Safety

- Never kill, close, or send input to panes, tabs, or sessions you did not create unless the user explicitly asked.
- Never stop or restart the multiplexer server unless the user explicitly asked.
