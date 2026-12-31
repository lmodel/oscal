---
type: Service
id: https://w3id.org/lmodel/oscal/knowledge/workflows/codeql
genre: reference
title: CodeQL (codeql.yml)
description: "The CodeQL workflow, .github/workflows/codeql.yml: on a push to main, on every pull request, Wednesdays at 03:41 UTC and by hand, it scans the repository's Python, JavaScript/TypeScript and GitHub Actions with GitHub's CodeQL and adds each finding to the code scanning alerts, reading each language without building it."
resource: .github/workflows/codeql.yml
relatedTo:
  - https://w3id.org/lmodel/oscal/knowledge/workflows/scorecard
sources:
  - id: codeql.yml
    resource: .github/workflows/codeql.yml
    title: the header comment, the on key and the analyze job
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:14:16Z"
status: draft
---

# CodeQL (codeql.yml)

`.github/workflows/codeql.yml` is the workflow named "CodeQL". A header comment says that it scans this repository's Python, its JavaScript and its workflows with GitHub's CodeQL, and adds each finding to the code scanning alerts, reading each language without building or running it (`build-mode: none`).[^codeql.yml]

It runs on a push to `main`, on every pull request, on a schedule (Wednesdays at 03:41 UTC) and by hand.

Its one job, `analyze`, runs on `ubuntu-latest` with `contents: read` and `security-events: write`, once for each of three languages in its matrix: `actions`, `javascript-typescript` and `python`. It hardens the runner in audit mode, checks out the repository, sets up CodeQL for the matrix language and analyzes it, under the category `/language:<language>`.

[^codeql.yml]: .github/workflows/codeql.yml, the header comment, the on key and the analyze job
