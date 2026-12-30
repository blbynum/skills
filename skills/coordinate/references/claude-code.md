# Claude Code

What the coordinate skill needs to know when it runs in Claude Code: the
kinds of worker, how to start, continue, and stop each one, how a result
arrives, and what workers share. Read it before step 3 of the workflow.
Nothing here applies in another harness.

## Which worker

Use a subagent. Use a separate session only when one of the rows below
calls for it.

| Worker | Use it when | Writers are isolated | The result arrives |
|---|---|---|---|
| Subagent (the `Agent` tool; `Task` in older CLI versions) | The task ends inside this session. This is the default. | Only if the call passes `isolation: "worktree"`, in a git repository | As a completion notification with the subagent's final report |
| Session from the desktop app's start tool (`mcp__ccd_session__start_session`) | The user asked for sessions, or the task has its own branch or pull request, or the user will open and steer it | In its own worktree when the tool is told so | As a note when the session ends a turn |
| Background session from the shell (`claude --bg`) | The task must outlast this session and the desktop tool is absent | Automatic in a git repository; none outside one | Not sent to you: you read its state |

Do not use agent teams for this skill. They are experimental and off by
default, they do not isolate teammates in worktrees, and they do not run
in the desktop app or in `claude -p`. A dynamic workflow is for a scripted
run that the user asked for by name, not for a batch that you coordinate
turn by turn.

## Which rules a worker already has

Do not restate a rule from a cell that says "yes".

| Worker | Base rules: the system prompt of Claude Code | Instruction files: `CLAUDE.md` and rules, of the user and the project |
|---|---|---|
| Session, from the desktop app or from `claude --bg` | Yes | Yes, for the directory that it runs in |
| Fork (a subagent of type `fork`) | Yes, and all of this conversation | Yes |
| `general-purpose` or custom subagent | No. It gets a prompt of its own. | Yes, unless its definition sets `omitClaudeMd` |
| `Explore`, `Plan`, or `web-fetch` subagent | No. It gets a prompt of its own. | No |

If a cell says "no" and the task needs a rule from there, write that one
rule in the brief. Give it the same limits that it has at its source, and
do not add to them.

## Subagents

- A subagent starts with a fresh context. It gets your brief and nothing
  of this conversation: not the skills you loaded, not the files you read.
- A subagent can load a skill by itself. To make a worker use one, name
  the skill in the brief.
- In an interactive session, a subagent runs in the background. You do not
  wait for it, and its report comes as a notification in a later turn. Do
  not report its result before that notification. In `claude -p` you can
  wait for it in the same turn.
- Subagents of one session share the session's scratch directory and its
  working directory. Give each worker its own subdirectory by name. Two
  workers that write `report.txt` or `out/` in the shared directory
  overwrite each other.
- Subagents also share the one browser pane. Treat it as a tool with one
  instance.
- To continue a subagent that returned, send it a message with
  `SendMessage` and its agent id. `Explore` and `Plan` agents can end
  without an id to continue.
- A subagent can start subagents, to three layers below the main
  conversation. Tell a worker not to start workers unless its task needs
  that: each layer multiplies the cost.
- A subagent inherits your model unless the call names a model alias. For
  a mechanical or read-only task, name a cheaper one.
- For a subagent that writes in a git repository while another worker
  writes, pass `isolation: "worktree"`. The worktree starts from the
  default branch, not from your uncommitted state, so commit first what
  the worker needs.

## Sessions from the desktop app

- Start one only when the user asked for separate sessions or told you to
  start that piece. For work that you propose yourself, the tool shows a
  card and the user starts it.
- Write the brief as for any worker. A fresh session knows nothing of this
  conversation.
- One session writes each set of files. Give a session that writes its own
  worktree.
- A session's note quotes its report. Check the branch or the files before
  you call its work done. Work in a worktree is on that session's branch
  and is not in this checkout until the user has it merged.
- An approval that a session waits for is given in that session, by the
  user. You cannot give it from here.

## Background sessions from the shell

This feature is a research preview. Run these in the directory of the
task:

| Action | Command |
|---|---|
| Start | `claude --bg --name <name> "<brief>"` |
| List, with state | `claude agents --json --all` |
| Read recent output | `claude logs <id-or-name>` |
| Continue | `claude --resume <session-id> --bg "<message>"` |
| Stop (keeps the conversation) | `claude stop <id>` |

- The `state` field is one of `working`, `blocked`, `done`, `failed`, or
  `stopped`. A `blocked` session waits for the user.
- In a git repository, a background session moves into its own worktree
  under `.claude/worktrees/` before it edits. Outside a git repository,
  background sessions are not isolated from each other: apply the
  one-owner rules of the workflow in full.
- No notification comes to you when a background session ends. Read the
  state when the user asks, and before you report. Do not loop on it.
- From a script, the command fails with `Workspace not trusted` in a
  directory that the user has not trusted. Tell the user; do not work
  around it.
- `claude -p` rejects `--bg`.
- Ten background sessions use the plan's quota approximately ten times as
  fast as one. Say so before you start more than a few.

## What the harness gives that the skill cannot

- A wake when a worker ends: the subagent notification and the desktop
  note. A background session from the shell has none.
- A block on a false "done": a `TaskCompleted` or `Stop` hook that runs
  the project's check. The skill cannot add one; tell the user when the
  batch needs it.
- Work that continues with this computer off, an overview pane, and
  steering from a phone: a Claude Project with cloud threads. It needs
  code on github.com, and a cloud thread has none of this machine's
  skills, hooks, or MCP servers. You cannot start one from here. If the
  batch needs it, say so: the user runs `/send-to-project`.
