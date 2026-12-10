---
name: plugin-testing
description: Write or fix tests for a DataIntegration task - what can be tested standalone, when a test needs an eccenca Corporate Memory deployment and how to mark it, and how to create and clean up test assets. Use when adding, changing or debugging tests in this project.
---

# Testing a DataIntegration task

Tests run with `task check:pytest`, which collects coverage and a memray
report. `pytest-dotenv` loads `.env`, so the same eccenca Corporate Memory
credentials the plugin uses are available to the tests.

## Two kinds of test, and the line between them

A test that only exercises Python - a transform plugin, a helper, parameter
validation - runs anywhere and must never require credentials.

Everything else needs a deployment and is marked:

```python
needs_cmem = pytest.mark.skipif(
    os.environ.get("CMEM_BASE_URI", "") == "",
    reason="Needs eccenca Corporate Memory configuration",
)
```

The marker skips rather than fails, which is what keeps the suite green in a
pipeline without secrets. A missing marker turns a contributor's first
`task check` into a failure they cannot fix, so the marker is not optional.

**`TestExecutionContext` needs a deployment.** It builds a `TestUserContext`,
which fetches a real OAuth token on construction. Any test that constructs one
is an integration test and must carry `@needs_cmem`, even when the plugin
itself never calls out. The same is true of `TestPluginContext`.

Pick the one the method under test is actually given: `execute()` takes an
`ExecutionContext`, a `PluginAction` method takes a `PluginContext`. An action
exercised with an execution-shaped stub passes a test that proves nothing,
because the stub carries a `task` the real call never has.

`@needs_cmem` is for a task that genuinely reaches a deployment - not for every
test that calls `execute()`. Here the marker is forced by the helper rather than
by the task: `TestUserContext.__init__` fetches an OAuth token, and both test
contexts construct one. A task that merely transforms the entities handed to it
is therefore skipped on a machine with no credentials, and its body goes
untested while the suite still reports success.

Two further limits are worth knowing before writing a test against the shipped
helpers. `ReportContext.update()` discards what it is given, so `ExecutionReport`
warnings and counts cannot be asserted; `TestWorkflowContext` adds no `status()`
of its own, so cancellation cannot be driven. Where a project needs either, the
answer is a small stub in its own `tests/`, no larger than the assertions
require - the template ships none, for the reasons in its *Deliberate decisions*
section.

A test that needs anything *else* - a third party API, a scratch instance to
run integration tests against - declares its own environment variables, named
`TESTING_<SERVICE>_<THING>`, and gates on them the same way:

```python
needs_hcloud = pytest.mark.skipif(
    os.environ.get("TESTING_HCLOUD_TOKEN", "") == "",
    reason="Needs a Hetzner Cloud API token",
)
```

The prefix is what makes it possible to tell, in a `.env` file or in a
group-level list of CI variables, which entries drive the test suite and which
configure the product. Pick it before writing the `skipif`: the name ends up in
`.env`, in the pipeline configuration and in every marker that reads it, so
renaming it later is a change in three places at once.

The Corporate Memory connection variables are the exception. `CMEM_BASE_URI`,
`OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` and `OAUTH_GRANT_TYPE` keep their
established `cmemc` names, because the plugin and `cmemc` read them too - they
configure the product and are not test-only.

## Testing a workflow plugin

Construct the plugin with its parameters, call `execute()` with the inputs it
expects, and assert on the entities that come back - their number, their values
and the schema paths they are supposed to match:

```python
@needs_cmem
def test_execution() -> None:
    """Test plugin execution"""
    result = MyPlugin(number_of_entities=100).execute(inputs=(), context=TestExecutionContext())
    for entity in result.entities:
        assert len(entity.values) == len(result.schema.paths)
```

Assert the plugin's own contract as well: that an output port declared as
absent really produces none, and that a parameter combination the documentation
calls exclusive is rejected.

## Testing a transform plugin

`transform()` takes a sequence of input value sequences and returns a sequence
of strings. No context, no credentials, so cover the awkward cases here: empty
input, several inputs at once, and the boundaries the implementation actually
computes.

## Testing a task that speaks HTTP

A task making HTTP requests has behaviour only a server can produce: redirects
and what they do to a credential, status codes, content types, a charset in a
header disagreeing with the document, `robots.txt`, a body past a configured
bound.

Both obvious approaches are poor. Mocking the HTTP client tests the mock, and
cannot show what happens to a header across a redirect at all. Pointing the
tests at a real site makes the suite depend on somebody else's uptime and
content.

Serve a fixture site from the test process instead. It stays offline, it is
deterministic, and failure cases that are hard to find in the wild are two lines
to produce:

```python
import http.server
import threading
from collections.abc import Iterator
from contextlib import contextmanager


class _Handler(http.server.BaseHTTPRequestHandler):
    def do_GET(self) -> None:  # noqa: N802
        """Serve the few shapes the tests need."""
        if self.path == "/moved":
            self.send_response(302)
            self.send_header("Location", "/plain")
            self.end_headers()
            return
        body, status, ctype = {
            "/plain": (b"hello", 200, "text/plain; charset=utf-8"),
            "/latin1": ("caf\xe9".encode("latin-1"), 200, "text/html; charset=iso-8859-1"),
        }.get(self.path, (b"nope", 404, "text/plain"))
        self.send_response(status)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args: object) -> None:
        """Keep pytest output clean."""


@contextmanager
def fixture_site() -> Iterator[str]:
    """Serve the fixture site on a free port and yield its base URL."""
    server = http.server.ThreadingHTTPServer(("127.0.0.1", 0), _Handler)
    thread = threading.Thread(target=server.serve_forever, daemon=True)
    thread.start()
    try:
        yield f"http://127.0.0.1:{server.server_port}"
    finally:
        server.shutdown()
        server.server_close()
        thread.join()
```

- **Bind port 0** and read `server.server_port` back. A hard-coded port turns
  into a flake the first time two suites run at once or a runner already has
  something listening.
- `shutdown()` *and* `server_close()`, in a `finally`. Leaving the socket open
  leaks it into the rest of the session.
- The `# noqa: N802` is the settled framework-name case the lint rules describe,
  like `PLR0913` on a plugin constructor: `do_GET` is the name
  `BaseHTTPRequestHandler` dispatches to, so it is not the author's to change.

A test against a real third-party service - if one is wanted at all - belongs
behind its own `TESTING_*` variable, and tests the integration rather than the
behaviour.

## Test assets in a deployment

A test that needs a project, dataset or graph creates it in a fixture, yields,
and deletes it afterwards - including when the test fails. Name assets after
the package so a leftover is traceable and two projects never collide.

Use `cmem_client` for setup and teardown rather than driving the plugin, so a
broken plugin fails the assertion instead of the fixture. Never point a test at
assets that happen to exist in the deployment: the next person runs the suite
somewhere else.

The teardown runs **before** the test as well. A fixture whose asset has a
fixed id leaves it behind whenever a run crashes or is killed, and every later
run then fails in setup on the leftover rather than in the test it was meant to
exercise. Deleting first, tolerating an asset that is not there, makes the suite
self-healing:

```python
@pytest.fixture
def project() -> Iterator[Client]:
    """Provide an empty project, whatever the last run left behind."""
    client = get_client(PROJECT_ID)
    client.projects.delete_item(PROJECT_ID, skip_if_missing=True)
    client.projects.create_item(Project(name=PROJECT_ID))
    yield client
    client.projects.delete_item(PROJECT_ID, skip_if_missing=True)
```

**Delete what the test created; never restore the whole store.** Snapshotting
the triple store before a test and importing the snapshot back afterwards does
restore the assets, and also reverts everything else written to the deployment
in between. It looks thorough rather than dangerous, which is why it gets
written - but integration tests commonly point at one shared instance, so the
blast radius is every other suite and every person using it, not the handful of
assets being undone. It is also slow: replacing such a snapshot with targeted
deletion took one suite from about 127 seconds to 22.

**An exported project is a build artifact, not a fixture.** A `.project.zip`
committed to the repository is the one file in a review nobody can read: a
changed selector or a flipped parameter arrives as *binary files differ*, and
it drifts away from the code beside it with nothing to notice. Where a project
needs an export - to demonstrate the plugin, or to load a fixture project into
a deployment - keep the task definitions as readable files and build the export
from them on demand, so what ships always matches what was reviewed.

## A green suite is not a working plugin

`task check` verifies a package in isolation. It says nothing about whether
DataIntegration can load it, whether its parameters render, whether its ports
negotiate, or whether two of its tasks work once wired together - and a whole
class of defect lives exactly there:

- metadata no local check reads: a missing icon, or a transform operator with no
  category, which files it in the catch-all group of the mapping editor instead
  of beside its neighbours
- a `default_value` computed while the module is imported, frozen into every
  task created from it and visible only after an upgrade
- the handover between two tasks, where a consumer receives its own declared
  schema carrying the producer's values - a workflow that produces nothing while
  every unit test passes and the same two tasks composed directly in Python give
  the right answer

Before a release, install the package into a deployment and look at the task in
the editor. Where a package ships tasks meant to connect, run them connected at
least once. Neither can be automated from here and neither takes long, which is
the whole argument for doing them.

## Finishing

Run `task check:pytest` before finishing, and `task check` before considering
the change done. Tests are not user visible, so a change that only adds or
fixes tests needs no `CHANGELOG.md` entry - the behaviour change that made the
test necessary does.
