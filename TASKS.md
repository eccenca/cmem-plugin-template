<!-- markdownlint-disable MD013 -->
# Open Tasks

Backlog of known work items that are not tied to a specific release.

## Hosting is inferred from `github_page`, not asked

Since 9.0.0 the template generates one pipeline per project: `.github/workflows`
when `github_page` holds a URL, `.gitlab-ci.yml` when it is blank. That makes
`github_page` a hosting answer, which is not what it is. It records that a
github page exists, and a project can have one while being built somewhere
else.

`cmem-plugin-kaggle` is exactly that shape: `github_page` points at
`github.com/eccenca/cmem-plugin-kaggle`, while its only remote — and its only
pipeline — is `gitlab.eccenca.com`. Under the current rule it has to clear
`github_page` to keep its build plan, which also costs it the badges and the
homepage link that the answer legitimately provides.

The fix is a `hosting` question (`github`, `gitlab`, or `both`) that the
delivery conditions read instead of `github_page`, with a default computed as
`{% if github_page %}github{% else %}gitlab{% endif %}` so existing projects are
unaffected unless they say otherwise. The cost is an eighth question, asked
again on every `copier update` of every project, which is why it was not done
in 9.0.0 — the inference is right for 21 of the 22 projects that have answered.

Worth revisiting if a second counterexample appears, or if `both` turns out to
be a real case rather than a theoretical one.

**Verification:** render all four test cases plus a case answering the new
question against the grain of `github_page`, and confirm each project gets
exactly the pipeline files it can run.

## Add a `cli` project type for Click based command line tools

A generated `generic` project that builds a Click command line tool gets the
build plan, the lint configuration and the pipeline, and nothing about being a
CLI. Every convention has to be re-derived by reading an existing tool: which
stream output goes to and what `--quiet` may suppress, flattening a library
error to one line while leaving Click's own usage errors at exit code 2, an
application context object carrying configuration and the output helpers,
rendering a table consistently, the root group's shared options (`-q/--quiet`,
`-d/--debug`, `-h/--help`, `--version`, `auto_envvar_prefix`), `--raw` and
`--id-only` as the conventional machine readable outputs, and the `CliRunner`
test shape. A command line tool is a project shape in the same way a plugin is,
and the template already does exactly this for plugins with
`plugin-implementation`, `plugin-testing` and `plugin-documentation`.

Reported as #99, which is left open deliberately. What makes it a decision
rather than a task is that `cmemc` is not generated from this template today:
the proposal rests on the intention to move it here, which would make it the
type's second consumer and its reference implementation. Without that, a whole
new `project_type` rests on one project. That is a product call.

Note that the symptom the report leads with has since been answered for every
project type. `PLR0913`/`PLR0917` on a signature whose arity a framework fixes
is a standing exception in `src/.claude/rules/copier-template.md` (#98), and it
names a Click command with one argument per option explicitly. So a generic
project is no longer without an answer there — what is still missing is the
rest of the conventions.

The shape, if it is taken: a third choice in `copier.yml`; `click`, `rich`,
`click-help-colors` and `click-didyoumean` plus a script entry point in
`src/pyproject.toml.jinja`; a skeleton small enough to delete from — a root
group with the shared options, a context object with the output helpers,
command and group classes carrying the help colours and the error flattening,
one example command and one `CliRunner` test; and a `cli-implementation` skill
holding the conventions. Two of them belong in the skill and not the skeleton,
because they only apply to a CLI that talks to a remote service: a
configuration file of named connections selected with `-c/--connection`, and a
`--filter NAME VALUE` registry for listing commands. A CLI that reads local
files would delete both, and a skeleton every project deletes is the thing to
avoid.

Open inside the proposal: whether the entry point, the context object and the
output discipline are better shipped as skeleton code or described in the
skill. Skeleton code is used without being read, a skill is read and copied
inconsistently, and the plugin type ships both.

**Verification:** render a `cli` test case alongside the existing six and
confirm `task check` is green inside it, that the plugin and generic cases
render byte for byte as before, and that the `cli` project carries no plugin
material.

## Enforce the documentation conventions in generated plugin projects

The conventions for user-facing plugin text - what belongs in the task
documentation versus a parameter description, how choice parameters explain
their values, one vocabulary per package - now ship with plugin projects as the
`plugin-documentation` skill. A skill only reaches authors who drive an agent,
and it can only advise. The mechanically checkable part of the ruleset should
ship as a test instead, so it holds in every generated project regardless of how
the code was written.

`cmem_plugin_base.dataintegration.discovery.discover_plugins("{{ package_dir }}")`
returns a descriptor per plugin carrying `label`, `description`, `documentation`,
`parameters` and `actions`, and each parameter descriptor carries `name`,
`label`, `description`, `param_type`, `default_value`, `advanced` and `visible`.
That is enough to assert the whole mechanical half without a running CMEM, so
unlike `test_example.py` the new test needs no `needs_cmem` marker and costs
nothing in CI.

Worth asserting: every plugin has a non-empty `description` and a `documentation`
block longer than a couple of lines; every parameter and every action has a
non-empty description; the label of a `ChoiceParameterType` value is not merely
its key restated, which is what catches a dropdown that explains nothing; and no
user-facing string contains a term from a per-project list of retired words.
That last one has to read an optional list supplied by the project rather than
hardcode anything, since the vocabulary is domain-specific and the template
cannot know it.

The test belongs next to the existing example, as
`src/tests/{% if project_type == 'plugin' %}test_plugin_documentation.py{% endif %}.jinja`.
The skill it complements is delivered from
`src/{{ '.claude' }}/skills/{% if project_type == 'plugin' %}plugin-documentation{% endif %}/`
- note that the root `.claude/skills/release` sits outside `src` and belongs to
the template itself, unlike the `release` skill of the same name under `src/`.

The real cost is not the test. It is that `example_workflow.DollyPlugin` and
`example_transform.Lifetime` have to satisfy it, otherwise every freshly
generated project starts with a red suite and the author's first act is to
delete the test. Writing the example plugins up to the standard is the larger
half of this work, and it doubles as the worked example the skill can point at.

**Verification:** render `tests/plugin.yml` and `tests/plugin-github-pypi.yml`
and run `task check` in both, confirming the suite is green before any of the
example files are removed.
