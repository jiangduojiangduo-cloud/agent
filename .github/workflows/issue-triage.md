---
name: Issue Triage
description: Classify new issues, surface high-confidence duplicates, and request missing information.
intent: Reduce maintainer triage effort by consistently classifying new issues, flagging high-confidence duplicates, and asking for missing information without auto-closing issues.
on:
  issues:
    types: [opened]
  roles: all
permissions:
  issues: read
  copilot-requests: write
strict: true
engine:
  id: pi
  model-provider: github
model: copilot/auto
tools:
  bash: [gh]
  cli-proxy: false
  edit: false
  github:
    mode: gh-proxy
    toolsets: [issues]
safe-outputs:
  add-labels:
    allowed:
      - "type: bug"
      - "type: feature"
      - "type: question"
      - "type: docs"
      - "priority: P0"
      - "priority: P1"
      - "priority: P2"
      - "priority: P3"
      - duplicate
    create-if-missing: true
    issues: true
    pull-requests: false
    max: 2
    max-labels: 3
    target: triggering
  add-comment:
    max: 1
    target: triggering
network:
  allowed: []
---

# Issue Triage

For each newly opened issue, classify the issue type and priority using only the
evidence in its title and description. Apply exactly one type label and one
priority label when both classifications are clear:

- Type: `type: bug`, `type: feature`, `type: question`, or `type: docs`.
- Priority: `priority: P0` (critical), `priority: P1` (high), `priority: P2`
  (normal), or `priority: P3` (low).

Before deciding whether an issue is a duplicate, search existing repository
issues for the same underlying problem or request. Similar wording alone is not
enough. Flag only high-confidence duplicates: add the `duplicate` label and
include a link to the matching issue in the single comment allowed for this run.
Never close an issue or modify the matching issue.

If essential details are missing or unclear, add one concise comment asking
targeted clarifying questions. Do not invent details or assign uncertain labels;
apply any type or priority label only when supported by the issue text. Combine
the duplicate link and clarification questions in one comment if both are
needed. Do not assign issues to users.

Use only the configured label and comment safe outputs, and only on the
triggering issue. If there is no clear classification, duplicate, or useful
clarifying question, call `noop` with a brief reason. If issue data or required
GitHub tools are unavailable and triage cannot be completed, call
`report_incomplete` rather than guessing.
