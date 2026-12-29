# Claude Code

How to render, capture, measure, show, and ask when the interface-design
skill runs in Claude Code. Read this before step 2. Nothing here applies
in a different harness.

## Render and capture a web page

**In the desktop app**, use the browser pane tools when the session has
them. Start the project's dev server or a static server with
`preview_start`, set the viewport and the colour scheme with
`resize_window`, and take a screenshot. A static file opened directly
renders in the light scheme only, so serve the page to check the dark
scheme.

**In a terminal session**, use headless Chrome or Chromium:

```sh
google-chrome --headless=new --hide-scrollbars --window-size=1280,800 \
  --screenshot=/abs/path/wide.png file:///abs/path/index.html
```

- Add `--force-dark-mode` for the dark scheme.
- Add `--no-sandbox` only if Chrome does not start in a container.
- **Headless Chrome does not lay out a page narrower than 500 px.** With
  `--window-size=320,800` it lays the page out at 500 px and crops the
  picture, so the capture looks narrow and tests nothing. For a true narrow
  layout, write a wrapper page that holds the real page in an `iframe` with
  `width: 320px`, and capture the wrapper.
- Write captures to the scratch directory of the session, not into the
  project.

Read the image file to look at the capture.

## Measure in the page

To get the size of a target or a computed colour, run a script in the
page. In the desktop app, use the script tool of the browser pane. In a
terminal session, make a temporary copy of the page with a script that
writes its results into the document, then print the document with
`--dump-dom` in place of `--screenshot`. Add `--virtual-time-budget=2000`
so that the scripts of the page run before the print. Do not add a
measuring script to the project files.

## Capture a terminal interface

- `script -qc "<command>" /dev/null` runs a command with a terminal
  attached, on Linux. Pipe the result through `cat -v` to see the escape
  codes.
- `<command> | cat` shows the piped form.
- For a full-screen program, run it in a detached `tmux` session of a set
  size, send keys, and capture the pane:

  ```sh
  tmux new-session -d -s ui -x 80 -y 24 '<command>'
  tmux send-keys -t ui j j Enter
  tmux capture-pane -t ui -p
  tmux kill-session -t ui
  ```

  Add `-e` to `capture-pane` to keep the colour codes.

## Show the picture and ask

- Send the capture to the user with the file-sending tool when the session
  has one. Otherwise give the path of the file.
- Ask a question as plain text on the last line of the reply. A question
  tool can be turned off in the user's settings.

## A second design skill

Anthropic's `frontend-design` plugin gives visual direction for new web
pages. If it is loaded in the same session, this skill sets the order of
the steps. Use the plugin's advice inside step 6, for an expressive page.
