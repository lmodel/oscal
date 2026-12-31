---
type: Service
id: https://w3id.org/lmodel/oscal/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, .github/workflows/knowledge-librarian.yaml: on a schedule line for each weekday at 05:17 UTC (one day picked by KNOWLEDGE_LIBRARIAN_DAY, or the repository's own ID) and by hand, once KNOWLEDGE_LIBRARIAN_ENABLED is true, it runs an LLM agent with the ktl-librarian skill installed from the ktl pin in .lokf/pyproject.toml, across six jobs, and opens a review pull request with the bundle change from a separate privileged job."
resource: .github/workflows/knowledge-librarian.yaml
relatedTo:
  - https://w3id.org/lmodel/oscal/knowledge/policies/ai-covenant
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the six jobs
  - id: notice
    resource: NOTICE
    title: the Knowledge bundle section
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: the item on the ktl pin and the sidecar copies
generated:
  by: process:ktl-librarian
  at: "2026-12-30T13:14:16Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian". A header comment says that it runs a scheduled LLM librarian that keeps `.lokf/` in step with the repository, and opens a review pull request with whatever changed.[^knowledge-librarian.yaml] It never pushes to the default branch and never merges. NOTICE says that it is a copy of a ktl-sidecar template from the Knowledge Trust Ladder repository.[^notice]

It fires on seven schedule lines, one per weekday, each at 05:17 UTC; the `earlier` job lets only the run whose weekday matches `KNOWLEDGE_LIBRARIAN_DAY` (Monday to Sunday, or 1 to 7) go ahead, or, when that variable names no weekday, the repository's own numeric ID modulo seven. A run started by hand always goes ahead. It is inert until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.

## Its six jobs

- **`earlier`** reads what became of the pull requests the workflow opened before, with `pull-requests: read` only and no agent. While one is still open, a scheduled run opens no second one, and it does not propose again what a person declined by closing one without merging.
- **`refresh`** runs the agent under a read-only token with no git credentials on disk, with `contents: read` and `copilot-requests: write`, in the `knowledge-librarian` Environment. It installs the ktl-librarian skill fresh on every run with `"$ktl" skills install --dest .agents/skills --skill ktl-librarian`, from the `ktl` package `.lokf/pyproject.toml` pins and `.lokf/uv.lock` holds by hash. A check after the run fails if the agent wrote anything but `.lokf/patch.yaml`.
- **`apply`**, on a runner the agent never shared, applies that file with the default branch's `knowledge-apply.sh`, validates the bundle and the conventions, and packages the change as a patch artifact.
- **`publish`** holds `contents: write` and `pull-requests: write`, runs no agent code, checks the patch again, commits it to a `knowledge-librarian/<date>-<run_id>` branch and opens the pull request.
- **`record`**, read-only with no agent, writes the run record from what the earlier jobs report.
- **`keep`** commits that record to the `knowledge-run-records` branch, with no pull request.

## Settings it reads

The agent command comes from repository settings. `AGENT_CLI` names it, and `AGENT_API_KEY_ENV` names the variable its credential goes in: `COPILOT_GITHUB_TOKEN` for Copilot CLI, or `ANTHROPIC_API_KEY` for Claude Code. Either `AGENT_USE_JOB_TOKEN` set to `true` or the `AGENT_API_KEY` secret supplies the credential. When `KNOWLEDGE_RETRIEVAL` is `true`, each run that changes the bundle scores whether the index leads the agent to the concept behind each question readers asked, at the cost of one more agent call. A scheduled week with nothing waiting for the librarian runs no agent, except in a month's first seven days.

CONTRIBUTING.md says that the `ktl` pin in `.lokf/pyproject.toml` and the sidecar copies move together, through the weekly [Knowledge sync](knowledge-sync.md) pull request, and never by hand.[^contributing.md] [AI covenant](../policies/ai-covenant.md) sets the rules that the agent's changes follow.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the six jobs
[^notice]: NOTICE, the Knowledge bundle section
[^contributing.md]: CONTRIBUTING.md, the item on the ktl pin and the sidecar copies
