---
type: Service
id: https://w3id.org/lmodel/oscal/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, .github/workflows/knowledge-sync.yaml: every day at 04:10 UTC and by hand, it moves the sidecar's copies and the ktl pin in .lokf/pyproject.toml to the newest Knowledge Trust Ladder release through one pull request from the knowledge-sync branch, opened with the KNOWLEDGE_SYNC_TOKEN secret, and holds the workflow changes a release brings for a person to apply."
resource: .github/workflows/knowledge-sync.yaml
relatedTo:
  - https://w3id.org/lmodel/oscal/knowledge/workflows/knowledge-librarian
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the four jobs
  - id: notice
    resource: NOTICE
    title: the Knowledge bundle section
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: the item on the ktl pin and the sidecar copies
  - resource: .github/PULL_REQUEST_TEMPLATE/knowledge-sync.md
    title: the sync pull request's template
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:14:16Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync". A header comment says that it keeps the sidecar's copies and the `ktl` pin in `.lokf/pyproject.toml` at the newest release of Knowledge Trust Ladder, the repository that publishes the skills.[^knowledge-sync.yaml] NOTICE says that it is a copy of a ktl-sidecar template from that repository.[^notice] It runs every day at 04:10 UTC and by hand, so that a release reaches this host within a day. It runs no LLM or agent and no code from the release, and it never pushes to the default branch or merges.

## Its four jobs

- **`earlier`** reads the `ktl` pin in `.lokf/pyproject.toml`, the newest Knowledge Trust Ladder release, and the state of the workflow's branch and last pull request, with `contents: read` and `pull-requests: read`. It is skipped in the Knowledge Trust Ladder repository itself.
- **`sync`** runs when the pin is behind, under a read-only token. It runs this repository's own `.lokf/scripts/knowledge-sync.sh`, which moves the pin, has uv relock it, reads the release's manifest and templates from the locked package as data, copies them over the repository's copies and writes the changelog entry.
- **`lock`** checks that patch and its lock again with the default branch's copy of the script, and has uv resolve the lock again from the index, under a read-only token that reaches no write scope.
- **`publish`** applies the change with the default branch's copy of the script, which refuses any path or change a sync may not make, and opens or refreshes one pull request from the `knowledge-sync` branch. It pushes with the `KNOWLEDGE_SYNC_TOKEN` secret, because the pin and the workflows it can move are under paths the job's own token may not push. Without the secret it attaches the patch to the run and opens nothing. A workflow file a release changes is never pushed: it is held and attached to the run as `knowledge-sync-workflows`, for a person to read and apply.

CONTRIBUTING.md says that the `ktl` pin and the sidecar copies move together, through this workflow's pull request alone, and are never moved by hand in `.lokf/pyproject.toml`.[^contributing.md] [Knowledge Librarian](knowledge-librarian.md) holds the pin.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the four jobs
[^notice]: NOTICE, the Knowledge bundle section
[^contributing.md]: CONTRIBUTING.md, the item on the ktl pin and the sidecar copies
