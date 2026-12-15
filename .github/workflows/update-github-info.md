---
name: update-github-info
description: Keep the GitHub Info page current with practical, verified updates from GitHub Blog and Changelog.
intent: Help developers learn GitHub faster with practical guidance grounded in recent official updates.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona] "
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

For each scheduled or manually requested run:

1. Read `notes/mona-notes.md` and `site/content/github-info.md`.
2. Use web fetch to read https://github.blog/latest/,
   https://github.blog/changelog/, and the Awesome Copilot workflows page at
   https://awesome-copilot.github.com/workflows/.
   Use only information verified on those pages. If any page cannot be fetched
   or its relevant details cannot be verified, report the run incomplete and do
   not propose changes.
3. Select only recent updates that are useful to developers learning GitHub,
   especially collaboration, Copilot, or GitHub Actions. Keep summaries short
   and practical. Include a direct source link for every update derived from
   the Blog, Changelog, or Awesome Copilot workflows; include its publication date when available. Do not
   invent details or repeat an update already represented on the page.
4. Update only `site/content/github-info.md`, preserving its existing purpose
   and organization. Keep the themes accurate and current, and include only
   relevant, verified recent stories.
5. Before proposing a pull request, check for an open pull request that already
   proposes materially equivalent changes to this file. If one exists, or if
   there is no useful verified change to make, call `noop` with a brief reason.
6. When the file has a useful change and no equivalent open pull request exists,
   use the configured `create-pull-request` safe output to open one for Mona's
   review. Use a pull request title that mentions Mona or GitHub Info, for
   example "Update Mona's GitHub Info". Summarize the changes and    link the supporting Blog, Changelog, or
      Awesome Copilot sources in the PR description.

Do not modify other files, write directly to the repository, or merge the pull
request. Never create a PR from incomplete or unverified evidence.
