# html-publish

`html-publish` publishes a private static page at a stable URL and keeps its history in local Git.
Use a single HTML file or a directory with `index.html` and relative assets. With
[`--format markdown`](html_publish/guides/core.md#publish-markdown), the publisher renders HTML
and keeps the Markdown source in the private archive.

This MVP supports Linux and macOS. It is not ready for production.

| Task | Where to start |
| --- | --- |
| Publish a page and update it later | [Use a durable receipt](html_publish/guides/core.md#publish-with-a-durable-receipt). The `artifact` commands save the name, target, and accepted revision beside your source |
| Call the publisher directly | [Plan and publish a page](html_publish/guides/core.md#work-directly-with-the-publisher). Keep the accepted revision yourself to [guard an update](html_publish/guides/core.md#update-a-page) |
| Try the CLI locally | [Install the CLI](#install) and [set up a loopback target](#set-up-a-target) |
| Restore an earlier version | [Restore with a receipt](html_publish/guides/core.md#restore-a-page-with-its-receipt) or [review history and restore directly](html_publish/guides/core.md#verify-review-history-and-restore) |
| Resolve a conflict or retry after an interruption | [Recovery guide](html_publish/guides/recovery.md) |
| Look up commands, results, or exit codes | [CLI reference](#current-boundary) and [behavior contract](docs/reference/contract.md#reference-by-topic) |
| Install, upgrade, check, or roll back the service on `om1` | [Install or upgrade](docs/how-to/deploy-om1.md), [check health](docs/how-to/health.md), or [roll back](docs/how-to/rollback.md) |
| Maintain the publisher | [Publisher architecture](docs/explanation/architecture.md) and [repository checks](#run-the-checks) |

[Browse all documentation](docs/INDEX.md) for backup, recovery, storage, and testing.

## Install

On a publisher host, use the deployed release as the client. A separate `uv tool` installation
can send arguments the publisher rejects. On `om1`, [install or upgrade](docs/how-to/deploy-om1.md#install-or-upgrade)
with `html-publish-install`.

On a client machine, [install one reviewed release](html_publish/guides/core.md#install) from a
wheel or a pinned Git source.

The installed CLI includes both guides for its version. Read them offline without a configuration file.

```sh
html-publish skills list
html-publish skills get core
html-publish skills get recovery
```

## Set up a target

For a local test, run these commands in an empty directory. The publisher config sets the archive
and runtime paths. The client config points to that publisher. Only loopback tests allow HTTP.
Other targets require HTTPS.

```sh
html-publish config init --role publisher --config publisher.json \
  --archive "$PWD/archive.git" --runtime "$PWD/runtime" \
  --base-url http://127.0.0.1:8000/ --allow-http
html-publish config init --role client --config client.json \
  --base-url http://127.0.0.1:8000/ --target-id local-test \
  --execution local --publisher-config "$PWD/publisher.json"
```

Start the server and leave it running in this terminal.

```sh
html-publish --config publisher.json host serve --port 8000
```

In a second terminal, open the same directory. Use `client.json` for
[publication with a receipt](html_publish/guides/core.md#publish-with-a-durable-receipt)
or `publisher.json` for [direct commands](html_publish/guides/core.md#work-directly-with-the-publisher).

## Current boundary

`html-publish --help` lists the commands. For one command, `html-publish help artifact publish`
prints the same help as `html-publish artifact publish --help`. For scripts, `html-publish schema`
returns command names, options, examples, and effects as JSON.

| Purpose | Commands |
| --- | --- |
| Manage a receipt | `artifact publish`, `artifact retry`, `artifact status`, `artifact restore` |
| Address the publisher directly | `plan`, `publish`, `status`, `verify`, `history`, `restore` |
| Configure or diagnose a target | `config init`, `config show`, `config validate`, `doctor` |
| Serve pages or configure the host | `host serve`, `host setup`, `host route setup` |
| Read the bundled guides | `skills list`, `skills get` |

`html-publish-remote` forwards the six direct commands over SSH and returns the same versioned JSON.
The [command-line conventions](docs/reference/contract.md#command-line-conventions) cover output, warnings,
diagnostics, and exit codes for all executables.

On Linux, `host setup` and `host route setup` preview changes by default.
With `--apply`, they manage only their own user service and Tailscale Serve path.

Tailnet policy controls who can read the pages. External assets can still contact external hosts.
The private host lists pages under **Mes publications** at `<base_url>_catalogue/`. See the
[catalogue metadata and privacy rules](docs/reference/contract.md#s13-private-publication-catalogue).

## Run the checks

Run `lefthook install` once per clone. For the full suite, run `just check` from the repository root.
A passing run prints nothing. Use `just check -v` to follow each check or `just check --fast` to
skip the end-to-end tests. [Testing](docs/reference/testing.md) describes the test rules and Git hooks.

For evidence from the controlled `om1` deployment, see the
[installed deployment record](docs/evidence/deployment/2026-09-22-om1-installed.md) and
[installed skills record](docs/evidence/skills/2026-09-22-installed-skills-and-authoring.md).
