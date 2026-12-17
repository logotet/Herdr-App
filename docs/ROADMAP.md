# Herdr App roadmap

Status as of 2026-10-07. Read [`AGENTS.md`](../AGENTS.md) for how to work in this repo; this
file says *what* to work on next. Update the status here in the same commit that changes it.

## Goal

A mobile-first UI for herdr: see which of 6–7 Claude Code / Copilot CLI agents needs you, open
one pane at a time, swipe between agents, answer from a native prompt box. It is not a mirror of
the desktop TUI.

## System

| Part | Where | What it does |
|---|---|---|
| herdr | Work PC, native Windows (0.8.0-preview) | Runs the agents. NDJSON API over a named pipe. |
| herdr-bridge | `C:\Users\VladimirVasilev\projects\herdr-bridge` (Python, uv) | Talks to the herdr pipe and `herdr terminal session observe/control`; serves a token-protected WebSocket. Runs as the hidden logon task `herdr-bridge`. Wire protocol: `PROTOCOL.md` in that repo. |
| Herdr App | this repo (Compose Multiplatform, Android only, minSdk 34) | Agent list, live pane view on the vendored Termux terminal, history, prompt box. |

Network: the phone reaches the bridge at `ws://192.168.0.102:8787` on the LAN, or remotely over
Tailscale via a home-lab subnet router. The PC itself has no Tailscale. Never bind `0.0.0.0`.

Working rule from the owner: **stop after each phase or feature for review** before starting the
next one.

## Done

- **Phase 0, bridge:** named-pipe client, event subscription with resync, pane stream
  subprocesses, WebSocket server with token auth, QR pairing, logon task, tests against a fake
  herdr. LAN bind with rebind after network drops.
- **Phase 1, app core:** pairing (QR and manual), agent list grouped by workspace with status
  badges and blocked first, live pane on the Termux emulator, take/release control, extra-keys
  bar, swipe between agents.
- **Connectivity:** direct LAN and remote via Tailscale, both verified on the phone.
- **Scrolling and input:** local History mode (`pane.read`, 1000 rows, rewrapped to phone
  width), native prompt box (Enter submits, long-press send adds a newline, sent with
  `pane.send_input` without taking control).
- **Polish:** one connection across activity recreation and reconnects; gesture direction lock;
  no agent paging while History is open; deliberate pull to open History; wide panes fit to the
  phone width with pinch/double-tap zoom and pan, paging past the pan edge; stream restart on a
  missing frame; one resize after the grid settles; flag for a pane scrolled back on the PC;
  tokens kept out of backups.
- **Refactor:** `data`/`domain`/`ui` layering, ViewModels, NavHost (see `AGENTS.md`).

## Now

1. **Commit the bridge pane-size change.** Uncommitted in herdr-bridge but deployed:
   `state.py` (`pane_sizes()`, `pane_size()`, `pane_sizes` in the snapshot), `server.py`
   (`_observe_dims`, `sync_observe_sizes` after each snapshot broadcast), `PROTOCOL.md`, test
   `test_observe_uses_pc_pane_size`. Reason: `herdr terminal session observe` crops frames to the
   requested cols/rows instead of reflowing, so the bridge must observe at the real PC pane size
   (`session.snapshot.layouts[].panes[].rect`).
2. **Test the polish round on the physical phone.** So far it has only been verified on the
   emulator: fit-to-width, zoom/pan, edge paging, History pull, no paging in History.

## Backlog of small fixes

- Host and token fields are multi-line; make them single-line and mask the token.
- After control is released the PC pane stays at the phone size until the PC redraws. The bridge
  should restore the PC size on release.
- Optional History font that fits the PC width (Claude hard-wraps at PC width, so rewrapped
  history lines are ragged).
- The ExtraKeys Ctrl toggle does not apply to the soft keyboard.
- Known limits, not bugs: alt-screen apps (Copilot CLI) have no herdr scrollback; the app
  disconnects when backgrounded until Phase 2 adds the foreground service.

## Phase 2: attention and control

1. **Foreground service and notifications** (do first; biggest UX gain). A foreground service
   keeps the WebSocket open (no FCM). Android 14+ needs a declared `foregroundServiceType`
   (`specialUse` or `remoteMessaging`). Notify when an agent goes to blocked or done, with
   actions Open (deep link to the pane) and Approve. One notification channel per host.
2. **Agent management.** Start an agent, create a workspace or worktree, close or kill a pane,
   rename. Uses herdr `agent.start`, `workspace.create`, `worktree.create`, `pane.close`; check
   the bridge protocol and ask before adding ops.
3. **Snippets.** Saved prompts and macros stored locally, insert into or send from the prompt
   box. Voice input already works through the keyboard, so no SpeechRecognizer unless asked.

## Phase 3: extras

1. **Diff viewer.** Bridge `diff_request` runs `git diff` in the pane's `foreground_cwd`; app
   shows a per-file unified diff with colours.
2. **Home-screen widget.** Glance widget with counts per status and the blocked list; tap opens
   the agent.
3. **Multi-host and large screens.** Combined agent list across PCs, host switcher, landscape
   and foldable layout with the list and pane side by side.
4. **Voice.** Speak agent output and take spoken replies, also with the screen off. Assessed on
   2026-10-09, not started. Speaking is cheap (Android's built-in text to speech, from the
   existing background service). The hard parts are knowing *what* to speak (the app gets a
   terminal screen, not the agent's answer) and listening without weighing the app down. Build
   it in stages, each useful alone:
   1. Spoken announcements from data the app already has ("Claude in Wdk_Android is waiting").
      No bridge change, no microphone.
   2. Reply from the notification with Android's own reply field, which also gives voice reply
      on a watch or in a car. No microphone permission.
   3. Read the agent's real last message: a Claude Code hook hands it to the bridge, which sends
      it on. Needs a hook script on the PC, a new bridge message and a protocol change. Scraping
      the terminal text instead is fragile; do not start there.
   4. Spoken replies: turn-based (listen for a few seconds after the app speaks) or started by a
      headset button. Needs the microphone permission and two more foreground-service types.
      Read every reply back and confirm before sending: a misheard "yes" could approve a
      destructive command. Prototype on the phone first; recognition with the screen off varies
      by manufacturer.

   Rules for all stages: voice is a separate session the user starts and stops, so the app is
   unchanged while it is off; a wake lock only during that session; no always-on wake word (it
   needs the microphone open permanently and a hotword engine).

## Release

READMEs with setup (network, bridge install, pairing), GitHub releases with a signed APK and the
bridge wheel. Both repos are Apache-2.0. Possible later item: TLS instead of plain `ws://`.

## Facts worth knowing before you start

- herdr observe frames are cropped to the requested size, not reflowed. Real pane sizes are only
  in `session.snapshot` layouts; `pane.get` has no width and `layout.export` has no sizes.
- Control mode resizes the real PTY. Only one input owner at a time.
- `pane.send_input {pane_id, text, keys: ["enter"]}` submits a multi-line prompt.
- `pane.read` with `recent_unwrapped` and `ansi` is capped at 1000 rows.
- herdr cannot run nested inside its own panes.
- On Windows `HERDR_SOCKET_PATH` is a marker file; the pipe is `\\.\pipe\` plus that path.
- Bridge config and token: `%APPDATA%\herdr-bridge\config.toml`; log `bridge.log` next to it.
  Never log or print the token.
- adb: `$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe`; `scripts/` has a run-on-phone
  script. Pull screenshots with `screencap` + `pull`, not `exec-out` redirection in PowerShell.
