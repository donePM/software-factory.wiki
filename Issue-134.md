# Setup turns on the GitHub wiki automatically

With the docs target `wiki`, `/factory:setup` now turns on the wiki of the repo when it is off. You do not need to run `gh repo edit` yourself. Issue: #134.

## How to use it
1. Run `/factory:setup` and pick "GitHub wiki" as the docs target.
2. Read the preview. When the wiki is off, the report shows `enableWiki: true`. This means setup will turn on the wiki.
3. Approve the apply question.
4. Setup runs `gh repo edit <owner>/<repo> --enable-wiki` and checks the wiki again.
5. If the wiki repo does not exist yet, create the first page in the browser at `https://github.com/<owner>/<repo>/wiki`. GitHub creates the wiki repo only after the first page exists, and it has no API for wiki pages. Setup cannot do this step.

## If it fails
When `gh repo edit` fails, the `wiki` check has `ok: false`. Its `detail` starts with `gh repo edit failed:` and shows the first line of the error. Its `fix` says that you need admin rights. Open `https://github.com/<owner>/<repo>/settings`, turn on Wikis, and run `/factory:setup` again. The setup stays valid.

## What changed
- `setup` has a new report field `enableWiki`.
  - Preview (`apply: false`) with the wiki target: `true` when the wiki is off, `false` when it is on. The preview changes nothing.
  - Apply: `true` only when setup turned on the wiki.
  - Without the wiki target: `false`, and the preview makes no `gh repo view` call.
- After the enable call, setup runs the wiki check again. The report field `wiki` is the result of this second check.
- When the wiki is already on, setup makes no `gh repo edit` call.
- The `setup` tool description and the setup skill (preview and result steps) mention the new behavior.
- `doctor` still only checks. It does not change repo settings.
