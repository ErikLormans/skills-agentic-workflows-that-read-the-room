---
name: update-github-info
description: Daily refresh of the GitHub Info page with news from the GitHub Blog, Changelog, and Awesome Copilot workflows, proposed as a pull request for Mona to review.
on:
  schedule:
    - cron: "0 7 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
strict: true
timeout-minutes: 15
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[update-github-info] "
    labels: [automation]
    draft: true
    allowed-files:
      - site/content/github-info.md
    if-no-changes: warn
---

# Update GitHub Info

You keep Mona's GitHub Info page current with the latest news from the GitHub Blog, the GitHub Changelog, and Awesome Copilot workflows. All changes must be proposed through a pull request for Mona to review — never write directly to the default branch.

## Steps

1. Read `notes/mona-notes.md` in the repository checkout and follow its editorial guidance for every change you draft.
2. Fetch https://github.blog/latest/ with web-fetch and identify the most noteworthy recent posts.
3. Fetch https://github.blog/changelog/ with web-fetch and identify the most noteworthy recent changelog entries.
4. Fetch https://awesome-copilot.github.com/workflows/ with web-fetch and identify noteworthy Copilot workflows worth highlighting.
5. Update `site/content/github-info.md` with the edit tool:
   - Keep summaries short and practical, aimed at helping developers learn GitHub faster.
   - Refresh the "Recent GitHub Blog and Changelog stories worth watching" theme with the items you found.
   - Mention the source (GitHub Blog, GitHub Changelog, or Awesome Copilot workflows) for every item you add or change.
   - Preserve the existing structure and any content that is still accurate.
6. Open a pull request with the create-pull-request safe output so Mona can review the update. In the PR body, summarize what changed and list the source links for each item.

## Guardrails

- Only modify `site/content/github-info.md`; do not touch any other file.
- If the fetched pages contain nothing new or noteworthy since the current page content, make no edits and call `noop` with a brief reason instead of opening a pull request.
- If a required page cannot be fetched or required data is unavailable, use `report_missing_data` rather than guessing content.
