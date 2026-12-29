# Sources — interface-design

Provenance ledger for the interface-design skill: every subject-matter
claim it makes, with the source, the date it was last verified, and the
models or vintage a finding was measured on. SKILL.md does not link this
file, so it never loads with the skill. The authoring skill reads it at its
research step and refreshes the "Last verified" dates of the sources it
re-checks.

## Creation pass (2026-12-29)

How each source was read:

- **lead, raw:** the session lead downloaded the page and found the quoted
  text in it on 2026-12-29.
- **lead, abstract:** the lead read the abstract page only. Figures in the
  paper body were not checked.
- **strand:** a fresh-context subagent of the same session read the page
  through a fetch tool that returns a model's extract, with quotes cut at
  approximately 125 characters. The lead did not open the page. Treat the
  wording as close, not exact.
- **summary only:** seen in a search summary. The page was not opened.

A rule marked **author's choice** has no source of its own. It applies a
sourced principle, and the skill can change it without a new source.

## The workflow (SKILL.md)

### Anthropic, prompting guides: frontend design defaults
- URLs: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5 ,
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8
- Last verified: 2026-12-29 (Opus 5.5 page: lead, raw. Opus 4.8 and
  Sonnet 5 pages: by documentation search extract.)
- Models: Claude Opus 4.8, Sonnet 5, Opus 5.5. A search found no frontend
  section for Opus 5.6 or Fable 5.2.
- Supports: a general instruction such as "avoid a generic AI look" mostly
  swaps one default for another; name specific patterns and work
  iteratively; "Two approaches work reliably": specify a concrete
  alternative, or have the model propose options before building. Grounds
  step 5 (options before the build), step 6 (direction from the subject,
  "your defaults converge"), and the "not a list of bans" note in
  visual.md.

### Anthropic, `frontend-design` skill v1.1.1
- URL: https://github.com/anthropics/skills/tree/main/skills/frontend-design
- Last verified: 2026-12-29 (lead, raw: the copy in the local plugin
  marketplace cache, version 1.1.1)
- Vintage: text of 2026-09; describes generated design "right now".
- Supports: the five default looks in visual.md "Default looks to notice"
  (cream background with serif display and terracotta accent; near-black
  with one bright accent; broadsheet layout; the rounded-card kit; stock
  details such as spaced capital labels and arrows after links); "the
  brief's own words always win". The claude-code.md note on a second
  design skill refers to this plugin.

### Anthropic, "Improving frontend design through Skills" and the cookbook
- URLs: https://claude.com/blog/improving-frontend-design-through-skills ,
  https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb
- Last verified: 2026-12-29 (strand)
- Models: Claude 4.5 family, late 2025.
- Supports: the earlier default of purple gradients on white with Inter,
  and the vendor's explanation that the model falls back on frequent
  patterns ("distributional convergence").

### Imteyaz et al., "Design Theater", arXiv 2607.22928
- URL: https://arxiv.org/abs/2607.22928
- Last verified: 2026-12-29 (lead, abstract; the arXiv note says
  "Accepted at AAAI/AIES")
- Models: default settings of ChatGPT, Claude, v0, Bolt, and Firebase
  Studio, mid-2026.
- Supports: more than 25% of the design rationales that the tools stated
  were not implemented in the interface. Grounds the "Promises" check in
  step 8, where the figure appears as "more than a quarter".

### Mao et al., UXBench, arXiv 2606.13192
- URL: https://arxiv.org/abs/2606.13192
- Last verified: 2026-12-29 (lead, abstract; CVPR 2026 Findings)
- Models: models to mid-2026, on screenshots of mobile interfaces. Best
  reported accuracy 0.6550 (Claude 4.5 Sonnet).
- Supports: models are "fundamentally limited" at diagnosis of layout,
  hierarchy, and consistency in screenshots. Grounds the "weak judge"
  paragraph in step 8 and the limits in critique.md. Not repeated on Opus
  5.6 or Fable 5.2.

### Luera et al., "MLLM as a UI Judge", arXiv 2510.08783
- URL: https://arxiv.org/abs/2510.08783
- Last verified: 2026-12-29 (lead, abstract)
- Models: GPT-4o, Claude 3.5 Sonnet, Llama 3.2; 30 interfaces.
- Supports (corroboration only): model judgments follow human judgments
  on some dimensions and diverge on others.

### Xiong et al., RubSE, arXiv 2608.24138
- URL: https://arxiv.org/abs/2608.24138
- Last verified: 2026-12-29 (lead, abstract; preprint)
- Models: GPT-5.2, GPT-5.4, Claude Sonnet 4.5; a screenshot-to-code task.
- Supports: "visual repair coupling", where a revision repairs one region
  and damages a different one; one scoped repair per round is more stable.
  Grounds the "Fixes" rule in step 8, which the skill states as "can".

### Sansford et al., vision-guided iterative refinement, arXiv 2604.05839
- URL: https://arxiv.org/abs/2604.05839
- Last verified: 2026-12-29 (lead, abstract; an ICLR 2026 workshop paper)
- Models: Claude 4.5 family; quality judged by a model.
- Supports: a critic that looks at the rendered page improved quality by
  up to 17.8% over three cycles. The three-round limit in step 8 is an
  author's choice from this paper and from RubSE, not a measured optimum.

### Rusia et al., Design Creativity Bench, arXiv 2610.11539
- URL: https://arxiv.org/abs/2610.11539
- Last verified: 2026-12-29 (lead, abstract; the authors work at a
  UI-tool vendor)
- Models: 15 models, including Claude Opus 5.5 and Fable 5.1.
- Supports: default output is appropriate and repetitive across models.
  Grounds "your defaults converge on a small set of looks" in step 6.

### Li et al., SkillsBench, arXiv 2602.12670
- URL: https://arxiv.org/abs/2602.12670
- Last verified: 2026-12-29 (lead, abstract; the breakdown by skill size
  is from the authoring skill's shared ledger)
- Models: models to mid-2026. The benchmark has no design tasks.
- Supports: the shape of this skill, a short process with references on
  demand. Compact and standard skills gained more than comprehensive ones.
  The transfer to design work is an inference.

### Dow et al., "Parallel Prototyping Leads to Better Design Results" (2010)
- URL: https://hci.stanford.edu/publications/2010/parallel-prototyping/ParallelPrototyping2010.pdf
- Last verified: 2026-12-29 (lead, raw: saved text of the paper)
- Vintage: 33 participants, web advertisements, no professional designers.
- Supports: designs made in parallel got 445.0 clicks per million
  impressions against 397.9 for designs made in series (p < 0.05), and were
  more diverse. Grounds step 5.

### Tohidi, Buxton, Baecker, Sellen, "Getting the Right Design and the Design Right" (CHI 2006)
- URL: https://www.billbuxton.com/rightDesign.pdf
- Last verified: 2026-12-29 (lead, raw: saved text of the paper)
- Vintage: 48 participants.
- Supports: people criticize more freely when they see several designs; a
  usability test finds errors and does not supply design ideas. Grounds
  step 5 and the third limit in critique.md.

### NN/g, "Parallel & Iterative Design" (2024-12-03)
- URL: https://www.nngroup.com/articles/parallel-and-iterative-design/
- Last verified: 2026-12-29 (strand)
- Supports: three to five alternatives before iteration. The skill's "two
  to four" is an author's choice between this figure and the four
  directions in the Anthropic guide.

### Process models
- URLs: https://www.designcouncil.org.uk/our-resources/the-double-diamond/ ,
  https://cdn.standards.iteh.ai/samples/77520/8cac787a9e1549e1a7ffa0171dfa33e0/ISO-9241-210-2019.pdf ,
  http://www.jjg.net/elements/pdf/elements_ch02.pdf ,
  https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works ,
  https://www.aiga.org/sites/default/files/2021-03/Design-Business-and-Ethics.pdf
- Last verified: 2026-12-29 (strand, with paraphrases and not verbatim
  quotes; the lead read the saved text of the ISO contents page and of
  Garrett's chapter 2)
- Supports: the order of the steps. ISO 9241-210 puts "understand and
  specify the context of use" first. Garrett's planes run strategy, scope,
  structure, skeleton, surface, and a lower plane limits the one above.
  AIGA lists the contents of a brief. Grounds steps 3 and 4. No outcome
  study of the order was found.

### First impressions and familiar layouts
- URLs: https://research.google/blog/users-love-simple-and-familiar-designs-why-websites-need-to-make-a-great-first-impression/ ,
  https://kgajos.seas.harvard.edu/papers/reinecke13aesthetics.pdf
- Last verified: 2026-12-29 (strand; Tuch et al. 2012 through a
  co-author's summary; Reinecke et al. 2013: 450 websites, 548 volunteers)
- Supports: a simple and familiar layout rates best at first sight. Grounds
  the treatment rule in step 1 (a tool gets a familiar, quiet design).

### NN/g, "Design Critiques" (2016-10-23)
- URL: https://www.nngroup.com/articles/design-critiques/
- Last verified: 2026-12-29 (strand)
- Supports: a critique judges against stated goals. Grounds "Restate the
  goal" in critique.md.

### Author's choices in SKILL.md
- The split into small, open, and review jobs, the single stop, the limit
  of three questions, "the purpose outranks the word", and the offer to
  write a design record. These come from the baseline observations of the
  creation pass and from the practice sources above. The pass record holds
  the observations; they are not evidence of a rate.

## references/structure.md

### Nielsen, "Checkboxes vs. Radio Buttons" (2004-09-26)
- URL: https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- Last verified: 2026-12-29 (lead, raw)
- Supports: radio buttons for "two or more options that are mutually
  exclusive"; "Use checkboxes and radio buttons only to change settings,
  not as action buttons"; "Always offer a default selection for radio
  button lists".

### NN/g, "Toggle-Switch Guidelines" (2018-07-29)
- URL: https://www.nngroup.com/articles/toggle-switch-guidelines/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "Toggle switches should take immediate effect and should not
  require the user to click Save or Submit"; "Separate controls that
  produce instant results from those that require clicking a command
  button"; short, direct labels.

### NN/g, "Listboxes vs. Dropdown Lists" (2020-04-12)
- URL: https://www.nngroup.com/articles/listbox-dropdown/
- Last verified: 2026-12-29 (lead, raw)
- Supports: for 5 or fewer options, radio buttons or checkboxes and not a
  list control.

### Apple Human Interface Guidelines: Toggles, Buttons, Accessibility
- URLs: https://developer.apple.com/design/human-interface-guidelines/toggles ,
  https://developer.apple.com/design/human-interface-guidelines/buttons ,
  https://developer.apple.com/design/human-interface-guidelines/accessibility
- Last verified: 2026-12-29 (lead, raw: the JSON data files of the pages)
- Supports: "Use the switch toggle style only in a list row"; "In general,
  don't replace a checkbox with a switch"; more than about five radio
  options: use a pop-up button; "Keep the number of prominent buttons to
  one or two per view"; style, not size, for prominence; no primary role
  for a destructive button; control size 44x44 pt on iOS and iPadOS, with a
  28x28 pt minimum.

### Microsoft, Windows app design: toggle switches, radio buttons
- URLs: https://learn.microsoft.com/en-us/windows/apps/design/controls/toggles ,
  https://learn.microsoft.com/en-us/windows/apps/design/controls/radio-button
- Last verified: 2026-12-29 (lead, raw)
- Supports: a toggle switch for a binary setting that takes effect
  immediately; a checkbox when the user must do one more step; two radio
  buttons for on/off or yes/no become one check box or toggle switch.

### W3C, ARIA Authoring Practices Guide, switch pattern
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/switch/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "it is critical the label on a switch does not change when its
  state changes"; `aria-checked` on a switch; a switch on
  `input[type="checkbox"]` uses `checked`.

### GOV.UK Design System, radios
- URL: https://design-system.service.gov.uk/components/radios/
- Last verified: 2026-12-29 (summary only: the wording "Do not pre-select
  radio options" came from a search summary)
- Supports: no default selection for a question. With Nielsen 2004 (a
  default for a setting), grounds the rule "a setting has a current value".

### Android Developers, accessibility
- URL: https://developer.android.com/guide/topics/ui/accessibility/apps
- Last verified: 2026-12-29 (lead, raw)
- Supports: a touch target of at least 48dp x 48dp.

### NN/g, "Proximity Principle in Visual Design" (2020-08-02)
- URL: https://www.nngroup.com/articles/gestalt-proximity/
- Last verified: 2026-12-29 (lead, raw)
- Supports: near elements read as related; "Far-Away Elements Appear
  Unrelated, Are Easily Overlooked". The rules "do not split a pair" and
  "give a key where the code is" are author's choices that apply this
  principle.

### Nielsen, "Progressive Disclosure" (2006-12-03)
- URL: https://www.nngroup.com/articles/progressive-disclosure/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "designs that go beyond 2 disclosure levels typically have low
  usability".

### Hurff, the UI stack (2015-08-17)
- URL: https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/
- Last verified: 2026-12-29 (lead, raw)
- Supports: the five states: ideal, empty, error, partial, loading.

### Nielsen, "Response Times: The 3 Important Limits" (1993)
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- Last verified: 2026-12-29 (lead, raw)
- Supports: 0.1 second, 1.0 second, and 10 seconds as the three limits.

### NN/g, "Skeleton Screens 101" (2023-06-04)
- URL: https://www.nngroup.com/articles/skeleton-screens/
- Last verified: 2026-12-29 (lead, raw)
- Supports: no indicator for a load of less than 1 second; spinners for 2
  to 10 seconds; a progress bar for more than 10 seconds; skeletons for
  full-page loads under 10 seconds.

### Forms
- URLs: https://baymard.com/blog/required-optional-form-fields ,
  https://alistapart.com/article/inline-validation-in-web-forms/
- Last verified: 2026-12-29 (strand; Wroblewski 2009 tested 22 users)
- Supports: mark required and optional fields; validate after the user
  completes the field.

### NN/g, "Error-Message Guidelines" (2023-05-14)
- URL: https://www.nngroup.com/articles/error-message-guidelines/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "Display the error message close to the error's source";
  "Preserve the user's input".

### Nielsen, "Confirmation Dialogs Can Prevent User Errors — If Not Overused" (2018-02-18)
- URL: https://www.nngroup.com/articles/confirmation-dialog/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "Do not use confirmation dialogs for routine actions"; be
  specific; offer undo.

### Popular rules that are not findings (structure)
- URLs: https://www.nngroup.com/articles/3-click-rule/ ,
  https://www.nngroup.com/articles/short-term-memory-and-web-usability/ ,
  https://www.nngroup.com/articles/scrolling-and-attention/
- Last verified: 2026-12-29 (strand)
- Supports: the three-click rule has no support in data; 7 ± 2 is a wrong
  reading for menus; users scroll, and 57% of view time was above the fold
  (2018, 120 participants), which the skill states as "most view time is
  still near the top".

### Not sourced
- "Tabs or a segmented control" for a few views of the same content: from
  Apple's segmented-control page (strand) and general practice.
- The "Words" section: practice from the error-message and toggle sources
  above. No separate source.

## references/visual.md

### NN/g, "5 Principles of Visual Design in UX" (2020-03-01)
- URL: https://www.nngroup.com/articles/principles-visual-design/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "use 2–3 typeface sizes" for a clear hierarchy; "no more than
  3 different sizes".

### NN/g, "Visual Hierarchy in UX" (2021-01-17)
- URL: https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
- Last verified: 2026-12-29 (strand)
- Supports: the squint or blur check. The skill labels it a habit.

### Butterick, "Summary of key rules"
- URL: https://practicaltypography.com/summary-of-key-rules.html
- Last verified: 2026-12-29 (lead, raw)
- Supports: body text 15–25 px on the web; line spacing 120–145%; line
  length 45–90 characters; 5–12% letterspacing for capitals; capitals for
  less than one line; bold and italic rarely.

### Rutter, "The Elements of Typographic Style Applied to the Web", 2.1.2
- URL: http://webtypography.net/2.1.2
- Last verified: 2026-12-29 (lead, raw)
- Supports: Bringhurst's 45 to 75 characters for one serif column, with 66
  as the ideal.

### Refactoring UI, "Building Your Color Palette"
- URL: https://www.refactoringui.com/previews/building-your-color-palette
- Last verified: 2026-12-29 (lead, raw)
- Supports: 8–10 shades of grey; 5–10 shades of a colour; define the
  shades up front.

### Colour roles and colour spaces
- URLs: https://developer.android.com/design/ui/mobile/guides/styles/color ,
  https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale ,
  https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl
- Last verified: 2026-12-29 (strand; the Material Design 3 pages did not
  render, so Material is read through the Android documentation)
- Supports: colours named by role; one job for each step of a scale;
  shades made in a perceptual space, because HSL lightness misleads.

### Apple Human Interface Guidelines: Dark Mode, Typography
- URLs: https://developer.apple.com/design/human-interface-guidelines/dark-mode ,
  https://developer.apple.com/design/human-interface-guidelines/typography
- Last verified: 2026-12-29 (Dark Mode: lead, raw. Typography: strand.)
- Supports: dark colours "aren't necessarily inversions of their light
  counterparts"; base and elevated backgrounds show depth; avoid light
  font weights.

### NN/g, "Executing UX Animations: Duration and Motion Characteristics" (2020-02-09)
- URL: https://www.nngroup.com/articles/animation-duration/
- Last verified: 2026-12-29 (lead, raw, for the duration; strand for the
  easing)
- Supports: "most animations should be in the range of 100–500 ms"; ease
  out for an element that enters.

### Tokens, scales, and spacing
- URLs: https://raw.githubusercontent.com/material-components/material-web/main/docs/theming/README.md ,
  https://alistapart.com/article/more-meaningful-typography/ ,
  https://spec.fm/specifics/8-pt-grid
- Last verified: 2026-12-29 (strand)
- Supports: three tiers of tokens (reference, system, component); a
  modular type scale, "tools—not dogma"; the 8-point grid as a convention.

### Mall, "Art Direction and Design" (2010-11-02)
- URL: https://alistapart.com/article/art-direction-and-design/
- Last verified: 2026-12-29 (strand)
- Supports: the two separate questions in "Direction for an expressive
  page". One essay.

### Popular rules that are not findings (visual)
- URLs: https://www.nngroup.com/articles/color-enhance-design/ ,
  https://ianstormtaylor.com/design-tip-never-use-black/
- Last verified: 2026-12-29 (strand)
- Supports: no origin was found for 60-30-10 in interface work; "never use
  black" rests on one 2012 essay; no source gives a number of typefaces.

### Not sourced
- The 16 px browser default and tabular figures: general knowledge, not
  checked in this pass.
- "One or two tools for each level", "make secondary content quieter",
  and "most of an interface is neutral": practice from Refactoring UI
  (summary only).

## references/accessibility.md

### W3C, Web Content Accessibility Guidelines 2.2
- URL: https://www.w3.org/TR/WCAG22/
- Last verified: 2026-12-29 (lead, raw: the Recommendation dated
  2024-12-12)
- Supports: each row of the table (1.4.1, 1.4.3, 1.4.4, 1.4.10, 1.4.11,
  1.4.12, 1.4.13, 2.1.1, 2.1.2, 2.2.2, 2.4.7, 2.4.11, 2.5.7, 2.5.8, 3.2.2,
  3.3.1, 3.3.2, 4.1.2), the 44 by 44 CSS px of 2.5.5 (AAA), the spacing
  exception of 2.5.8, and the formulas for relative luminance and contrast
  ratio. The pixel sizes of large text (24 px, 18.7 px) are arithmetic
  from 1 pt = 4/3 px, not text of the standard.

### MDN, `forced-colors`
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors
- Last verified: 2026-12-29 (strand; page modified 2026-04-20)
- Supports: forced colours mode sets `box-shadow` to none and removes
  background images that are not URL-based.

### Native elements and automated scans
- URLs: https://www.w3.org/TR/using-aria/ ,
  https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/ ,
  https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- Last verified: 2026-12-29 (strand)
- Supports: a native element before ARIA; an automated scan finds a part
  of the failures (Deque: 57% of issues by volume, from its own tool and
  data; a UK government test of 10 tools: 41% for the best tool). The
  skill states no figure.

### Terminal accessibility
- URLs: https://storage.googleapis.com/gweb-research2023-media/pubtools/6065.pdf ,
  https://github.blog/engineering/user-experience/building-a-more-accessible-github-cli/
- Last verified: 2026-12-29 (strand; Sampath, Merrick, Macvean, CHI 2021;
  GitHub, 2025-05-02)
- Supports: a screen reader reads terminal output as text without
  structure; spinners are read as characters; static progress text helps.

## references/terminal.md

### Command Line Interface Guidelines
- URL: https://clig.dev/
- Last verified: 2026-12-29 (lead, raw)
- Supports: the conditions that turn colour off (not a TTY, `NO_COLOR`,
  `TERM=dumb`, `--no-color`); messages to stderr; print something in less
  than 100 ms, and before a network request; the most important
  information at the end; no animation when stdout is not a terminal;
  prompts only when stdin is a TTY, with `--no-input`; the mild, moderate,
  and severe levels of danger, and dry run; `-h` and `--help`; "Lead with
  examples"; concise help when a command that needs arguments gets none;
  full-length versions of all flags; the standard flag names; `LINES` and
  `COLUMNS` for output that depends on screen size.

### NO_COLOR
- URL: https://no-color.org/
- Last verified: 2026-12-29 (lead, raw)
- Supports: `NO_COLOR`, when present and not an empty string, prevents
  colour; user configuration and flags override it.

### Heroku, CLI style guide
- URL: https://devcenter.heroku.com/articles/cli-style-guide
- Last verified: 2026-12-29 (lead, raw; page updated 2026-12-18)
- Supports: output for a person stays usable with `grep`; stdout for
  output and stderr for warnings, errors, and out-of-band information;
  after general availability, add to output and do not change it.

### GitHub Primer, CLI guidelines
- URL: https://primer-77f4a8f281-26441320.drafts.github.io/native/cli/foundations
- Last verified: 2026-12-29 (strand; a preview build of 2023-01-31)
- Supports: the piped form of a command: no colour, state as text, no
  truncation, no header. Grounds the "Two audiences" table.

### Evans, "\"Rules\" that terminal programs follow" (2024-11-26)
- URL: https://jvns.ca/blog/2024/11/26/terminal-rules/
- Last verified: 2026-12-29 (lead, raw)
- Supports: "TUIs should quit when you press q"; "don't use more than 16
  colours", because a colour given as a hex code can clash with the
  user's background.

### Width, progress, and full-screen programs
- URLs: https://mitchellh.com/writing/grapheme-clusters-in-terminals ,
  https://evilmartians.com/chronicles/cli-ux-best-practices-3-patterns-for-improving-progress-displays ,
  https://ratatui.rs/concepts/backends/alternate-screen/ ,
  https://raw.githubusercontent.com/jesseduffield/lazygit/master/docs/Config.md ,
  https://textual.textualize.io/FAQ/
- Last verified: 2026-12-29 (strand; the lead read the Ratatui definition
  of the alternate screen)
- Supports: terminals do not agree on the width of emoji; remove a spinner
  when the work ends; a full-screen program uses the alternate screen and
  restores the terminal; arrow keys and vim keys for the same action, `?`
  for help, `/` for search (lazygit, k9s); some key combinations do not
  reach the program, and mouse capture removes text selection (Textual).

### Hu et al., interaction cost of generated TUIs, arXiv 2610.05047
- URL: https://arxiv.org/abs/2610.05047
- Last verified: 2026-12-29 (lead, abstract; preprint)
- Models: 45 generated TUIs, 2026.
- Supports (context only): generated TUIs "can implement correct
  functionality while still requiring usability improvements".

### Not sourced
- 80 by 24 as the size to design for first: a convention.
- "End with the answer in one line": an author's choice that applies
  clig.dev's rule on the end of the output.

## references/critique.md

### NN/g, "Cognitive Walkthroughs" (2022-02-13)
- URL: https://www.nngroup.com/articles/cognitive-walkthroughs/
- Last verified: 2026-12-29 (lead, raw)
- Supports: the four questions of the walkthrough.

### Nielsen, "10 Usability Heuristics for User Interface Design"
- URL: https://www.nngroup.com/articles/ten-usability-heuristics/
- Last verified: 2026-12-29 (lead, raw, for the ten names; the question
  beside each name is the author's paraphrase)
- Supports: the ten heuristics.

### Nielsen, heuristic evaluation (1994-11-01)
- URL: https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/theory-heuristic-evaluations/
- Last verified: 2026-12-29 (strand)
- Vintage: studies of the early 1990s.
- Supports: one evaluator finds approximately 35% of the problems.
  Grounds the first limit in critique.md, which states no figure.

### Not sourced
- The order of the ten checks is the author's synthesis: Garrett's rule
  that a lower plane limits the plane above it, applied to a view. No
  source tests the order.

## references/claude-code.md

### Measured on one machine (2026-12-29)
- Environment: Google Chrome 159.0.8154.112, tmux 3.6, `script` from
  util-linux 2.41.3, Claude Code 2.1.346, Linux.
- Supports: `--headless=new --window-size --screenshot` writes a capture;
  with `--window-size=320,…` and with `375,…` the page reported
  `innerWidth` 500, and the picture was 320 px wide, so the layout was
  cropped; a wrapper page with an `iframe` of `width: 320px` gave
  `innerWidth` 320; `--force-dark-mode` made
  `prefers-color-scheme: dark` match; `--dump-dom` with
  `--virtual-time-budget=2000` printed a document that a script in the
  page had changed; `tmux new-session -d -x 80 -y 24`, `send-keys`, and
  `capture-pane -p` worked on a curses program; `script -qc` gave the
  command a terminal.
- Not exercised: the browser pane tools of the desktop app. Their
  description here comes from the tool descriptions of the session, which
  say that a static local page renders in the light scheme only.

## Design reasons (creation pass, 2026-12-29)

What the creation pass decided and why, for the next pass that changes the
skill. The read-status words are those of the creation pass above.

### Why a skill, and why this shape

- **A skill and not a rule.** The guidance is longer than a few lines and
  applies to design work only. A rule loads in each session.
- **Not the vendor plugin alone.** Anthropic's `frontend-design` v1.1.1
  (lead, raw) covers the visual direction of a new page. Its text has no
  rule for control choice, placement, states, a critique method, or
  terminal interfaces.
- **Not a prompt alone.** The Opus 5.5 guide (lead, raw) says that a
  general instruction such as "avoid a generic AI look" mostly swaps one
  default for another. A prompt also does not carry a procedure from one
  session to the next.
- **A short process, with knowledge on demand.** SkillsBench (lead,
  abstract; breakdown from the authoring skill's shared ledger): the mean
  pass rate rose from 33.9% to 50.5% with curated skills; compact skills
  gained 19.0 points, standard skills 21.5, and comprehensive skills 0.7.
  The benchmark has no design tasks.
- **A hook can come later.** A skill states a check. It cannot enforce the
  time of the check. Two community skills below enforce their checks with
  a hook or a script.

Three hypotheses were weighed before the draft:

| Hypothesis | Verdict | Public evidence |
|---|---|---|
| Models know the principles, skip the professional process, and use defaults | Mostly supported | Anthropic and OpenAI state this cause. Design Creativity Bench finds output appropriate and repetitive. |
| Models lack the knowledge | Supported in three narrow places | Weak diagnosis of usability in a picture (UXBench). Functional UX principles that a prompt gives are mostly not built (Design Theater). Exact thresholds are easy to recall wrongly (the author's inference, with no source). |
| A vendor skill or a better prompt is sufficient | Partly | See "Not the vendor plugin alone" above |

The strongest case against the skill:

- The Opus 4.8 guide (by search extract) says that a newer model needs
  less frontend guidance than older models.
- SkillsBench (strand): "13 of 87 tasks show negative Skills deltas", with
  the common cause "a single 'correct' pipeline without applicability
  boundaries or lightweight fallbacks". This is the reason for the three
  job kinds and for the section "Keep the process in proportion".
- A fixed list of things to avoid produces a new sameness. See the note
  under "Default looks to notice" in visual.md.

### Existing design skills that the pass reviewed

None has an independent measurement of its effect. The evidence that each
one gives is example pictures or the author's statement.

| Skill | URL | Read | What it is |
|---|---|---|---|
| `frontend-design` v1.1.1, Anthropic | https://github.com/anthropics/skills/tree/main/skills/frontend-design | lead, raw, for v1.1.1; strand for the earlier versions | One file: subject first, a list of current default looks, a token plan, a review of the plan, self-critique with screenshots, UX writing. The 2025-12 version had one "never" list and no critique step. The 2026-06 version told the model to plan in private; the 2026-09 version removed that and added "confirm with the client". |
| `frontend-skill`, OpenAI | https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4 | strand | A step before the build (visual thesis, content plan, interaction thesis), then rules for landing pages and for applications. Added to `openai/skills` on 2026-03-20 and removed on 2026-04-23; the commit gives no reason. |
| Frontend prompt guide for GPT-5.5, OpenAI | https://developers.openai.com/api/docs/guides/frontend-prompt | strand | Prompt text, with a screenshot check before the end of the work |
| Web Interface Guidelines, Vercel | https://github.com/vercel-labs/web-interface-guidelines | strand | A list of rules for interactions, forms, layout, and copy. Not a process. |
| DESIGN.md, Google Labs | https://github.com/google-labs-code/design.md | strand | A file format for a project's design tokens and design prose, with a lint command that checks token references and contrast. Version "alpha". |
| Impeccable, Paul Bakaus | https://github.com/pbakaus/impeccable | strand | Started from Anthropic's skill. A core file, many commands, questions first that it stores in a project file, and a hook that scans each edited UI file with fixed rules. Web only. Its author says that it is strongest on interfaces that exist. |
| taste-skill, Leonxlnx | https://github.com/Leonxlnx/taste-skill | strand | A script draws one design direction from a fixed library, and a second script checks the page in a browser at several widths. A finish gate runs as a hook. |
| ui-ux-pro-max, nextlevelbuilder | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | strand | A knowledge base of styles, palettes, and font pairs, with a search script |
| Skills of Emil Kowalski | https://github.com/emilkowalski/skills | strand | Process skills: several prototypes with a switcher, research on how the best products solve the problem, tests with worst-case data |
| Figma, guide for its MCP server | https://github.com/figma/mcp-server-guide | strand | A required flow: get the design context, get a screenshot, build with the project's tokens and components, compare with the screenshot before the end |

Patterns across these skills, and what this skill took from them:

- Each vendor skill moved from a list of bans to a process. This skill has
  no list of bans in its body.
- The larger ones load knowledge on demand. This skill keeps knowledge in
  reference files.
- Two community skills, Impeccable and taste-skill, enforce their checks
  outside the prompt. This skill has no script and no hook. Add one if a
  later pass shows that a check does not run.
- Two of them keep a project file for design decisions. This skill updates
  a design record that exists, and it offers to write one.

### Disagreements between sources, and the default that the skill chose

| Subject | Positions | Reason for the difference | Default in the skill |
|---|---|---|---|
| Switch or checkbox for one setting | Microsoft: switch. Apple on macOS: checkbox. NN/g: switch only for an instant effect. | Platform conventions | Decide by "does it apply at once?", then follow the platform (structure.md) |
| Default selection in a radio group | Nielsen 2004: always. GOV.UK: never. | A setting has a current value. A question does not. | A default for a setting, none for a question (structure.md) |
| Line length | Bringhurst: 45 to 75. Butterick: 45 to 90. | Bringhurst limits his figure to one serif column | 45 to 90, with 45 to 75 for long reading (visual.md) |
| A list of things to avoid | Anthropic in 2025: use one. Anthropic in 2026: a general ban moves the default. | The 2025 list produced a new default | A dated list to notice a default, not a list of bans (visual.md) |
| A revision loop on screenshots | Sansford et al.: it helps over three cycles. RubSE: an open loop damages other regions. | A separate critic and three rounds, against open self-revision | One scoped fix for each round, three rounds at most (step 8) |
| One direction or several | Some identity designers show one. Dow et al. and Tohidi et al. support several. | The studies test the design process, not a presentation to a client | Two to four rough options and one recommendation (step 5) |
| Familiar or distinctive | Tuch et al. and Reinecke et al.: familiar rates best at first sight. Mall: generic work is forgotten. | Different measures | Familiar for a tool, a direction of its own for an expressive page (step 1) |
| Contrast method | The WCAG 2 ratio. APCA. | APCA is in no W3C standard, and WCAG 3 is an incomplete draft | The WCAG 2.2 ratios (accessibility.md) |
| Terminal palette | 16 ANSI colours. Truecolor, as in Textual and btop. | Respect for the user's theme, against full control | 16 colours (terminal.md) |
| Output by device | GNU standards: do not change behaviour by output device. clig.dev and others: detect a terminal. | GNU puts device independence first | Detect a terminal, and give a flag for each behaviour (terminal.md) |
| Ask or decide | Anthropic's skill in 2026-06: plan in private. In 2026-09: confirm with the client. | Anthropic changed its position | Ask only for a missing fact, and stop one time before an open job (steps 3 and 5) |

### Evidence that the pass read and the skill does not state

- **WebAIM Million, February 2026** (https://webaim.org/projects/million/,
  strand): 95.9% of 1,000,000 home pages had detected WCAG 2 failures, and
  low-contrast text was on 83.9%. Reason for the contrast and target
  checks in step 8.
- **First impressions.** Lindgaard et al. 2006 (summary only): people form
  an opinion of visual appeal in approximately 50 ms. Kurosu and Kashimura
  1995 (https://chi1995.chistatic.hosting.acm.org/proceedings/shortppr/mk_bdy.htm,
  strand): a correlation of 0.589 between apparent beauty and apparent
  usability. Tuch et al. 2012 (80 participants, through a co-author's
  summary): the opposite direction after real use. NN/g
  (https://www.nngroup.com/articles/aesthetic-usability-effect/, strand):
  good looks make users forgive minor problems, not large ones.
- **Tests with users.** Nielsen 2000
  (https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/,
  strand): 5 users find 85% of problems under his model. Faulkner 2003
  (summary only): some sets of 5 found 55%. The skill names a test with
  users only as a limit in critique.md.
- **Design Creativity Bench** (lead, abstract): originality 0.592 for
  pairs of models against 0.764 for pairs of a human and a model; creative
  range 0.581 against 0.902 for humans; appropriateness above 90%.
- **Design Theater** (lead, abstract): tools built approximately half of
  the UX principles that a prompt gave, and four of five tools built 6% or
  fewer of the functional ones.
- **UICrit**, Duan et al., UIST 2024 (https://arxiv.org/abs/2407.08850,
  strand; models of 2024): feedback from models did not match human
  evaluators; examples of designer critiques improved it.
- **Figma, Code Connect measurement**
  (https://www.figma.com/blog/the-benefits-of-code-connect-in-mcp/, strand,
  through a fetch summary; Claude Sonnet 4.5 and Opus 4.7; 27 cases; a
  vendor's measurement of code quality, not of visual quality): context
  from the design system reduced the median task time by 19.6%. Context
  for step 2, which reads the tokens and components that exist.
- **Claude Code best practices**
  (https://code.claude.com/docs/en/best-practices, strand): give the agent
  a way to check its work, and a browser screenshot is one such check.
  Context for step 8.
- **Design Tokens specification** (lead, raw): the first stable version,
  2025.10, of 2025-10-28
  (https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/).
  The skill names no token file format.

### Sources that the pass did not open

A later pass that depends on one of these must read it first.

- Material Design 3 guidance: the pages did not render for the fetch tool.
  Material is read through the Android documentation only.
- Books, quoted through secondary sources: Bringhurst (through Rutter),
  Müller-Brockmann, Williams, Cooper (through Dubberly), and Connor and
  Irizarry (through NN/g).
- Summary only: Refactoring UI's "7 tips" article, Lindgaard 2006,
  Faulkner 2003, MacLean et al. 1991 on design rationale, "12 Factor CLI
  Apps" (the fetch returned an error), MDN on tabular figures, the date of
  the European Accessibility Act, and the vendor lists for handoff and
  design QA.
- The bodies of the arXiv papers. The lead read abstracts, so the values
  for each model in their tables are not verified.
- The process sources (Design Council, ISO 9241-210, d.school, AIGA,
  GOV.UK) came back from the strand as paraphrases, not verbatim quotes.

### What the pass did not find

- No published measurement compares output with and without a design
  skill. Vendor pages show pairs of pictures.
- No study compares instructions that give knowledge with instructions
  that give a process, for interface work. The choice of a process skill
  rests on SkillsBench, which has no design tasks, and on the direction
  that the vendor skills took.
- The studies of models as judges of a picture use models up to mid-2026.
  None repeats the tests on Claude Opus 5.6 or Fable 5.2.
- No frontend section for Opus 5.6 or Fable 5.2 in the Claude prompting
  guides. The newest vendor text is for Opus 5.5.
- No design system documents the conventions of whole genres, such as the
  layer controls of a map. Only library conventions exist, so step 4 tells
  the agent to look at the leading products of the genre.

What would change the shape of the skill: a baseline in which current
models pass the test tasks with no skill, or a measurement with no
difference between the arms.
