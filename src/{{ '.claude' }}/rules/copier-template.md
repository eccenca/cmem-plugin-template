# Working in this project

This repository was generated from the
[cmem-plugin-template](https://github.com/eccenca/cmem-plugin-template) copier
template and stays connected to it through `copier update`.

## Some files belong to the template

`Taskfile.yaml`, `.pre-commit-config.yaml`, the pipeline definition for this
project's host (`.github/workflows/` or `.gitlab-ci.yml`) and everything under
`.claude/` are rendered from the template. Edits there are not preserved:
the next `copier update` either reverts them or turns them into a merge
conflict.

Add project specific build steps to `TaskfileCustom.yaml` instead - note the
`.yaml` spelling, since only that one is included. A GitLab pipeline takes
project specific jobs from `.gitlab-ci-custom.yml` the same way, included when
that file exists; it can add to a templated job but not redefine one, and
`.github/workflows/` has no equivalent hook. `TaskfileCustom.yaml` cannot add a
dependency to a templated task either - to run something first, set
`BEFORE_BUILD_TASKS`, `BEFORE_CHECK_PYTEST_TASKS` or
`BEFORE_CHECK_TRIVY_TASKS` in its `vars:` to the task names to run. Project specific agent
instructions belong in `CLAUDE.md`, which the template never writes and which
is read alongside these rules. Personal tool permissions belong in
`.claude/settings.local.json`, which is git-ignored.

When something in a template owned file is genuinely wrong, fix it upstream in
the template and update, rather than patching the generated copy. The way to
do that is to report it: use the `template-feedback` skill, which checks what
the template has already decided and drafts an issue for you to confirm. Reach
for it when you wanted to edit a template owned file, when a lint or typing
rule had to be worked around, when a `copier update` conflict will recur for
everyone, or when something these rules or the shipped skills claim turns out
to be wrong. A finding that only applies to this project is not template
feedback.

## Checks are not negotiable

Run `task check` before considering a change finished. It runs ruff, mypy,
deptry, trivy and pytest, and it is the same suite the pipeline runs.
`task format:fix` repairs formatting and the mechanical lint findings.

Ruff is configured in `pyproject.toml` with `select = ["ALL"]` and a curated
`ignore` list. Fix what a rule complains about. Do not add `# noqa`, do not
extend the `ignore` list and do not loosen a mypy setting to make a check pass;
if a rule really is wrong for this project, say so and let a human decide.

A few rules cannot be satisfied at all in the right context, and obeying them
then writes the bug they exist to prevent - `S701` asks for HTML autoescaping,
which corrupts a Jinja template that renders JSON. When that happens, do not
guess: describe why the rule is wrong here and let a human decide. If they
agree, the resolution is a `# noqa` on the offending line with the reason in a
comment above it - never a new entry in the `ignore` list, which would also
silence the rule for code nobody has looked at. Report it with the
`template-feedback` skill too, since a rule that is wrong here is usually wrong
in other projects as well.

One class of that is already settled and needs neither a human nor a report:
`PLR0913` and `PLR0917` on a signature whose arity a framework fixes rather
than the author - a plugin constructor with one argument per `PluginParameter`,
a Click command with one per option. Suppress both on the `def`, with the
reason above it. Neither escape ruff suggests is available, since keyword-only
arguments answer `PLR0917` but not `PLR0913`, and folding the arguments into
one object breaks the one-argument-per-option mapping the framework relies on.

`ARG002` is settled on the same grounds, one argument further in: a method the
framework calls has the signature the framework declares, so an argument the
implementation does not need cannot be dropped - a workflow task with no input
ports never reads `inputs`. Suppress it on the argument, again with the reason
above it. Renaming it to `_inputs` silences ruff as well, and is wrong here:
the name belongs to an API the caller may use by keyword, as this project's own
tests do.

## Every user visible change gets a changelog entry

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/). Add an
entry under `## [Unreleased]` in the matching `### Added`, `### Changed`,
`### Fixed` or `### Removed` section. The trigger is whether a user would
notice, not whether behaviour changed.

Entries may nest: a detail or a consequence goes as a sub-bullet under the entry
it belongs to, not beside it as a sibling - which is what keeps one task's
limits from reading as though they applied to the next one. The `###` headings
stay section headings; do not add one per feature.

Do not cite an issue or Jira ticket. The people reading this file cannot open
them, so the entry has to stand on its own.
