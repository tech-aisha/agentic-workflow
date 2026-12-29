---
name: update-github-info
description: Refresh Mona's GitHub information page from current GitHub Blog sources
intent: Keep Mona's GitHub information page accurate and useful with current, source-backed GitHub news.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read
strict: true
model-routing: false
model: sonnet
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow Mona's editorial guidance.

Fetch the latest public information from:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical, developer-focused information.
Preserve useful existing content, add or revise the most relevant recent updates, and remove information that is clearly outdated.

Do not write directly to `main`. Create a pull request for Mona to review using the configured `create-pull-request` safe output.
Use a descriptive PR title and explain the changes and why they matter.

When information comes from the GitHub Blog or GitHub Changelog, include source context in the updated page. Link to the relevant source and note the source name and publication context when available.

Only change `site/content/github-info.md`. If there are no meaningful updates, make no changes and use `noop` rather than creating an empty pull request.
