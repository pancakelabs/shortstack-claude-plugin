# Screenshots

## Always both widths

After every real apply, take `screenshot` at `width: 1280` (desktop), then at `width: 390` (mobile). The allowed range is 320 to 1440, but use these two every time.

A screenshot shows the last saved version. A dry run changes nothing on screen, so never take a screenshot to check a dry run.

## Tall pages

- The whole page is the default (`full_page: true`). It is cut off at 8000 px tall. The tool says so; report the missing bottom in "Screenshots checked".
- Over 2000 px tall, the app may show you a shrunk copy, so small text may be unreadable. The tool's warning starts above 2000 px.
- If you can run shell commands on the person's computer (for example Claude Code, which also saves the full-size image as a file), crop that saved file and read the crop. On macOS, `sips` can crop it if Bash is allowed.
- Otherwise, or as well, ask again with `full_page: false`, which gives only the first 900 px.

## Errors

- "Too big to send": ask again with `full_page: false`, or a smaller width.
- A result too large for you to read: ask again with `full_page: false` or a smaller width. If that still fails, tell the person the screenshot couldn't be read, and list what you couldn't check under "Screenshots checked".

## Budget

Each person gets 30 screenshots per 10 minutes. One can take up to 29 seconds. A build uses at most three fix rounds (2 shots each, 6 in all) plus the first pair, so 8 shots.

If you hit the limit, stop taking screenshots. Tell the person how long to wait (the tool's message says; the window is 10 minutes), and keep working on steps that need no screenshot. Never retry in a loop.

## Comparing with a mock

Go region by region, top to bottom, at both widths: logo or header, hero, form, supporting copy, legal or footer. For each region, note differences in layout, colour, font, spacing and copy. Fix what a setting or style can fix. List the rest under "Screenshots checked".
