---
name: update-github-info
description: Draft practical GitHub Info website updates for Mona from official GitHub sources.
intent: Keep Mona's GitHub Info website current with concise, practical guidance supported by official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  fallback-models:
    - gpt-5.6-luna
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona] "
    draft: true
    fallback-as-issue: false
    base-branch: main
    allowed-files:
      - site/content/github-info.md
  noop:
  threat-detection:
    engine:
      id: copilot
      fallback-models:
        - gpt-5.6-luna
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before editing.

Use web-fetch to review these sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Select recent items that add practical value for developers and fit the site's focus. Verify details from the linked source pages, avoid repeating existing coverage, and do not infer unsupported product behavior.

Update only `site/content/github-info.md`. Keep additions short and practical, preserve its existing themes, and link each update to its GitHub Blog or GitHub Changelog source.

When there is a meaningful, source-supported change, use `safe-outputs` with `create-pull-request` to open a draft pull request targeting `main` for Mona to review. Use a title that identifies Mona or GitHub Info, and summarize the updates with their source links. Do not write directly to `main`, commit, push, or merge. If there is no relevant new information or the file needs no change, call `noop` with a brief reason instead of opening a pull request.
