# Structure and interaction

The layer under the visual one: which controls, where they sit, which
states exist, and what the words say. Most design errors that a user calls
"off" start here. Read this at step 4.

## Contents

- Control choice
- Placement and grouping
- States
- Feedback and waits
- Forms and errors
- Destructive actions
- Words
- Popular rules that are not findings

## Control choice

Choose a control by what the person must do, not by how the control looks.

| The person must | Control |
|---|---|
| Pick exactly one of two or more options | Radio buttons, all visible. For more than approximately five options, a dropdown or a list. |
| Pick any number of several options | Checkboxes |
| Turn one independent option on or off, and a submit step applies it | Checkbox |
| Turn one independent option on or off, and the change applies at once | Switch |
| Answer on/off or yes/no | One checkbox or one switch. Not two radio buttons. |
| Move between a few views of the same content | Tabs or a segmented control |
| Start an action | Button. Checkboxes, radio buttons, and switches set state. They do not run commands. |

Rules that go with the table:

- **The shape is a promise.** A square says "independent". A circle says
  "exactly one of these". A switch says "on or off, now". Never style one
  as a different one: people read the shape before the label.
- **A setting has a current value.** A radio group for a setting starts
  with one option selected. A question that a person can decline to answer
  starts with none selected, or it has an explicit "none" option.
- **The label names the on state and does not change.** "Show archived
  items" is correct in both states. A label that changes with the state
  makes the person work out if it shows the state or the action.
- **Say what the control affects.** The label, or the heading of its group,
  names the thing that changes.
- **Do not show state by colour alone.** A switch shows state by position,
  a checkbox by its mark. Add text where the state matters.
- **Follow the platform.** iOS: a switch belongs in a list row. macOS: a
  checkbox is the usual control for one setting. Windows: a toggle switch
  for a setting that applies at once, a checkbox when one more step applies
  it. The web has no platform rule, so the table decides.
- **Make the target large enough.** On the web, at least 24 by 24 CSS px,
  and 44 by 44 where touch is the main input. On iOS, 44 by 44 pt. On
  Android, 48 by 48 dp. Make the label a part of the target, so that a
  click on the text operates the control.

## Placement and grouping

- **Near means related.** People read items that are close as one group.
  An item that is far from its group gets overlooked, even in plain sight.
- **Put a control with the thing that it changes.** A control for one
  region sits in that region or at its edge. Do not put it in a group of
  unrelated controls because that group had space.
- **Separate instant controls from a form.** A control that acts at once
  does not sit between the fields of a form and its submit button. If it
  does, people cannot tell which changes need the button.
- **Do not split a pair.** A form and its results, a list and its details,
  a label and its value: put nothing unrelated between them.
- **Give a key where the code is.** If the view gives meaning to a colour,
  a symbol, or a line style, put the key next to the view. A control that
  shows or hides such an element can carry the key, for example a swatch
  beside its label.
- **One or two prominent buttons in a view.** The primary one is the action
  that people most often want. Show prominence by style, not by size.
- **Same behaviour, same look.** Things that act the same look the same.
  Things that act differently look different.
- **Show the frequent options and put the rare ones one level down.** Stop
  at two levels of disclosure. People get lost in a third.

## States

Each view has up to five states. Build each one that can occur.

| State | What it must do |
|---|---|
| Ideal | Show the content as the design intends |
| Empty | Say why it is empty and what to do next. First use, no results, and "all done" are different empties. |
| Loading | Show that work is in progress, as the next section says |
| Partial | Still look correct with one item, or with data that is half complete |
| Error | Say what happened and how to recover. Keep what the person entered. |

Each control also has states: default, hover, focus, pressed, selected, and
disabled. A custom control needs all that apply.

Test with content extremes: the longest name, a very large number, zero,
hundreds of items, and a missing value.

## Feedback and waits

- A response in 0.1 s feels instant. Up to 1 s, the person's flow of
  thought continues. At 10 s, attention goes elsewhere.
- A wait of less than 1 s needs no indicator. For 2 to 10 s, show a
  spinner, or a skeleton screen for a full page. For more than 10 s, show a
  progress bar with an estimate.
- Each action shows its result where the person looks at that moment.

## Forms and errors

- Each field has a visible label. A placeholder is not a label: it goes
  away when the person types.
- Mark the required fields and the optional fields.
- Ask only for what the task needs.
- Validate a field after the person completes it, not while they type.
- Put an error message next to its source. Say what happened and how to
  fix it, in plain words. Keep the person's input. Do not show an error by
  colour alone.

## Destructive actions

- Confirm only an action that is serious or that cannot be undone. A
  confirmation on a routine action teaches people to click through all of
  them, and then no confirmation protects anything.
- The confirmation names the action and its result. Its buttons name the
  outcomes ("Delete 3 files", "Keep files"), not "Yes" and "OK".
- If the action can be reversed, offer undo and skip the confirmation.
- A destructive action is never the primary button, and it sits apart from
  the safe actions.

## Words

- Use the same word for the same thing in each place.
- A label is the name of the thing that it sets. A button is the outcome
  of the click.
- Use the person's vocabulary, not the code's.
- Give a number its unit.
- Empty states and errors are the places where the words do the most work.
  Write them. Do not leave a default string.

## Popular rules that are not findings

These rules are common in advice. Do not give them as reasons.

| Rule | What the evidence says |
|---|---|
| "Each page in three clicks" | Not supported. The clarity of each step counts, not the number of steps. |
| "Menus of seven items, plus or minus two" | A wrong reading of memory research. A menu is recognition, not recall. |
| "People do not scroll" | They scroll. Most view time is still near the top, so put the important content first. |
| "A switch is a modern checkbox" | No. The two mean different things. See the table above. |
| "Add a confirmation to be safe" | Too many confirmations remove the protection. |
