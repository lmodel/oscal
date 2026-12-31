# Change Log

## 2026-12-30

* **Added**: CodeQL (codeql.yml); `.github/workflows/.yml` gained this scanning workflow, which the bundle did not yet name.
* **Added**: Scorecard (scorecard.yml); `.github/workflows/.yml` gained this scanning workflow, which the bundle did not yet name.
* **Rewrite**: the workflow fires on one cron line per weekday at 05:17 UTC (KNOWLEDGE_LIBRARIAN_DAY or the repository's ID picks the day), not every Monday at 05:00 UTC, and runs six jobs, not three; it installs the ktl-librarian skill from the ktl pin in .lokf/pyproject.toml, not a TRUST_LADDER_SKILLS_REF tag. .github/workflows/knowledge-librarian.yaml now reads this way.
* **Rewrite**: the workflow runs every day at 04:10 UTC, not every Monday, with four jobs (earlier, sync, lock, publish), not five; there is no review or push-workflows job, and the pin it moves is .lokf/pyproject.toml's ktl package, not a TRUST_LADDER_SKILLS_REF variable. .github/workflows/knowledge-sync.yaml now reads this way.
* **Changed**: the registrar's weekly cron line fires at 06:17 UTC, not 06:00; and its validate job also checks the run records under .lokf/runs/. .github/workflows/knowledge-registrar.yaml says so.
* **Changed**: the job also reads `actions: read`, and a source that merely did not answer is a finding only after two scheduled weeks running, not one. .github/workflows/upstream-watch.yaml and .github/scripts/report-issue.sh added this tolerance.
* **Changed**: the workflow also triggers on SPEC.md and any exhibit.json, and builds ktl-website/ when website/ belongs to another site. .github/workflows/knowledge-website.yaml's on key and Find the site's folder step say so.
* **Changed**: `pack` also packs an evidence table and gates the Copilot skills on KNOWLEDGE_M365_ENABLED, and `attach` keeps the build provenance beside the files. .github/workflows/knowledge-release.yaml added the evidence table, the M365 gate and the provenance file.
* **Changed**: the knowledge-website CHANGELOG item cited here was promoted from Unreleased to the [0.1.0] section; the footnote now names it.
* **Changed**: uv.lock now pins linkml and linkml-runtime 1.12.1, up from 1.11.1.
* **Changed**: .github/workflows/ gained codeql.yml and scorecard.yml (eleven files now, not nine), and tests/test_watch.py joined the sources check_upstream_release.py's exit codes; the scrape map now names both.
* **Changed**: README.md's per-model bullet list is gone, so the catalog's description now cites the schema module directly; the CHANGELOG item it also cites was promoted from Unreleased to the [0.1.0] section.
* **Changed**: README.md's per-model bullet list is gone, so the profile's description now cites the schema module directly.
* **Changed**: README.md's per-model bullet list is gone, so the component definition's description now cites the schema module directly.
* **Changed**: README.md's per-model bullet list is gone, so the SSP's description now cites the schema module directly; the CHANGELOG item it also cites was promoted from Unreleased to the [0.1.0] section.
* **Changed**: README.md's per-model bullet list is gone, so the assessment plan's description now cites the schema module directly.
* **Changed**: README.md's per-model bullet list is gone, so the assessment results' description now cites the schema module directly.
* **Changed**: README.md's per-model bullet list is gone, so the mapping collection's description now cites the schema module directly.
* **Changed**: README.md's per-model bullet list is gone, so the POA&M's description now cites the schema module directly.
* **Changed**: the top-level schema's Added/Changed CHANGELOG items were promoted from Unreleased to the [0.1.0] section; README.md's per-model bullet list is gone, so that section now points to the dataset concepts instead.
* **Changed**: the example-count CHANGELOG item cited here was promoted from Unreleased to the [0.1.0] section.
* **Changed**: the class_ rename and IRI-move CHANGELOG items cited here were promoted from Unreleased to the [0.1.0] section.
* **Changed**: README.md dropped its Influences section and the lmodel/slsa module-layout claim with it; nothing else in the repository states that claim, so it is removed rather than restated unsourced.

## 2026-11-15

* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The generated artefacts no longer say the website builds `docs/elements/`, since the Hugo site writes its own schema pages.
* **Changed**: The knowledge website workflow, the documentation site and the licence page describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `oscal.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-29

* **Changed**: the generators' settings moved from `config.yaml` to `.linkml/generators.yaml`.
* **Changed**: NIST OSCAL places the mapping collection in the control layer, as the mapping module's `see_also` now does.
* **Changed**: OSCAL Mapping Collection names NIST's control mapping page, which the module's `see_also` now links in place of a page that returns 404.
* **Changed**: Element names says that OSCAL documents have their keys rewritten before they validate, as `.linkmllint.yaml` now says.
* **Resolved**: `.linkmllint.yaml` no longer says that OSCAL JSON validates without translation; it names the key rewrite the tests do.
* **Changed**: Knowledge librarian says when the skills pin moves past v0.57.0, from CHANGELOG.md.
* **Resolved**: CHANGELOG.md now says that the pin stays at v0.57.0 until the first weekly sync.
* **Source map**: dropped `scripts/debug_each_generator.py` and `scripts/detect_linkml_class.py`, which the repository removed.
* **Changed**: oscal documentation site says that `just testdoc` serves the site, from the justfile.
* **Source map**: the map records the commit of the tree it was read at.
* **Changed**: the footnotes that name a recipe, a function or a key with a leading underscore now set it in a code span, so Markdown no longer reads the underscores as emphasis.
* **Source map**: the map now names every repository path the bundle derives from, by its path from the root, with the concepts each yields and how to re-check it, and the paths left out with the reason for each; it drops the August account of the first run and the gaps it noted, which the new concepts now cover.
* **Question**: Element names and the shared namespace asks whether `.linkmllint.yaml`'s claim that OSCAL JSON validates without translation still holds, since the tests rewrite hyphenated keys first.
* **Question**: Knowledge Librarian asks whether its skills pin at v0.57.0 is meant to trail the v0.58.0 sidecar copies until the first sync.
* **Changed**: OSCAL Schema (top-level) now renders OSCAL 1.2.3, pinned to tag v1.2.3 and commit e061961, with every module under `https://w3id.org/lmodel/oscal/`, and describes `.lokf/oscal.yaml`, the adapt copy that is the bundle's domain schema; it cites the schema by its repository path.
* **Changed**: the catalog module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_catalog`, names the shared metadata, back matter and types the module defines, and cites it by its repository path.
* **Changed**: the profile module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_profile`, names the Profile class's required slots and its import of the catalog module, and cites the module by its repository path.
* **Changed**: the system security plan module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_ssp`, names the required slots and the system characteristics' new props and links, and cites the module by its repository path.
* **Changed**: the assessment plan module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_assessment_plan`, names its required slots and the assessment-common and implementation-common classes that four other modules import from it, and cites it by its repository path.
* **Changed**: the assessment results module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_assessment_results`, names its required slots and its imports, and cites it by its repository path.
* **Changed**: the component definition module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_component`, names its required slots, its imports and the fixtures that exercise it, and cites it by its repository path.
* **Changed**: the mapping collection module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_mapping`, names its required slots and its import of the catalog module, and cites it by its repository path.
* **Changed**: the POA&M module concept now renders OSCAL 1.2.3 under `https://w3id.org/lmodel/oscal/oscal_poam`, names its required slots and its imports, and cites it by its repository path.
* **Changed**: CNCF AI Ecosystem OSCAL Benchmarks now cites the fixtures by their repository paths and NOTICE for their licence, says that the schema renders OSCAL 1.2.3 while the fixtures declare 1.2.1, and names the recipe and tests that check them.
* **Changed**: NIST 800-53 Rev 5 to AWS Service Mapping (Luigi Carpio) now cites the fixture by its repository path, takes the 31 controls and the five CJIS deltas from its README, which corrects an earlier count of 29, and lists what the test-luigi-carpio recipe checks.
* **Changed**: NIST OSCAL now names OSCAL 1.2.3, the v1.2.3 tag and commit e061961 that the schema renders, and takes its description of OSCAL and its layers from the repository's own files; it drops the reversed `about` link to the schema, which `derivedFrom` on the schema already states.
* **Changed**: LinkML now says what this repository takes from LinkML, from its own files: the template it was built from, the locked versions, the generators the recipes run and the known generator limits the tests record; it drops the reversed `about` link to the schema.
* **Changed**: lmodel now takes the organization from `.copier-answers.yml` and the repository's addresses, rather than from `pyproject.toml`'s authors, which name a person, and names the neighbouring lmodel repositories the tests read.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: OSCAL metaschema copy, from `src/oscal/schema/metaschema`.
* **Added**: Generated artefacts, from `project`.
* **Added**: Test data and schema tests, from `tests/data`.
* **Added**: Element names and the shared namespace, from `README.md`.
* **Added**: Scope, influences and mappings, from `README.md`.
* **Added**: Regenerate and test the schema, from `CONTRIBUTING.md`.
* **Added**: Release the schema, from `CONTRIBUTING.md`.
* **Added**: Move the upstream pins, from `scripts/check_upstream_release.py`.
* **Added**: Validate OSCAL data against the schema, from `project.justfile`.
* **Added**: License and attribution, from `NOTICE`.
* **Added**: Security policy, from `SECURITY.md`.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: oscal documentation site, from `website`.

## 2026-08-05

* **Source map**: Orphan sweep accounted for the remaining top-level directories: recorded `tmp/` and `examples/` (generated outputs, same rationale as `project/`) and `docs/` (MkDocs site generated from the schema) as conscious exclusions in `playbooks/knowledge-sources.md` gaps. Re-verified all 11 datasets, 2 references, and the org concept against their sources (schema versions 1.2.1, 31+31 CNCF fixtures, luigi_carpio OSCAL 1.1.2) - no drift.
* **Namespace migration**: Changed `base_iri` from `https://github.com/lmodel/oscal/knowledge/` to `https://w3id.org/lmodel/oscal/knowledge/`, rewriting every concept `id`, the publisher `id`, and all typed-relation targets (55 IRIs across 15 concepts). Rationale: the old IRIs sat inside github.com's URL space, which the project does not control and where they can never dereference; the w3id.org namespace matches the schema's own `https://w3id.org/lmodel/oscal` authority and can later be made to resolve via a `perma-id/w3id.org` redirect rule pointing at the GitHub Pages site. `resource`/`access_url` values (real GitHub blob/tree links) are unchanged. No external consumers existed yet, so no links were broken.
* **Removal**: `tests/data/open_control/` was deleted from the repository (along with its `tests/data/README.md` entry). Removed the corresponding `references/open-control` concept, its bullets in `knowledge/index.md` and `knowledge/references/index.md`, and its row in `playbooks/knowledge-sources.md`'s source map (including the now-moot note about the corrupted `component_v1.0.0.yaml` stub, since the fixture no longer exists).
* **Steady-state refresh**: Re-verified all 9 existing schema datasets, both references, and the org concept against their sources (versions, imports/`hasPart`, URLs) - no drift found. Added 3 new concepts for real-world test fixtures introduced this session: `datasets/cncf-ai-benchmarks` (31 CNCF AI ecosystem Component Definition fixtures, valid + fault-injected invalid variants), `datasets/luigi-carpio-component-definition` (NIST 800-53 Rev 5 -> AWS mapping fixture), and `references/open-control` (predecessor compliance format, format-comparison reference). Noted in the source map that `tests/data/open_control/component_v1.0.0.yaml` is a corrupted `404: Not Found` stub, not real data - recorded accurately rather than assumed valid. Updated `playbooks/knowledge-sources.md` source map and gaps.
* **Initialization**: Bootstrap discovery pass. Created LOKF bundle for OSCAL with concepts derived from `src/oscal/schema/` (9 schema datasets), `CONTRIBUTING.md`/`README.md` (playbook), NIST OSCAL upstream standard (reference), LinkML framework (reference), and lmodel organization (org). Knowledge sources map recorded in `playbooks/knowledge-sources.md`.
