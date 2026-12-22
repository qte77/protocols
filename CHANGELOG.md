# Changelog

All notable changes to this repo are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Contract versioning (`vN` directories under `schemas/` and `fixtures/`) is
described in `README.md`; this file tracks changes to the repo as a whole.

## [Unreleased]

### Added

- `.github/dependabot.yml`: monthly Dependabot version updates for GitHub Actions (one grouped PR)
  with a 7-day cooldown
- `workflow-definition/v1`: the launch contract. JSON Schema (draft 2020-12)
  for a language-neutral workflow/usecase definition, covering the shared
  `id` + ordered `stages[].name` envelope, the Python engine's
  `backend`/`model`/`cache_prefix`/`rubric`/`judge`/`system` stage fields
  (including per-language `system` prompts), the TS engine's
  `events`/`exec` stage fields, and an `output` block that is a `oneOf` of
  the two engines' output shapes.
- Fixtures under `fixtures/workflow-definition/v1/`: real-world examples
  converted from a Python consumer (`image-triage.yaml`) and
  `ldnmxx-hack` (`founders-copilot.json`, renamed `span` to `name`), a
  minimal example, a per-language `system` example, and four invalid
  fixtures covering the schema's core failure modes.
- `scripts/sync.sh`: vendor a pinned tag of the schema + fixtures into a
  consumer repo.
- `.github/workflows/validate.yml`: CI gate validating every fixture with
  both `ajv` (node) and `check-jsonschema` (python), plus a gitleaks scan.

### Changed

- The validate workflow runs on pull requests and on pushes to `main`, no longer on pushes to other branches.
- The validate workflow sets up Node 24 instead of 22 for the ajv-cli job (estate move to Node 24 only).
- Generic wording for the Python consumer in the README, schema descriptions, sync script and fixture notes.
- The Python consumer's fixture is now `valid/image-triage.json`, matching its `id`; `scripts/sync.sh` fetches the
  new name. Consumers that vendor it get the new filename on their next sync; `sync.sh` does not delete the old
  file, so remove it by hand.
- README: the `curl` example fetches `sync.sh` from the pinned tag, not `main`, so the script always matches the
  fixture list of the tag it vendors.
- README and `scripts/sync.sh` usage: the examples use the real tag names (`workflow-definition/v1.0.2`), not `v1.0.0`.
