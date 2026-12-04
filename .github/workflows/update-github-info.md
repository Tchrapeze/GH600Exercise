---
name: update-github-info
description: Propose concise, sourced updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page useful to developers with concise updates from official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
network:
  allowed:
    - awesome-copilot.github.com
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    max: 1
    draft: false
    reviewers:
      - mona
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before editing. Fetch these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent announcements that offer practical value to developers and are not already represented on the page. Verify details from the official source pages, keep summaries short and practical, and link each addition to its source. Preserve the page's existing structure and useful content; do not speculate, repeat existing items, or make unrelated edits.

If either source cannot be accessed, or there is no new, useful, verifiable information to add, make no changes and call `noop` with a brief reason.

When the page has meaningful updates, edit only `site/content/github-info.md` and open one pull request requesting review from Mona (`mona`). Include a concise title and explain the updates with links to their official sources. Submit the pull request only through the configured `create-pull-request` safe output; never write directly to the default branch or use another write mechanism.
