# Terminal interfaces

Rules for command-line output and for full-screen terminal programs (TUIs).
Read this at step 1 for terminal work.

Some rules of graphical interfaces apply unchanged: follow the conventions
that exist, respond quickly, write an error with its cause and its fix, do
not use colour as the only signal, match the confirmation to the danger,
and show one clear focus. The rest of this file is specific to the
terminal.

## Contents

- Two audiences
- Streams and exit codes
- Colour
- Symbols and width
- Layout of the output
- Progress
- Prompts and dangerous actions
- Help and flags
- Full-screen programs
- Checks for step 8

## Two audiences

One command serves a person at a terminal and a script on a pipe. Design
both forms, and choose between them by a test of the output stream: is it
a terminal?

| | For a person (a terminal) | For a script (a pipe or a file) |
|---|---|---|
| Colour and styling | Yes, with the limits below | None |
| Layout | Aligned columns, a header, truncation to fit the width | One record on each line, stable fields, no truncation |
| State | A colour or a symbol, with a word | The word |
| Animation | Allowed | None |

Add a flag for a structured format such as `--json` when scripts are a
likely audience. After a release, the piped output and the flags are an
interface that scripts depend on: add to them, and do not change them.

Keep the form for a person usable with `grep`: one item on each line.

## Streams and exit codes

- Results go to standard output.
- Messages, warnings, errors, and progress go to standard error, so that
  a pipe carries only data.
- The exit code is zero for success and not zero for failure.
- An error says what failed, why, and what to do next. Put the most
  useful line where the eye lands: last.

## Colour

- Turn colour off when the stream is not a terminal, when `NO_COLOR` is set
  and not empty, when `TERM` is `dumb`, or when the user passes
  `--no-color`. A flag or a configuration setting of the user overrules
  `NO_COLOR`.
- The program owns neither the background nor the palette. Use the 16 ANSI
  colours, which follow the user's theme. A colour given as a hex value can
  be unreadable on a background that you did not choose.
- Colour marks an exception. Red is for an error. If each line has a
  colour, no line stands out.
- Pair each colour with a word or a symbol.

## Symbols and width

- A small, fixed set of symbols can make states easy to tell apart. Give
  each one an ASCII fallback.
- Terminals do not agree on the width of emoji and of some wide characters.
  Keep them out of aligned columns, or the columns break.
- Read the width of the terminal and fit the layout to it. Truncate or
  wrap on purpose. Do not let the terminal wrap a table.

## Layout of the output

- Print something in less than 100 ms. For slow work, print what the
  program does before it starts.
- Say what changed. After an action, print the new state in a line.
- Put the most important information at the end of the output. The eye is
  there when the command stops.
- When the output answers a question, end with the answer in one line: a
  total, a count of the exceptions, or a verdict.
- Give a table a header in the form for a person.

## Progress

- Show progress for work that lasts more than a moment. Silence looks like
  a hang.
- Show no animation when the stream is not a terminal. In a log, a spinner
  becomes hundreds of lines.
- Remove the spinner when the work ends, and leave one line with the
  result.

## Prompts and dangerous actions

- Prompt only when standard input is a terminal. If it is not, fail with a
  message that names the flag to pass.
- Give each prompt an equivalent flag, and support `--no-input`.
- Match the confirmation to the danger: none for a routine action, a yes/no
  for a moderate one, a typed name for a severe one. Offer `--dry-run`.

## Help and flags

- `-h` and `--help` print help, and they do nothing else.
- Put examples first in the help text. People copy an example before they
  read a reference.
- Use the standard names: `--help`, `--version`, `--json`, `--quiet`,
  `--verbose`, `--force`, `--dry-run`, `--no-input`, `--output`. Give each
  short flag a long form.
- With no arguments, a command that needs them prints a short help text,
  not an error alone.

## Full-screen programs

- Use the alternate screen, and restore the terminal on each exit path, a
  crash included. A program that leaves the terminal in raw mode has failed
  at its first duty.
- Show one focus. Mark the focused pane with more than a colour: a border
  weight, a title style, or a cursor.
- Show the keys. A footer lists the keys for the current context, and `?`
  opens the full list.
- Follow the key conventions: `q` quits, arrow keys and `h` `j` `k` `l`
  both move, `/` searches, Enter opens, Escape goes back.
- Some key combinations never reach the program, because the terminal or
  the multiplexer takes them. Do not make one of them the only way to do an
  action.
- Mouse capture removes the terminal's own text selection. Leave it off by
  default, or give a key that turns it off.
- Design for 80 by 24 first, the conventional default size. On a resize,
  lay out again. Below the minimum size, show a message, not a broken
  layout.

## Checks for step 8

Run the program and read its real output in each of these conditions:

1. In a terminal that is 80 columns wide.
2. With the output sent to a pipe: no escape codes, no truncation.
3. With `NO_COLOR=1` in a terminal: no colour, and the states still read.
4. With an input that fails: the message is on standard error, and the
   exit code is not zero.
5. With `--help`: the text shows help only, and it has an example.
6. For a full-screen program: start it, use the main path with the keys
   only, quit, and confirm that the terminal is restored.
