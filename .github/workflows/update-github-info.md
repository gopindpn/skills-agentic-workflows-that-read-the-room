---
name: update-github-info
description: Keep the GitHub Info page current with practical, source-linked updates from official GitHub news.
intent: Keep Mona's GitHub Info page current with concise, practical guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model: gpt-5.6-luna-free-auto
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
    - copilot
safe-outputs:
  create-pull-request:
    title-prefix: "Update GitHub Info: "
    draft: false
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Then use web fetch
to read all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent, substantive updates that help developers learn GitHub faster
and fit the page's existing themes. Treat Awesome Copilot workflows as an
additional source alongside the GitHub Blog and Changelog. Use only facts
supported by these sources; keep summaries short and practical, and link each
new item to its source. Edit only `site/content/github-info.md`, preserving
useful existing content and its editorial style.

If none of the sources has a useful new item, or the page needs no material
update, call `noop` with a brief reason. If a required file or source cannot be
read, do not guess or make a partial update; report the task incomplete.

After editing, verify every added claim against its source and ensure the
proposed change touches only `site/content/github-info.md`. Open a pull request for Mona to review through the configured safe output, targeting `main` with a concise summary. Do not merge the pull request or write directly to `main`.
