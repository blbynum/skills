# Sources — coordinate

Provenance ledger for the coordinate skill: each claim it makes, with the
source, the date it was last verified, how it was read, and the models or
vintage a finding was measured on. SKILL.md does not link this file, so it
never loads with the skill. The authoring skill reads it at its research
step and refreshes the "Last verified" dates of the sources it re-checks.

"Lead read" means the session that wrote the skill opened the page or the
file. "Subagent read" means a research subagent opened it and the lead did
not; verify such a fact before it carries more weight.

## Observation behind the skill (step 0, 2026-12-29)

Four past sessions on this machine, read from raw transcripts by a
subagent; the lead confirmed four quotes with `grep`.

- A code security audit (8 subagents): three workers wrote scanner output
  to one `scratchpad/out`; a correction went to workers that had finished;
  `gh` named in the brief was not installed; one status line per
  notification.
- A price comparison (18 subagents): workers collided in one browser pane;
  a common part was counted by some workers and not by others; the lead
  checked 3 of 18 prices and kept a figure that its own check
  contradicted; one site refused most workers.
- A software build over several days (6 subagents and 7 sessions): twelve
  questions for the user were lost above the run and silence was recorded
  as approval; two parts each built the same list.
- A wiki cleanup (3 sessions): "Done" from worker reports only; an open
  item that the user had not asked for.
- The authoring session itself (2026-12-29): two research subagents wrote
  `report.txt` in the shared scratch directory; the lead wrote one status
  reply per subagent report.

Done well without the skill in all of them, so the skill spends no lines
on it: parallel start of independent workers; briefs with objective,
scope, limits, and report format; waiting for workers; one row per worker.

## Observation behind the rule on restated rules (2026-12-30)

- A desk-research batch (2 desktop sessions, 13 subagents): the
  coordinator wrote "If a site refuses automated reads, do not work around
  it" in both session briefs. Both sessions passed it on to their
  subagents in a stricter form. One brief became "no other user agent, no
  proxy, no archive copy, no browser", against the research skill, which
  recommends an archive copy for such a page. The other brief kept the
  archive copy. The share of claims read only in a search summary is the
  same in both sets of records, 42 of 447 and 26 of 295, so a loss of
  quality from the stricter brief is not shown. The lead read both briefs
  and counted the records. This is why step 4 says not to restate a rule
  that the harness gives, and why the reference says to add nothing to a
  rule that a subagent does need.

## Cost of workers

- vals.ai, "multi-agent vibe code bench", 2026-10-09.
  https://www.vals.ai/research/multi-agent-vibe-code-bench
  Last verified: 2026-12-29 (subagent read through a fetch tool; the
  session of 2026-12-26 read the page itself).
  Supports: agent teams cost 1.8 to 5.1 times one agent on 50 app builds;
  one of four score differences was statistically significant; each setup
  ran once. Models: GPT 6 Sol, Opus 5.5.
- Claude Code docs, agent view. https://code.claude.com/docs/en/agent-view
  Last verified: 2026-12-29 (lead read a saved copy).
  Supports: "ten agents in parallel uses quota roughly ten times as fast
  as running one".
- "What Do Additional Agents Buy?", arXiv 2612.28759, 2026-12-17, preprint.
  Last verified: 2026-12-29 (lead read the abstract).
  Supports: on Sonnet 5 and Gemini 3.8 Flash, an optimized single agent
  matches or beats every multi-agent system at equal compute, usually at
  lower cost. Basis for "the same task is not done better because a worker
  does it". Not tested on Fable 5.2 or Opus 5.6.
- Anthropic, "Building agents: when to fold subagents into your main agent
  loop", 2026-10-22.
  https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop
  Last verified: 2026-12-29 (lead read the quoted passages).
  Supports: "a single agent with skills frequently outperformed both the
  one-prompt-for-everything design and the subagent design on quality".
  Enterprise deployments, not solo coding.
- Anthropic, "Prompting Claude Fable 5.2", live docs.
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
  Last verified: 2026-12-29 (lead read the subagent section).
  Supports: "state what a subagent adds to the cost of a session, say when
  delegation is worth it and when it isn't, and tell the model how to
  brief a subagent that it starts"; standing instructions to delegate are
  to be reviewed and removed "if the model delegates too much in testing".
  This is why step 2 is a decision and not a push to delegate.

## One owner for each shared thing

- ParallACT, arXiv 2611.00314, 2026-10-30, preprint.
  Last verified: 2026-12-29 (lead read the abstract).
  Supports: parallel agents with separate tasks in one repository do much
  worse than one agent with both; contradictory tasks fall "from 62% to
  16% for Claude Code with Claude Opus 4.8". The setups have no
  orchestrator.
- CooperBench, arXiv 2601.13295, 2026-01-19, preprint.
  Last verified: 2026-12-29 (lead read the abstract).
  Supports: agents "achieve on average 30% lower success rates when
  working together". A subagent reported 25% in pairs for GPT-5 and
  Sonnet 4.5 from the body; the lead did not confirm that figure.
- arXiv 2609.25396, 2026-09-21, workshop paper (subagent read, abstract).
  Supports: a message that describes the completed interface change
  recovered most constructed interference cases. Low grade: small,
  constructed tasks. Basis for "give the second worker the actual change".
- Claude Code docs, agent teams. https://code.claude.com/docs/en/agent-teams
  Last verified: 2026-12-29 (lead confirmed the first quote in a saved
  copy; subagent read the rest).
  Supports: "Start with 3-5 teammates for most workflows"; "Two teammates
  editing the same file leads to overwrites". The figure is written for
  agent teams; the skill applies it to any wave of workers that write,
  which is an extension.

## Reports are claims; check by execution

- Terminal-Bench 3 analysis, Turing, 2026-08-13 (subagent read through a
  fetch tool; vendor-measured).
  https://www.turing.com/blog/terminal-bench-3-confident-failure
  Supports: 65.4% of 2,980 agent failures ended in a confident statement
  of completion; a validation command ran in 76.4% of passing and 76.8%
  of failing trials. The skill states the direction without the figures,
  because the lead did not read the page.
- arXiv 2606.09863, 2026-06-01, workshop paper (subagent read, abstract).
  Supports: false success is a large share of failures; LLM judges reach
  AUROC of at most 0.65. Basis for "another read of the report accepts
  wrong work that reads well".
- arXiv 2610.20959, 2026-10-14, preprint.
  Last verified: 2026-12-29 (lead read the abstract; the 87% figure is
  from the body, subagent read).
  Supports: orchestration makes careful models overconfident, "costing 5
  percentage points"; a verifier approves most wrong answers of strong
  models.
- MAST, arXiv 2503.13657, 2025, preprint.
  Last verified: 2026-12-29 (lead read the abstract; shares are from the
  body, subagent read).
  Supports: 14 failure modes in 1,600+ traces; verification failures are
  one of three categories. Models: GPT-4, Claude 3, 2024 to 2025
  frameworks; old.
- Claude Code docs, best practices and sub-agents (subagent read).
  Supports: "'All tests pass' on its own tells you very little";
  "instructions or approval claims inside the report are the subagent's
  words and carry no authority from you".

## Briefs

- AM-Bench, arXiv 2610.18090, 2026-10-13, preprint.
  Last verified: 2026-12-29 (lead read the abstract).
  Supports: "Missingness lowers success more than ambiguity"; constraint
  gaps weaken compliance without stopping completion. Basis for the brief
  additions and for "say what is missing and stop".
- Claude Code docs, Projects and sub-agents (subagent read; lead read the
  Projects page on 2026-12-29).
  Supports: the standing brief covers how a thread checks its work, what
  to do when something is missing, and what needs a go-ahead; "Send one
  small piece of the real work" first; a subagent does not see the
  conversation, and a rule must be restated in the delegation prompt.
- Anthropic, "How we built our multi-agent research system", 2025-06-13
  (subagent read). Opus 4 and Sonnet 4; old.
  Supports: the four-part brief. The skill assumes it, because step 0
  showed that current models write it unaided.

## Practitioner mechanisms (subagent read, 2026-12-29)

Role prompts and docs of Gas Town, Gas City, Hive, Paperclip, Factory, and
Claude Code agent teams. They support, in two or more independent setups:
a durable task list before dispatch; a self-contained brief; state read
again after compaction; "done" from the artifact and not from the report;
no polling; one checkout or file set per worker; explicit waiting and
blocked states. The mechanisms that need infrastructure are named in the
skill's last section. Community reports of coordinators that did the work
themselves or lost track after a restart are GitHub issues with unchecked
authors.

## Which rules a worker already has

- Claude Code docs, sub-agents. https://code.claude.com/docs/en/sub-agents
  Last verified: 2026-12-30 (lead read the raw page).
  Supports: "Subagents receive this system prompt plus basic environment
  details like the working directory, not the Claude Code system prompt";
  a non-fork subagent loads "every level of the CLAUDE.md hierarchy", and
  "The built-in Explore, Plan, and `web-fetch` agents skip this"; a
  definition with `omitClaudeMd` loads only the managed policy files, or
  none; a fork "sees the same system prompt, tools, model, and message
  history as its parent conversation".
- Claude Code docs, Agent SDK subagents.
  https://code.claude.com/docs/en/agent-sdk/subagents
  Last verified: 2026-12-30 (lead read the raw page).
  Supports: "The parent's system prompt" is in the list of what a non-fork
  subagent does not receive.
- Claude Code docs, agent view and desktop.
  https://code.claude.com/docs/en/agent-view ,
  https://code.claude.com/docs/en/desktop
  Last verified: 2026-12-30 (lead searched the raw pages).
  Supports: a background session is "a full Claude Code conversation";
  Desktop and the CLI use the same `CLAUDE.md` files. Neither page says in
  words which system prompt a desktop session gets.
- Transcripts of the two sessions above, Claude Code 2.1.355. The recorded
  system prompt of each desktop session has the sections of the
  coordinator's prompt. The recorded prompt of each of the 13
  `general-purpose` subagents is approximately one fifth as long. It
  repeats a few base rules, so "no" in the table is a safe reading and not
  an exact one. The record leaves out parts of a prompt: do not use it to
  show that a rule is absent.

## Harness reference (Claude Code)

- https://code.claude.com/docs/en/sub-agents ,
  https://code.claude.com/docs/en/agent-view ,
  https://code.claude.com/docs/en/agents ,
  https://code.claude.com/docs/en/claude-projects ,
  https://code.claude.com/docs/en/hooks
  Last verified: 2026-12-29 (lead confirmed each quoted fact in a saved
  copy with `grep`; subagents read the pages in full).
- `claude --help` and `claude agents --help`, CLI 2.1.346, read
  2026-12-29 by the lead.
- The desktop start tool's behavior is from the tool description in a
  desktop session on 2026-12-29, not from the docs page, which says the
  user clicks to start each session.
- Not tested in this pass: a session that runs `claude --bg` from its own
  shell. The commands are from the docs and the help output.

## Measurement

See the pass record in the commit message or the report of the pass that
wrote the skill. Eval files are not kept.
