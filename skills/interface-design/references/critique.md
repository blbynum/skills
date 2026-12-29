# Critique

A method to find what is wrong with an interface and to say it in words
that lead to a fix. Read this when the user says that something is off,
when the user asks for a review, and for the walkthrough of step 8.

## Contents

- Before the critique
- The ordered checks
- The walkthrough
- The ten heuristics
- How to write a finding
- Limits

## Before the critique

1. **Restate the goal.** Who uses this view, for what task, and what must
   they see first? A critique with no goal is an opinion. Judge each
   element against the goal.
2. **Work from a fresh capture.** Render the current state and look at the
   picture. Do not critique from the code or from memory of an earlier
   render.
3. **Look at the whole view first**, then at its parts.

## The ordered checks

Go in this order. A fault in an early check causes symptoms in the later
ones, so a fix to colour or type does not repair a grouping fault.

1. **Purpose.** Does the task need each element in this view? Remove
   before you restyle.
2. **Grouping.** Do the distances match the relations? Look for a control
   that is far from the thing that it affects, an item that sits in a
   group where it does not belong, and a pair that something splits.
3. **Control meaning.** Does the shape of each control match what it does?
   The table is in `structure.md`.
4. **Hierarchy.** What does the eye reach first? Is that the most important
   thing in the view? Count the prominent elements. More than two compete.
5. **Alignment.** Count the alignment lines. Look for elements that almost
   align, and for text that is centred beside text that is left-aligned.
6. **Spacing.** Look for unequal gaps between equal things, and for a gap
   inside a group that is as large as the gap between groups.
7. **Consistency.** One thing with two looks. Two different things with
   one look. Mixed corner radii, border weights, or icon styles.
8. **Balance and density.** One region crowded and one region empty. All
   the visual weight on one side with no reason.
9. **Type and colour.** Too many sizes, weights, or colours. Low contrast.
   An accent that is used for more than one job.
10. **Words.** A label that does not say what it sets. Two words for one
    thing.

Stop at the first check that finds a real fault, fix it, render again, and
start again from check 1. One fault early in the list often explains the
whole impression that "something is off".

## The walkthrough

Take the main task of the view and go through it one action at a time, as
a person who sees the interface for the first time. Ask four questions at
each action:

1. Will the person try to do the correct thing? Do they know that this
   step is necessary for their goal?
2. Will they notice that the correct action is available? Is the control
   visible and easy to find?
3. Will they connect the correct action with the result that they want?
   Do the label and the form of the control say it?
4. After the action, will they see that they made progress?

A "no" is a finding. Record the step, the question, and the reason.

## The ten heuristics

Use these names for a finding that the ordered checks do not cover.

| Heuristic | Ask |
|---|---|
| Visibility of system status | Does the interface always show what it does and what state it is in? |
| Match between the system and the real world | Does it use the person's words and order, not the system's? |
| User control and freedom | Is there an exit, a cancel, and an undo? |
| Consistency and standards | Does it follow the platform and its own patterns? |
| Error prevention | Does the design stop the error before a message is necessary? |
| Recognition rather than recall | Are the options visible, or must the person remember them? |
| Flexibility and efficiency of use | Is there a fast path for a frequent user? |
| Aesthetic and minimalist design | Does each element earn its place? |
| Help users recognize, diagnose, and recover from errors | Does an error say the problem and the fix in plain words? |
| Help and documentation | Is help available at the point of need? |

## How to write a finding

Write each finding with four parts:

- **Element:** the thing in the view.
- **Principle:** the check or the heuristic that it breaks.
- **Evidence:** what the picture shows. Give a measurement where one
  exists.
- **Fix:** one specific change.

Order the findings by severity: first those that stop the task, then
those that slow or mislead the person, then the cosmetic ones.

For a review with no build, give the findings and stop. Change nothing
unless the user asks. Say also what works, in one or two lines, so that a
later change keeps it.

## Limits

- You inspect alone, and one inspector finds only a part of the problems.
  Say so in a review, and do not present the list as complete.
- Your judgment of a picture is weaker for usability and hierarchy than
  for plain defects. Prefer a finding that you can support with a
  measurement or a walkthrough step to an impression.
- An inspection finds faults in one design. It does not show that a
  different design is better. For that, compare alternatives.
- A test with real users finds what no inspection finds. When the stakes
  are high, tell the user so.
