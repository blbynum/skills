# Visual design

Hierarchy, type, colour, space, motion, and tokens for web pages and
application screens. Read this at step 6. For a terminal interface, read
`terminal.md` and use only the hierarchy section of this file.

## Contents

- Hierarchy
- Type
- Colour
- Space and layout
- Motion
- Tokens
- Direction for an expressive page
- Default looks to notice
- Popular rules that are not findings

## Hierarchy

Hierarchy is the order in which the eye reads the view. Decide the order
first: what a person must see first, second, and third. Then make the view
match it.

- The tools are size, weight, contrast, position, and space. Use one or
  two for each level. A heading that is larger, bolder, darker, and
  coloured shouts.
- Two or three type sizes in one view give a clear hierarchy. Weight and
  contrast carry the levels between them.
- One element in a view is the most prominent. If three things compete, the
  view has no first read.
- Make secondary content quieter before you make primary content louder.
- Use few alignment lines. Elements that almost align look like errors.
  Left-align text. Centre only a short, isolated item.
- Check: blur the capture by a few pixels, or shrink it. The groups and the
  order must still read. This is a designer's habit, not a tested method,
  and it finds a flat hierarchy quickly.

## Type

- Body text on the web: 15 to 25 px. The browser default of 16 px is a safe
  floor.
- Line spacing: 120 to 145% of the font size.
- Line length: 45 to 90 characters. For long reading, aim for 45 to 75.
- Capitals: for less than one line only, with 5 to 12% more letterspacing.
- Use bold or italic rarely, and not together. Underline only links. Do not
  set body text in a light weight.
- One family is enough for a tool, and the system font stack is a correct
  choice there. Use a second family only if each has a job, such as display
  and text.
- Build sizes from one scale: a base size times one ratio. Take each size
  from the scale. The scale is a tool, not a law.
- Columns of numbers: tabular figures, aligned right.

## Colour

- **Name colours by role, not by hue.** Surface, raised surface, text,
  secondary text, border, accent, and focus. Keep the state colours
  (success, warning, danger) separate from the accent.
- **Define the palette before you use it.** A complex interface needs 8 to
  10 greys and 5 to 10 shades of each colour. Choose from that set. Do not
  mix a new shade at the point of use.
- **Make shades in a perceptual colour space**, such as OKLCH, so that equal
  steps look equal. Lightness in HSL does not match what the eye sees.
- **Most of an interface is neutral.** A tool has one accent. Keep it for
  the primary action and the current selection, so that it stays a signal.
- **Colour is never the only signal.** Pair it with text, a mark, or a
  shape.
- **Check each pair at the time that you define it**, against the numbers in
  `accessibility.md`.
- **Dark mode is a second palette, not an inversion.** Show depth with a
  lighter surface, not a shadow. Check each contrast pair again.

## Space and layout

- Use one spacing scale, commonly steps of 4 and 8 px. Take each gap from
  the scale.
- Put more space between groups than inside a group. The difference is what
  shows the grouping.
- Separate regions with space first, then with a step in background, then
  with a border. A box around each thing is noise.
- Density follows the treatment. A tool can be dense if its groups are
  clear. An expressive page needs room.
- Give text a maximum width, from the line length above.
- For each breakpoint, decide what each region does: stack, collapse, or
  hide behind a control. At 320 CSS px, the view must not scroll in two
  directions.

## Motion

- Motion needs a job: it shows a change of state, shows where something
  went, or confirms an action. A tool has no motion for decoration.
- Most transitions last 100 to 500 ms: short for small and frequent
  changes, longer for a large movement. Ease out for an element that
  enters. Do not use linear timing.
- Respect the reduced-motion preference of the system.

## Tokens

- Use three tiers. Reference values are the raw palette and scales. System
  roles point at reference values (`color-surface`, `text-secondary`,
  `space-3`). Component tokens point at roles, where a component needs its
  own.
- Components use roles, never raw values. A change of theme is then a
  change of the role values only.

## Direction for an expressive page

- Ask two separate questions: "does this fit the subject?" and "do these
  choices look good together?". The first one is the direction.
- Derive the direction from the world of the subject (its materials, place,
  and period), the audience, the brand material that exists, and the real
  content.
- Write the direction as one sentence, then three to five choices that
  follow from it: type, palette, layout motif, imagery, and tone of words.
- For an expressive page, the alternatives of step 5 are directions.
- Use real content. Do not invent testimonials, statistics, or customer
  names. Mark placeholder content as placeholder.

## Default looks to notice

Generated pages cluster around a few looks. As of late 2026 the common
ones are:

- a warm cream background, a serif display face with high contrast, and a
  terracotta accent
- a near-black background with one bright accent
- a newspaper layout with hairline rules and no rounded corners
- a kit of identical rounded cards with one soft shadow and gradient
  washes
- stock details on each heading: a small label in spaced capitals above
  it, an arrow after each link, and a monospace face for small labels

Each look is correct for some subject. The fault is to use one where the
subject did not ask for it. Use this list to notice a default, not as a
list of bans: a ban moves the default to the next look, and the list then
goes out of date. An earlier default was a purple gradient on white. Advice
to avoid it did not give variety, and the cream look became the next
default.

## Popular rules that are not findings

Use these as conventions if they help. Do not give them as reasons.

| Rule | Status |
|---|---|
| The 60-30-10 colour split | From interior decoration. No source for interfaces. |
| The 8-point grid | A convention with practical reasons. No study. |
| "Never use pure black" | One essay and some practice. No study. |
| "At most two typefaces" | No source gives a number. Use few. |
| The squint test | A habit. Useful, not validated. |
