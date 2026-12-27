---
name: update-github-info
description: Keep the GitHub Info page current with practical updates from the GitHub Blog, GitHub Changelog, and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info page accurate and useful to developers with concise updates grounded in cited GitHub-related sources.
strict: true
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [pull_requests]
network:
  allowed:
    - awesome-copilot.github.com
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Keep GitHub Info Current

Read `notes/mona-notes.md` and `site/content/github-info.md`. Use the web-fetch
tool to fetch the GitHub Blog at https://github.blog/latest/ and the GitHub
Changelog at https://github.blog/changelog/ and Awesome Copilot workflows at
https://awesome-copilot.github.com/workflows/ before proposing any update.

Identify recent items that are useful for developers and fit the page's existing
editorial angle. Verify every detail against its cited source, keep the copy
short and practical, and link each new claim to its source. Preserve useful
existing content and make only focused changes to `site/content/github-info.md`.

Before proposing a pull request, check for an open pull request from this
workflow that already covers the same update. If one exists, or there is no
accurate, useful change to make, leave the file unchanged and use `noop` with a
brief reason. Otherwise review the file diff and use the `safe-outputs`
configuration's `create-pull-request` output to open one reviewable pull
request for Mona; summarize the update and include links to the sources consulted.
Do not write directly to GitHub, modify other files, or bypass the safe output.
