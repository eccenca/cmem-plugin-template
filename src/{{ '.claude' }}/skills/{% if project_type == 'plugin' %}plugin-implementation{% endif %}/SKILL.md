---
name: plugin-implementation
description: Write or change the code of a DataIntegration task - reaching an eccenca Corporate Memory deployment, logging, the plugin icon, declaring ports, honouring cancellation, reporting progress, and writing custom parameter types with autocompletion. Use whenever a WorkflowPlugin or TransformPlugin body, its @Plugin block, its ports or its parameter types are added or edited.
---

# Implementing a DataIntegration task

These are the conventions the eccenca plugin fleet converged on. They are not
style preferences - each one exists because the obvious alternative behaves
worse inside a running workflow.

## Reaching an eccenca Corporate Memory deployment

Build the client from the context you were handed rather than from
configuration, using `get_client()`:

```python
from cmem_plugin_base.dataintegration.client import get_client

def execute(self, inputs: Sequence[Entities], context: ExecutionContext) -> Entities | None:
    client = get_client(context)
```

What comes back is a [`cmem-client`](https://pypi.org/project/cmem-client/)
`Client` carrying the executing user's identity. In tests, where there is no
execution context, use `Client.from_env()` instead.

**`get_client()` and `Client.from_context()` are the same call.** `get_client()`
is `Client.from_context(context=context)` with a guard in front of it: a context
without a `UserContext` raises `Context has no UserContext.` rather than failing
further downstream, and it is reached through `cmem-plugin-base`, which every
plugin already depends on. Prefer it in new code - but a plugin already calling
`Client.from_context()` is correct and must not be "brought in line", since
rewriting it the other way is the direction that loses the check.

Do not pass `self.log` to the `logger` argument of either call. Both want a
`logging.Logger` and `self.log` only resembles one - see *Logging* below.

Sub-APIs live under the cmem-client package, for example
`from cmem_client.repositories.graphs import ImportConflictPolicy`. A project
importing from `cmem_client` directly declares `cmem-client = "^1.0.0"`, so that
deptry sees a direct dependency rather than a transitive one.

**`cmempy` is deprecated.** Do not add imports from `cmem.cmempy.*`, and do not
use `setup_cmempy_user_access()`. Plenty of existing plugins still call it -
that is legacy, not a pattern to copy. `cmem-plugin-base` continues to depend
on `cmem-cmempy` transitively, which does not make it available for new code.

## Not every method receives an `ExecutionContext`

`execute()` is handed an `ExecutionContext`; a `PluginAction` method is handed a
`PluginContext`. These are different classes, and the project id sits in a
different place in each - behind a call on one, as a plain attribute on the
other:

```python
def execute(self, inputs: Sequence[Entities], context: ExecutionContext) -> Entities | None:
    project = context.task.project_id()   # ExecutionContext: through .task, a call

def check(self, context: PluginContext) -> str:
    project = context.project_id          # PluginContext: an attribute
```

`PluginContext` has no `task` at all, so reading the project id the `execute()`
way inside an action fails with

```text
'PluginContext' object has no attribute 'task'
```

which names neither the action nor the context it should have used. What makes
it expensive is a helper both paths call - "copy a project file into a temp
dir", "look up a resource" - which assumes whichever shape it was written for
and breaks the first time it is reused. Give such a helper the project id as an
argument rather than the context.

Nothing local catches this. `task check` stays green, discovery succeeds and the
descriptors list the action correctly; the failure arrives when somebody presses
the button on a deployment.

## The plugin identifier

Set `plugin_id` explicitly on every `@Plugin`:

```python
@Plugin(
    label="Create thing",
    plugin_id="cmem_plugin_example-CreateThing",
    ...
)
```

Left unset, it is generated from where the code happens to sit -
`generate_id(module_path + "-" + ClassName)`, so a task in
`cmem_plugin_example/tasks/create.py` is called
`cmem_plugin_example-tasks-create-CreateThing`. A workflow references a plugin
by that identifier, so moving the module or renaming the class changes the
identity of an already deployed task and orphans every workflow task built on
it. That turns an ordinary refactoring into a breaking change, without an error
anywhere.

Name it `<package_dir>-<Name>`. The prefix carries the weight - it keeps the
identifier distinct from every other plugin in the same workspace - and
`<Name>` is the class name, or a shortened form where the class repeats
something the package name already says: `cmem_plugin_ssh-Download` for
`DownloadFiles`. An identifier you supply bypasses `generate_id()` and is
therefore never sanitised, so keep it to `[a-zA-Z0-9_-]` yourself.

**For a task that is already deployed, write down the identifier it generates
today, verbatim** - work it out with the formula above rather than inventing a
tidier one. The point of setting the field is to stop the identifier moving; a
first commit that changes it breaks exactly what it is there to protect.

## Logging

The base class already provides a logger as `self.log`. Use it:

```python
self.log.info(f"Fetched {count} records")
```

Do not create a module logger with `logging.getLogger(__name__)`. `self.log` is
a `PluginLogger` that routes into DataIntegration under
`plugins.python.<plugin_id>`, so its output is visible where an operator looks
for it; a private logger is not.

`PluginLogger` is **not** a `logging.Logger`, it only resembles one. It offers
`debug()`, `info()`, `warning()` and `error()`, and each takes a single, already
formatted string. The `logging` idiom
`self.log.info("Fetched %s records", count)` raises `TypeError` at runtime, so
an f-string is the form to use - the ruff rule
`G004` (logging statement uses f-string) is in the `ignore` list accordingly.
There is no `exception()` either, so a failure logged inside an `except` block
uses `error()` - ruff's `TRY400` asks for `logging.exception` there, and is in
the `ignore` list for the same reason as `G004`. Do not downgrade the call to
`warning()` to quieten the rule: that understates a failure that is usually
about to be re-raised. The same gap is why `self.log` cannot be passed as a
`logger` argument.

## The icon

Ship an SVG beside the plugin module and reference it by package:

```python
@Plugin(
    label="My task",
    icon=Icon(file_name="my_task.svg", package=__package__),
    ...
)
```

Always `package=__package__` rather than a hard-coded package name - it keeps
working when the module moves or the project is renamed.

What the SVG contains matters as much as where it lives, and neither
`task check` nor plugin discovery says a word about it - a wrong icon is only
found by somebody looking at the workspace.

Give the mark no colour of its own: put `fill="currentColor"` (or
`stroke="currentColor"`) on the root `svg` and name no `fill` on the shapes, so
it follows the surrounding text colour and stays legible on a light and a dark
workspace alike. Hard-coding a brand colour produces the one icon in the task
list that looks broken when the theme changes. Leave the background
transparent - no full-size `<rect>` - because every other icon in that list is,
and an opaque tile reads as a coloured block among them.

`cmem-plugin-parameters` and `cmem-plugin-pyshacl` are the icons to copy the
shape of.

## Categories

`categories` decides which group of the mapping editor offers an operator, and
it does so **only for rule operators**. `Categories` says as much itself:

> At the moment, in the UI, categories are only utilized for rule operators,
> such as transform plugins.

Declare `categories` on a `TransformPlugin`, picking the group its neighbours
are already in: an operator shipped without one lands in the catch-all group
rather than beside the operators doing comparable work, which makes it harder to
find and is permanent as far as its users are concerned. A `WorkflowPlugin`
gains nothing from one today - it shows as `Uncategorized` whatever it declares
- so do not add decoration that changes nothing.

Like the icon, this is metadata nothing local checks. Discovery succeeds, the
descriptors are fine, the suite is green; it is visible only after installing
into a workspace and looking at the palette.

## Declaring ports

Say what the task accepts and produces; do not leave it implicit.

```python
input_ports=FixedNumberOfInputs([FixedSchemaPort(schema=MY_SCHEMA)]),
output_port=FixedSchemaPort(schema=MY_SCHEMA),
```

A task that consumes nothing declares `FixedNumberOfInputs([])`.

Two independent things are being declared here, and they are easy to confuse.
`FixedNumberOfInputs` and `FlexibleNumberOfInputs` say how many inputs the task
takes. `FixedSchemaPort`, `FlexibleSchemaPort` and `UnknownSchemaPort` say what
a single port's schema is. `FlexibleNumberOfInputs` makes every one of its
inputs a flexible schema port, which is why the two get read as one choice.

Prefer a **fixed** schema on every port, and reach for a flexible one only when
the task really cannot know its schema. A fixed schema lets DataIntegration
check a connection while the workflow is being drawn, which turns a runtime
abort into an error the author sees in the editor.

A flexible **input** schema costs more than it looks - whether it is written
`FixedNumberOfInputs([FlexibleSchemaPort()])` or `FlexibleNumberOfInputs()`.
An operator declaring one has been seen to reject a file dataset outright,
aborting before it receives a single entity, with an entity count of 0 and

```text
array assignment index out of range: 0
```

A flexible port requests no paths, and reading a file dataset with an empty
requested schema appears to be the trigger - the same file read by a transform,
which requests named paths, is fine. The message names an array index, so it
reads like a bug in the plugin rather than a schema negotiation that never
happened. If a "process whatever arrives" task has to exist, say in its
documentation that its input comes from another task rather than from a dataset.

`UnknownSchemaPort` is the safer of the two escapes: it says the schema is not
known in advance, without asking DataIntegration to adapt this port to whatever
is connected.

A port can also depend on a parameter's current value instead of being fixed
at write time. Assign `input_ports`/`output_port` in `__init__` from a
condition on `self`, and the port the editor shows follows the parameter:

```python
self.input_ports = (
    FixedNumberOfInputs([])
    if self.source_file.strip()
    else FixedNumberOfInputs([FixedSchemaPort(schema=MY_SCHEMA)])
)
```

This is the standard way to offer two mutually exclusive ways of supplying the
same thing - a parameter here versus a connected input - rather than accepting
both and picking one at runtime. A boolean or an enum parameter drives the same
pattern with an `if`/`match` in place of the empty-string check.

### What `execute()` receives

The declaration settles what `inputs` can hold, and the two directions are not
symmetric.

Under `FixedNumberOfInputs` it never carries **more** than the declared number
of ports. The workflow editor offers exactly the handlers a task declares, so a
one-port task cannot be connected to two upstream tasks. Code that warns about
or trims a surplus is unreachable from a workflow, and it especially must not
be mentioned in the task's `documentation`: telling a user to avoid a state they
cannot configure is worse than saying nothing. Calling `execute()` directly from
Python bypasses the editor entirely, which is why a test - or a code review
reading the body alone - can "reproduce" the surplus and make a non-issue look
like a defect.

It can carry **fewer**. A declared port the workflow leaves unconnected is
absent from the sequence rather than arriving as an empty `Entities`, and
DataIntegration runs the workflow anyway, so `inputs[0]` raises `IndexError`
on a task whose one port nobody wired. That case is real, and each task decides
what it means:

```python
entities = list(inputs[index].entities) if index < len(inputs) else []
```

reads an unconnected port as an empty one - the right call when input is an
optional addition to what parameters already supply. Where the input is the
whole point, fail with a message naming the cause instead:

```python
if not inputs:
    raise ValueError("No input was given.")
```

Both are used across the fleet. With several declared ports, do not additionally
assume that a partly connected task keeps each remaining port at its declared
index; drive the loop from `len(inputs)` or accept only what you can identify
from the entities themselves.

### What the entities look like on arrival

The port declaration also settles the schema a consumer sees, and that schema is
its **own**. Wiring two Python tasks together does not hand the downstream task
the producer's schema: it receives the schema its own input port declares,
carrying the producer's values in the order the producer built them. A task
declaring a one-path input port therefore sees one path and as many values as
the producer emitted, and nothing in the entity can be matched by name.

So the **first value is the contract**. A producer whose schema is richer than
its consumers - a page with its address and its status, a record with its
provenance - has to put the path a consumer will ask for first, or everything
downstream reads the wrong value. Order a producing schema accordingly, and say
in its `documentation` which path comes first. On the consuming side, look the
path up by name in the incoming schema *and* fall back to the first value when
the names do not match the values.

This fails silently. The consumer parses whatever it was handed and reports an
ordinary, truthful-sounding failure about its own configuration - a selector
that matched nothing, an empty field, a document that would not parse - and
nothing points at the handover. Nor can it be reproduced by composing the two
tasks directly in Python, where the consumer does receive the producer's schema
and lookup by name works. The shape worth a test is a one-path schema over
several values.

## Reading a file entity

`cmem_plugin_base.dataintegration.typed_entities.file` decides a file's encoding
for you, and it knows exactly one. `_prepare_stream_for_processing`
decompresses gzip when the magic bytes are there, reads a 1024 byte sample, and
wraps the whole stream in `io.TextIOWrapper(encoding="utf-8")` if that sample
decodes. `text_stream()` yields that wrapper; `bytes_stream()` re-encodes it
back to UTF-8 bytes.

A file that is not UTF-8 therefore fails in one of two ways, decided by where
its first non-ASCII byte happens to sit:

- **inside the first 1024 bytes** - the sample does not decode, the content is
  treated as binary, and `text_stream()` raises `UnicodeDecodeError`
- **after them** - the sample decodes, the rest is decoded wrongly and in
  silence, and `bytes_stream()` hands a parser UTF-8 bytes that still carry the
  document's own, contradictory, charset declaration

Legacy encodings are not exotic in the material these tasks read: exports from
older systems, intranet pages, CSV from a desktop tool.

Where the encoding is the document's to declare, read with `read_stream()`,
which yields the bytes as they are, and let the parser work it out. Note what
that bypasses, though: gzip decompression lives in the helper you just stepped
around, so a task reading raw bytes has to recognise the gzip magic bytes
(`\x1f\x8b`) itself. Skipping that works until the first compressed input
arrives.

Test with at least one fixture that is not UTF-8. Fixtures are usually all UTF-8
because they were written in an editor that defaults to it, which is precisely
why this survives a green suite.

## Honouring cancellation

A long-running task must stop when the user cancels the workflow. Check the
status inside the entity loop, and guard the access:

```python
from contextlib import suppress

for entity in inputs[0].entities:
    with suppress(AttributeError):
        if context.workflow.status() == "Canceling":
            break
    ...
```

The `suppress(AttributeError)` is required, not defensive noise:
`context.workflow` is absent in some contexts - notably the test contexts - and
an unguarded check raises there while working in production. The `inputs[0]` in
front of it is shorthand for a task whose port is connected; see *What
`execute()` receives* for the case where it is not.

## Reporting progress

Report through the execution context so the workflow UI can show what is
happening:

```python
context.report.update(
    ExecutionReport(
        entity_count=processed,
        operation="write",
        operation_desc="entities written",
    )
)
```

- `operation` is a short label. Use **`read`**, **`write`**, **`wait`** or
  **`done`**; do not invent new verbs, and do not use past tense.
- `operation_desc` describes the counted thing in plural, so it reads correctly
  after the number: `"entities written"`, `"files uploaded"`.
- Update **inside** the loop, not only once at the end. A report emitted after
  the work is finished shows a user nothing while the task is running, which is
  exactly when they are looking.

## Tolerating unusable input

A task whose documentation says it skips unusable input rather than aborting has
made a promise to its users, and the house shape for keeping it is a
`try`/`except ValueError` that reports a warning and carries on. The promise
quietly does not hold, because parsing, decoding and network libraries raise
well outside that set:

- `bytes.decode()` raises `LookupError` for a charset name no codec implements,
  and `errors="replace"` does not save it - the codec itself was never found.
  Documents declaring such a charset are real, not hypothetical.
- XPath and comparable APIs raise `TypeError` when handed the wrong kind of
  thing, a string where an element was expected. That is a user's configuration
  mistake, not a programming error, so it has to be tolerated like one.
- `UnicodeEncodeError` surfaces from IDNA encoding of a host whose label is too
  long. It *is* a `ValueError` subclass, so whether it is caught depends on
  which handler the call happens to sit inside - caught in one place and not in
  another, for no reason visible at either.

Each one turns a single bad record, page or document into a failed run, after
the documentation told the user it would be a warning. They are hard to find by
reading, because the handler looks careful and the code around it is correct.

Check what the libraries a task calls actually raise instead of assuming
`ValueError`, and write a test for each failure mode the documentation claims to
tolerate. Every one of those claims is a sentence that is otherwise free to be
false.

## The constructor decides the form, not the decorator list

The `parameters=[...]` list in `@Plugin` reads as the order a user sees on the
task form. It is not. The descriptor is built by walking
`inspect.signature(__init__)` and looking each argument name up in the decorator
list, so the **constructor's argument order is the form's field order** and the
decorator list is only a lookup table for labels, descriptions and types.

Two things follow:

- Reordering the decorator list changes nothing a user can see, which is
  unpleasant to debug because the file you edited is the one that looks
  authoritative. Keep the two lists in the same order and reorder them together,
  so the source reads the way the form does.
- A decorator entry whose name matches no constructor argument is **dropped
  without an error**. A renamed argument therefore silently takes its label and
  description with it, and the field appears bare rather than missing.

Order the constructor the way the decision reads: a parameter goes before the
ones that depend on it, and above the flag that switches it on. Reordering is
safe because the framework instantiates by keyword - but check that nothing
constructs the class positionally first, which tests often do.

## The one parameter name the task form claims

Do not name a parameter `tags`. Every task dialog carries a "Tags" field for the
item's own tags, and that widget's value arrives on a plugin parameter of the
same name in place of the string the parameter declares, so saving the task - or
any other task action - fails with:

```text
Invalid value for plugin parameter 'tags' of plugin '<package>-<Task>'.
Got a nested object with the keys createdItems, selectedItems, but expected a string.
```

An empty tag list fails just as well, because the widget still posts both keys
as empty lists. Nothing local catches it: discovery succeeds, the descriptors
show the parameter present, labelled and typed as a string, and `task check` is
green - the failure exists only against a deployment, in the dialog.

Name the parameter for what it carries - `notification_tags`, `issue_tags` - and
keep the user-visible wording in the `label`, which can still read "Tags".

`label` and `description` are **not** claimed, although the dialog shows the
item's own fields under those names as well. `cmem-plugin-shapes`,
`cmem-plugin-metadata` and `cmem-plugin-vocab` all ship a parameter called
`label`, and `cmem-plugin-metadata` one called `description`.

## A constructor with six or more parameters

Ruff's `PLR0913` and `PLR0917` both complain about a long argument list, and a
task's constructor takes one argument per `PluginParameter` - so its arity is
decided by the configuration surface the task offers, not by a style choice.
Neither escape ruff suggests is available: keyword-only arguments change the
signature DataIntegration instantiates, and folding parameters into one object
breaks the one-argument-per-parameter mapping the framework depends on.

This is the standing exception the lint rules describe, so it needs no fresh
decision. Suppress both codes on the `def`, with the reason above it:

```python
# A plugin constructor takes one argument per PluginParameter, so its arity is
# fixed by the plugin's configuration surface, not by a style choice here.
def __init__(  # noqa: PLR0913, PLR0917
    self,
    ...
```

`PLR0917` became a stable rule in ruff 0.16, so a task that passed before may
start failing on it without anything in the task changing. Suppress it on the
constructor only - it stays a real finding on an ordinary function, which is
why it is not in the `ignore` list in `pyproject.toml`.

## An argument the task never reads

`ARG002` complains about an unused method argument, and a task declaring
`FixedNumberOfInputs([])` generates its own entities - so `execute()` never
reads `inputs`, while `WorkflowPlugin` decides the signature all the same. A
`TransformPlugin` or a `PluginAction` ignoring an argument the framework
supplies is the same case.

This is the standing exception the lint rules describe, so it needs no fresh
decision either. Suppress the code on the argument, with the reason above it:

```python
def execute(
    self,
    # This task has no input ports, so it never reads inputs - but the
    # signature is the one WorkflowPlugin declares.
    inputs: Sequence[Entities],  # noqa: ARG002
    context: ExecutionContext,
) -> Entities:
```

Do not rename it to `_inputs` instead. Ruff accepts the underscore and mypy
permits the rename, but the name is part of the API the caller uses:
`execute(inputs=(), context=TestExecutionContext())` is a keyword call, which is
how `tests/test_example.py` and the `plugin-testing` skill invoke a task, and it
raises `TypeError` against a renamed argument.

## A parameter default is stored, not evaluated

`default_value` is not a fallback consulted at run time. It is the value written
into the task when a user creates one, so anything computed while the module is
imported is frozen into every task configured from that point on.

That catches exactly the values that look most reasonable to default: the
package version, the host the plugin runs on, a timestamp, anything read from
`importlib.metadata`. A task created today keeps reporting what was true today,
and goes on reporting it after the plugin is upgraded - which is the opposite of
what such a value is usually for.

Where a value has to reflect the running installation, default the parameter to
empty and resolve it in `execute()`, letting the empty case mean "work it out
now":

```python
PluginParameter(
    name="user_agent",
    label="User agent",
    description="Sent with every request. Leave empty to identify this plugin and its version.",
    default_value="",
)
...
agent = self.user_agent or f"cmem-plugin-example/{version('cmem-plugin-example')}"
```

Nothing local shows the difference - the descriptor carries the value, the task
runs, the tests pass. Only a task saved before an upgrade and read after one
does.

## Parameters that carry secrets

A password, token or API key is typed, never a plain string:

```python
from cmem_plugin_base.dataintegration.parameter.password import Password, PasswordParameterType

PluginParameter(
    name="api_key",
    label="API key",
    param_type=PasswordParameterType(),
)
```

The value arrives as a `Password`; call `.decrypt()` only where it is used.
Typing it as `str` puts the secret in plain text in the task configuration and
in the project export.

An **empty secret field is still truthy**. A blank parameter arrives as a
`Password` wrapping an empty value, and `Password` defines neither `__bool__`
nor `__len__`, so the obvious guard never fires:

```python
if self.api_key:  # True even when the field was left blank
    ...
```

A plugin whose behaviour depends on whether a secret was supplied takes the
wrong branch, and the failure surfaces much later - as a library error deep
inside whatever consumes the secret, or as a request sent with an empty
credential. Ask the question against the decrypted value, through a helper that
also accepts the plain `str` that a default value or a test supplies, and keep
the answer rather than the plaintext:

```python
def _secret(value: Password | str) -> str:
    return value if isinstance(value, str) else value.decrypt()

self.signing = bool(_secret(private_key))  # keep the answer, not the secret
```

Tests hide this rather than catching it: a test passing a plain `str` exercises
the naive guard correctly, so the mistake only appears against a deployment,
where DataIntegration hands over a `Password`.

## Validating an IRI the user types

A knowledge graph IRI **is not necessarily a URL**. `urn:example:data` and
`urn:uuid:...` are ordinary ways to name a graph, and the store imports into and
queries one without complaint - so `validators.url()`, the obvious import,
rejects a graph that works. The trap is quiet: the check looks right, and the
resulting *Invalid value for parameter ...* never mentions that the scheme was
what failed.

`GraphParameterType` covers the case where the user picks a graph. Hand-written
validation is for the ones they type - an ignore list, a target graph that does
not exist yet, a class or property filter - and it has to accept a URN as well:

```python
URN = re.compile(r"^urn:[a-z0-9][a-z0-9-]{1,31}:\S+$", re.IGNORECASE)

if not validators.url(iri) and not URN.match(iri):
    raise ValueError(f"{iri} is neither a URL nor a URN.")
```

The namespace identifier is two to thirty-two characters starting with an
alphanumeric one, and the namespace specific string must be non-empty
(RFC 8141).

## Custom parameter types

A `PluginParameter` without an explicit `param_type` gets one derived from the
constructor's type annotation, and **that derivation cannot handle a union**.
An annotation like `JinjaCode | str` or `str | Password` raises
`TypeError: issubclass() arg 1 must be a class` while the module is imported,
which aborts discovery for the **whole package** - every plugin the package
ships disappears from the workspace, `task check` stays green, and the
traceback only shows up in `PluginDiscoveryResult.errors`.

So annotate a single type, or pass `param_type` explicitly. Writing a union is
almost always the moment you needed `param_type` anyway: `cmem-plugin-ssh`
declares `private_key: str | Password` and works only because it also passes
`param_type=PasswordParameterType()`.

Reach for a shipped type first - `ChoiceParameterType`, `GraphParameterType`,
`DatasetParameterType`, `PasswordParameterType`, and the `code`, `multiline`
and `resource` types. Write your own only when the value is a thing the user
should pick from a list that only your plugin can produce: a folder on a
remote host, a collection in a store, a model offered by an API.

Subclass `StringParameterType`, not `ParameterType` directly - the value is
carried as a string and `StringParameterType` already handles that:

```python
from typing import Any, ClassVar

from cmem_plugin_base.dataintegration.context import PluginContext
from cmem_plugin_base.dataintegration.types import Autocompletion, StringParameterType


class CollectionParameterType(StringParameterType):
    """Autocomplete the collections available on the configured server."""

    allow_only_autocompleted_values: bool = True

    def autocomplete(
        self,
        query_terms: list[str],
        depend_on_parameter_values: list[Any],
        context: PluginContext,
    ) -> list[Autocompletion]:
        """Return the collections matching all query terms."""
        results = [
            Autocompletion(value=name, label=f"{title} ({name})")
            for name, title in self._fetch(context)
        ]
        if not query_terms:
            return results
        return [
            r
            for r in results
            if all(term.lower() in (r.label or r.value).lower() for term in query_terms)
        ]
```

- An **empty `query_terms` must return everything**. That is the list the user
  sees before typing, and returning nothing looks like a broken parameter.
- Match against every term, not any of them - the UI splits what the user typed
  on whitespace.
- Return a **stable order**. Sort at the end; do not deduplicate with `set()`
  after sorting, because that throws the ordering away again.

### A choice dropdown is not shown in its declared order

`ChoiceParameterType` does the very thing that last bullet warns against, so
the `OrderedDict` it takes is **not** the order the user sees: `autocomplete()`
sorts by label and then returns `list(set(result))`, and `Autocompletion` is a
frozen dataclass, so the set reorders by hash bucket and discards the sort.
Python randomizes string hashing per process, so the dropdown comes out
differently after every restart of DataIntegration - which also means one run in
three looks plausible enough to miss. Nothing local shows it: the `OrderedDict`
is intact in the source and in the descriptors, and `task check` is green.

So for a choice whose order carries meaning - priorities, log levels, sizes,
compression levels, conflict policies - subclass it until
<https://github.com/eccenca/cmem-plugin-base/issues/49> is released:

```python
class OrderedChoiceParameterType(ChoiceParameterType):
    """A choice whose dropdown keeps the order the choices were declared in."""

    def autocomplete(
        self,
        query_terms: list[str],
        depend_on_parameter_values: list[Any],
        context: PluginContext,
    ) -> list[Autocompletion]:
        """Return the choices matching all query terms, in their declared order."""
        terms = [term.lower() for term in query_terms]
        return [
            Autocompletion(value=value, label=label)
            for value, label in self.choice_list.items()
            if all(term in label.lower() for term in terms)
        ]
```

Numbering the labels does not rescue it - `(1)` to `(5)` only feeds the sort
that is thrown away.

### The flags

- `allow_only_autocompleted_values = True` makes the parameter a closed
  vocabulary: the UI refuses values that did not come from your list. Set it
  when a value the server does not know is always an error.
- `autocomplete_value_with_labels = True` tells the UI the labels matter and
  must be shown instead of the raw values.
- Implement `label()` when a stored value is not human-readable on its own. A
  saved task shows the raw value until `label()` resolves it, so a task
  configured last week displays an opaque id without it.

### Depending on other parameters

An autocompletion that needs a hostname, or credentials, declares the
parameters it reads:

```python
autocompletion_depends_on_parameters: ClassVar[list[str]] = [
    "hostname",
    "port",
    "password",
]
```

Their values arrive in `depend_on_parameter_values` **positionally, in exactly
this order** - `depend_on_parameter_values[2]` is `password` only because it is
third in the list. Reordering the list silently repoints every index, so read
them once at the top of `autocomplete()` and unpack by name:

```python
hostname, port, password = depend_on_parameter_values
```

A dependency that is itself a secret arrives as a `Password`, not a string, and
needs `password.decrypt()` before use.

Until every declared parameter has a value, no autocompletion happens at all -
so keep the list to what you genuinely need. Each extra entry is one more field
the user must fill before the list appears.

DataIntegration also **clears** a dependent parameter's own value whenever one
of the parameters it declares changes, and that propagates: in a chain of
token -> resource -> sub-resource, changing the token clears the resource,
which clears the sub-resource. Two things follow, and both change how such a
chain is designed. A chained parameter never holds a value left over from an
earlier selection, so there is no stale combination to validate against and no
caveat to write into the task documentation about one. And a chained parameter
can safely be made mandatory, because a user who invalidates it is asked to
choose again rather than being stranded on a value they cannot correct.
