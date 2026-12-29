---
name: interface-design
description: >-
  Designs and reviews what a person sees and operates in software: web
  pages, application screens, components and controls, and terminal
  interfaces (command-line output and TUIs). Settles structure and control
  choice, compares alternatives, builds, then checks the rendered result and
  shows a picture. Use when the user asks to design, redesign, lay out,
  style, or polish a page, screen, dashboard, form, or component; to add,
  move, or change a visible control such as a toggle, switch, button, menu,
  filter, or panel; to choose colours, fonts, or spacing; to make an
  interface look professional or less generic; says that a screen "looks
  off"; asks for a UI or UX review; or asks for a command-line tool or TUI
  whose output a person reads. Load it for a small visible change too, "add
  a toggle" included: without it, an agent builds the control that the
  request names, puts it where it fits, and shows one design. Not for a
  chart, the structure of prose, a diagram, a logo, or a code change with no
  visible effect.
compatibility: Needs a way to render the interface and capture a picture of it, such as a browser for web work and a terminal for terminal work.
metadata:
  harness: portable
  last-verified: "2026-12-29"
---

# Interface design

Decide what the interface must do and how it is organized before you
decide how it looks. Compare options before you build. Look at the built
result before you call it done.

You know most of the principles in the reference files. The steps make
you use them at the correct time, and they prevent three failures:

- **The first design gets built.** The control is the one that the request
  named, and it sits where there was room. The user then corrects the
  design one turn at a time.
- **The problem is named after the build.** A note that a different
  control is the usual one, written under the finished build, came too
  late.
- **The report is about the code, not the picture.** A small target, weak
  contrast, a broken narrow layout, and a missing state show only in the
  rendered result.

Read the reference for the harness you run in, `references/<harness-id>.md`,
before step 2. It says how to render an interface, capture a picture, and
show the picture to the user there.
[references/claude-code.md](references/claude-code.md) exists. In a harness
with no reference file, use the tools that it has for those three actions.

Out of scope: a chart or data visualization, the structure of prose, a
diagram, a logo, and an illustration. Use a skill for that kind of work
where one exists. This skill covers the page around them.

## Workflow

Copy this checklist into the response for an open job. For a small job, do
the steps without the list.

```
- [ ] 1. Size the job: surface, kind of work, treatment
- [ ] 2. Read what exists, and look at it
- [ ] 3. Write the brief (open jobs)
- [ ] 4. Settle the structure: objects, tasks, states, controls, placement
- [ ] 5. Compare alternatives and recommend one
- [ ] 6. Set the visual system
- [ ] 7. Build
- [ ] 8. Check the rendered result
- [ ] 9. Report with the picture, and record
```

### 1. Size the job

State three facts in one line before other work:

- **Surface:** a web page, an application screen, or a terminal interface.
  For terminal work, read [references/terminal.md](references/terminal.md)
  now. It replaces most of the visual reference.
- **Kind:** a small job, an open job, or a review with no build. The table
  below defines them.
- **Treatment:** a tool that people use to get work done, or an expressive
  page where the brand or the subject is the point. A tool gets a familiar
  and quiet design: people came to do a task, and a layout that they know
  costs them nothing to learn. An expressive page gets a direction of its
  own at step 6.

The kind sets how much of the workflow runs:

| Kind | What it is | Steps | Stop for the user |
|---|---|---|---|
| Small | A change to one control or component, a fix, or a new piece with a clear precedent: one more screen like the others, a small command | 2, 4, 5, 7, 8, 9, and 6 if it needs new styles | None. The options go in the reply with the build. |
| Open | A new page, product, or flow whose structure or look is not set, or a redesign | All | One, at step 5 |
| Review | An opinion on an interface, with no build | 2, then [references/critique.md](references/critique.md), then 9 | None. Change nothing unless asked. |

If you are not sure between small and open, ask what a wrong guess costs.
If it costs the user one more turn, the job is small. If it costs a
rebuild, or the user asked to take part in the design, the job is open.

### 2. Read what exists, and look at it

- Read the project's design record if it has one, its tokens or theme
  file, its components, and how it already builds a control of the same
  kind.
- Render the current interface and look at the whole view before you
  change it. You design a view, not an element: a control that is correct
  alone can break the composition around it.
- Authority runs in this order: the user's words, then the system that
  exists, then your choices. Use the tokens and components that exist. Add
  a colour, a size, or a component only with a reason, and name it in the
  report.
- **The purpose outranks the word.** Read the request for its purpose. If
  it names a control or a layout that conflicts with a convention in the
  reference files, such as a dropdown for two options or a confirmation
  dialog on a routine action, say what conflicts and why in the first
  lines of the reply, before the build. Build the version that serves the
  purpose, and offer the literal version in one sentence. A conflict is a
  convention that a reference file states, not your taste. If the user
  repeats the literal request, build it.

### 3. Write the brief

For an open job. Write four to six lines in the reply: who uses it, the
goal behind the task, the context of use (device, how often, in what
conditions), the constraints (the system that exists, the platform, the
stack), and the test of success.

Take each fact from the request and the project first. Ask the user only
for a fact that changes the design and that you cannot find: at most three
questions, sent with the options of step 5, not in a round of their own. A
reference that the request mentions and that did not arrive, such as an
image, a mockup, or a brand guide, is such a fact. Say that it is missing.
Do not design from a guess of what it showed. For each other gap, state
your assumption and continue.

### 4. Settle the structure

Read [references/structure.md](references/structure.md) when the work adds
or changes a control, a form, a state, or a flow.

- List the objects that the interface shows, the tasks that people do with
  them, and the states of each view: ideal, empty, loading, partial, and
  error.
- Choose each control by its meaning. Two questions decide most cases:
  "one of several, or each one independently?" and "does the change apply
  at once, or on a submit step?".
- Put each control with the thing that it affects, and show relations by
  distance. "It fits there" is not a reason for a position.
- Follow the convention of the platform and of the genre. For a genre with
  an established pattern, such as a settings page, a data table, an editor,
  or a checkout, find how its leading products or libraries solve the
  problem before you invent a solution. Search the web if you are not sure.

### 5. Compare alternatives and recommend one

Make two to four rough alternatives that differ in structure: where things
sit, which controls they use, what shows first. Colour variants of one
layout are one alternative. Give each a line of trade-off, recommend one,
and give the reason. Rough means a sentence, a text sketch, or a quick
wireframe, not a build. A single design only gets refined. A set gets
compared, and the comparison is where the better design comes from.

- **Small job:** name the options in the reply, with one line of
  trade-off for each, and build the recommendation. Do not stop.
- **Open job:** stop here. Send the brief, the options, your
  recommendation, and the open questions in one message, with the question
  for the user on the last line. Build after the answer. For an expressive
  page, the options are visual directions: read the direction section of
  [references/visual.md](references/visual.md) first.
- **No one can answer** (a run with no user present), or the user said not
  to wait: build the recommendation and say that you made the choice.
- When the system that exists leaves one answer, say so and skip the
  alternatives.

### 6. Set the visual system

Read [references/visual.md](references/visual.md) when the work sets or
changes colour, type, spacing, or motion.

- In a project that has tokens, use them.
- For new work, define tokens before components: colours by role, a type
  scale, and one spacing scale. Check the contrast of each text and surface
  pair when you define it. That is cheaper than a fix after the build.
- A tool gets the quiet treatment of step 1. For an expressive page, write
  the direction in one sentence and derive it from the subject, the
  audience, and the material that the user has. Test it: if the direction
  fits any other product equally well, it is your default and not a
  direction. Your defaults converge on a small set of looks, so a page
  with no direction from its subject looks like every other generated page.

### 7. Build

- Build each state from step 4, not only the ideal state. Use real content
  lengths: the longest name, zero items, many items.
- Use the platform's native element before a custom one. A custom control
  must expose its name, role, and state, and must work from the keyboard.
- The words are part of the design. Label a control by what it sets, name a
  button by its outcome, and write an error that says what happened and how
  to fix it.

### 8. Check the rendered result

Read [references/accessibility.md](references/accessibility.md) for the
numbers. Code that reads correctly is not evidence that the interface is
correct. Render it, capture a picture, and look at the picture.

- **Views.** The narrow width (320 CSS px) and the usual desktop width.
  Light and dark, when the project has both. Each state that you built. For
  a terminal: 80 columns, output sent to a pipe, and colour off.
- **Numbers.** Text contrast, control contrast, target size, visible focus,
  the keyboard path, no information by colour alone, and no scroll in two
  directions at the narrow width.
- **Walkthrough.** Go through the main task one step at a time with the
  four questions in [references/critique.md](references/critique.md).
- **Promises.** Each reason that you gave at steps 4 to 6 must be visible
  in the build. In a 2026 study of five generation tools, more than a
  quarter of the stated design reasons were absent from the interface.
- **The whole view.** Look at the full view again, not only at the part
  that you changed.
- **Fixes.** Make one scoped fix, then render again. Stop after three
  rounds and report what remains. An open-ended revision loop can repair
  one region and damage a different one.

Your eye is a weak judge of usability and hierarchy in a picture: in tests
of models up to mid-2026, models diagnosed layout, hierarchy, and
consistency in screenshots poorly. Let the numbers and the walkthrough
overrule "it looks good", and give the user the picture so that their eye
decides. If you cannot render in this environment, say so and list what
you did not check. Do not report a check that you did only by reading the
code.

### 9. Report with the picture, and record

- Show the picture to the user as the harness reference says.
- Report in a few lines: what you built, the decisions with their reasons
  (control, placement, direction), the options that you did not choose,
  the checks that you ran with their results, and the checks that you did
  not run.
- If the project has a design record, add the lasting decisions to it: a
  new token, a convention that you chose, the direction. If it has none and
  this session made such decisions, offer in one line to write one. Do not
  create the file unasked.

## When the user says that something is off

Do not guess and patch. Read
[references/critique.md](references/critique.md), go through its ordered
checks on a fresh capture, and name what you find before you change
anything. Check grouping, alignment, and hierarchy before colour: a change
of colour does not fix a fault in those. If the user asked for a fix, fix
the first fault and render again. If the user asked for an opinion, report
the findings and stop.

## Keep the process in proportion

- A small job gets a small process. A fix to one label needs steps 2, 7,
  and 8 and two sentences of report. Nine headed sections for one button is
  a failure too.
- Stop at most once before a build, and ask at most three questions.
- Keep the change inside the request. Name a problem that you see next to
  the requested change in the report, and fix it only if the user asks.
- Add no decoration to show effort. A gradient, a shadow, an icon, an
  animation, or one more colour needs a job in the design.
- The rules in the reference files are defaults, and some are conventions
  with no study behind them. The user's words and the system that exists
  overrule them. The accessibility minimums are the exception: tell the
  user before you go below one.
