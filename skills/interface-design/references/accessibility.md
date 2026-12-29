# Accessibility checks

The measurable minimums for step 8. The numbers are from WCAG 2.2, the
current W3C Recommendation, at levels A and AA. Meet them by default. If a
request needs a value below one of them, tell the user before you build.

## Contents

- The numbers
- How to measure
- Rules outside the numbers
- Terminal interfaces

## The numbers

| Check | Minimum | Criterion |
|---|---|---|
| Text contrast | 4.5:1 against its background. 3:1 for large text: 18 pt, or 14 pt bold (24 px, or approximately 18.7 px bold). | 1.4.3 (AA) |
| Control contrast | 3:1 against adjacent colours, for the parts that identify a control and its state: a border, a check mark, a switch track, a focus ring | 1.4.11 (AA) |
| Colour alone | Colour is not the only means that shows information, state, or an error | 1.4.1 (A) |
| Target size | 24 by 24 CSS px. A smaller target passes only if a 24 px circle on its centre intersects no other target and no such circle of a second small target. | 2.5.8 (AA) |
| Reflow | At 320 CSS px wide, no scroll in two directions and no lost content | 1.4.10 (AA) |
| Text resize | Text resizes to 200% with no lost content or function | 1.4.4 (AA) |
| Text spacing | Nothing breaks at line height 1.5 times the font size and paragraph spacing 2 times the font size | 1.4.12 (AA) |
| Keyboard | Each function works from the keyboard, and focus can always leave a component | 2.1.1, 2.1.2 (A) |
| Focus visible | The keyboard focus indicator is visible | 2.4.7 (AA) |
| Focus not hidden | A sticky header, footer, or overlay does not fully cover the focused element | 2.4.11 (AA) |
| Hover and focus content | A tooltip or popover can be dismissed without a move of the pointer, can be hovered, and stays until dismissed | 1.4.13 (AA) |
| Motion | Movement that starts by itself and lasts more than 5 seconds has a control to pause, stop, or hide it | 2.2.2 (A) |
| Drag | Each drag action has an alternative with a single click or tap | 2.5.7 (AA) |
| Change on input | A changed setting does not move the person to a new context without a warning before use | 3.2.2 (A) |
| Errors | An error names the field and describes the problem in text | 3.3.1 (A) |
| Labels | Each input has a label or an instruction | 3.3.2 (A) |
| Name, role, value | Each control exposes its name, its role, and its state to assistive technology | 4.1.2 (A) |

The 24 px target is a floor. Use 44 by 44 CSS px for the main controls of a
touch interface. The platform sizes are in `structure.md`.

## How to measure

**Contrast.** Compute it from the two colours. Do not estimate it from a
picture.

1. Convert each sRGB channel from 0–255 to 0–1.
2. Linearize each channel `c`: `c / 12.92` if `c <= 0.04045`, else
   `((c + 0.055) / 1.055) ^ 2.4`.
3. Relative luminance: `L = 0.2126 R + 0.7152 G + 0.0722 B`.
4. Ratio: `(L1 + 0.05) / (L2 + 0.05)`, with `L1` the lighter colour.

Check each text colour on each surface that it sits on, in each theme. For
text on a gradient or an image, check the worst point.

**Target size.** Measure the clickable box in the rendered page, not the
visible glyph. A 16 px icon inside a 32 px button has a 32 px target.

**Keyboard.** Tab through the main task. Each control must take focus in a
sensible order, show the focus, and operate with Enter or Space.

**Reflow.** Render at a true 320 CSS px. Some headless browsers do not lay
out below a larger minimum width and crop the picture; the harness
reference says how to get a true narrow layout.

## Rules outside the numbers

- **Use a native element before ARIA.** A `button`, an `input`, and a
  `select` come with a role, a state, and keyboard behaviour. A custom
  control must supply all three itself.
- **A switch built on a checkbox** keeps the `checked` state of the
  checkbox. A switch built on a different element needs `role="switch"`
  and `aria-checked`.
- **Give each icon-only control a text name.**
- **Forced colours mode removes shadows and gradient backgrounds.** A
  design that separates regions by shadow alone loses its structure there.
  Keep a border, which can be transparent in normal mode.
- **Respect the reduced-motion preference.**
- **A clean automated scan is not conformance.** A scanner finds only a
  part of the failures. The keyboard pass and the look at the picture are
  not optional.

## Terminal interfaces

WCAG is written for web content, and its principles still apply.

- Colour is not the only signal: pair it with a word or a symbol.
- A screen reader reads terminal output line by line, as plain text. An
  animated spinner is read out as a stream of characters. Offer a mode
  with static text for progress.
- The program does not control the terminal's colours, so it cannot check
  contrast. Use the standard ANSI colours and let the user's theme set
  them.
