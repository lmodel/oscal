---
type: Service
id: https://w3id.org/lmodel/oscal/knowledge/workflows/scorecard
genre: reference
title: Scorecard (scorecard.yml)
description: "The Scorecard workflow, .github/workflows/scorecard.yml: on a push to main, Tuesdays at 05:17 UTC and by hand, it runs the OpenSSF Scorecard on the repository and publishes the result, which the README's badge shows, and adds each finding to the code scanning alerts."
resource: .github/workflows/scorecard.yml
relatedTo:
  - https://w3id.org/lmodel/oscal/knowledge/workflows/codeql
sources:
  - id: scorecard.yml
    resource: .github/workflows/scorecard.yml
    title: the header comment, the on key and the analysis job
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:14:16Z"
status: draft
---

# Scorecard (scorecard.yml)

`.github/workflows/scorecard.yml` is the workflow named "Scorecard". A header comment says that it runs the OpenSSF Scorecard on the repository and publishes the result, which the README's badge shows, and that each finding also becomes a code scanning alert.[^scorecard.yml] Scorecard's API accepts a published result only from a job on a GitHub-hosted runner that runs no step but its own action, checkout, harden-runner and the upload actions, with no write permission at the top.

It runs on a push to `main`, on a schedule (Tuesdays at 05:17 UTC) and by hand; a dispatched run goes ahead only on the default branch.

Its one job, `analysis`, named "Scorecard analysis", runs on `ubuntu-latest` with `security-events: write` and `id-token: write`. It hardens the runner, checks out the repository, runs Scorecard and publishes the result as `results.sarif`, then uploads the findings to code scanning.

[^scorecard.yml]: .github/workflows/scorecard.yml, the header comment, the on key and the analysis job
