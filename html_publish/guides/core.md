# Core guide

Run `html-publish skills get core` to read this guide offline with html-publish 0.1.0.

## Publish with a durable receipt

Use `artifact publish` to keep the same private URL across edits and sessions. The publisher
keeps the page history in local Git. Start with a finished `page.html` and a configured
`client.json`. For a local test,
[configure a target](#configure-a-target) first.

Choose an unused name of up to 80 characters. Use lowercase letters and digits with optional
single hyphens between words. Pass `--new` once.

```sh
html-publish --config client.json artifact publish ./page.html --new release-notes
```

On success the command exits 0 and prints JSON. Check that `outcome` is `completed`,
`verification` is `passed`, and `receipt_persisted` is `true`. Use the returned `url`.

Keep `./page.html.publish` beside the source. This private receipt directory stores the name,
target, and accepted revision. After editing `page.html`, publish again without `--new`.

```sh
html-publish --config client.json artifact publish ./page.html
```

The receipt supplies the accepted revision for the update. A normal publish calls the publisher
once and verifies delivery. You don't need a separate plan, status, history, or verification
call. Keep the JSON result. Report browser review and checks from a second client separately.

The default receipt path is `SOURCE.publish`. To choose another location, pass the same
`--receipt` path on each publish. Keep it outside the source directory you publish.

### Check a receipt or retry a pending attempt

Use `--local-only` to keep the publisher and receipt unchanged. With `artifact publish` it
checks the source path. With `artifact status` it reads the saved receipt.

```sh
html-publish artifact status --receipt ./page.html.publish --local-only
```

To check the host, use the same client configuration. The receipt records the observation
and keeps the accepted revision.

```sh
html-publish --config client.json artifact status --receipt ./page.html.publish
```

If delivery failed or the result is uncertain, retry the pending attempt. Supply the same
`--config` path because the receipt doesn't store it. The client checks an uncertain result
before it resends anything. It reuses the original attempt ID and saved input even if you
edited the source.

```sh
html-publish --config client.json artifact retry --receipt ./page.html.publish
```

For conflicts or lost results, run `html-publish skills get recovery` to read the offline guide.

### Restore a page with its receipt

For the local example, read the [saved receipt](#check-a-receipt-or-retry-a-pending-attempt)
and note its `accepted_revision`. List the history for that page on the same publisher.

```sh
html-publish --config publisher.json --json history --name release-notes
```

Choose one entry from `entries`, newest first. Replace `REVISION` below with that entry's
`archived_revision`. For a target configured over SSH, use
`html-publish-remote --config client.json history --name release-notes` for the list and
add `--diff REVISION` for the comparison. If you lack access to history, ask the publisher
operator for both results.

```sh
html-publish --config publisher.json --json history --name release-notes --diff REVISION
```

Check that `diff.from` matches your chosen revision and `diff.to` matches the revision
accepted by the receipt. If either differs, stop and review the discrepancy. Otherwise,
replace `COMMIT` below with the `archive_commit` from the same entry. Use the receipt to
restore the page so it records the result.

Start a guarded restore through the receipt:

```sh
html-publish --config client.json artifact restore --receipt ./page.html.publish \
  --archive-commit COMMIT
```

## Publish Markdown

Pass `--format markdown` on every publish. For a directory, `--entry` selects the file that
becomes `index.html`. Without it, exactly one of `index.md` and `README.md` must exist at the
root. For a single `.md` file, the file itself is the entry. Include the whole directory if
you need neighboring assets.

```sh
html-publish --config client.json artifact publish ./docs --new user-guide \
  --format markdown --entry index.md
```

After editing the files, reuse `./docs.publish` and the same entry.

```sh
html-publish --config client.json artifact publish ./docs --format markdown --entry index.md
```

The renderer converts headings, prose, lists, fenced code, tables, links, and images to static
HTML without network requests. It converts other `.md` files to `.html` at their relative paths
and copies assets unchanged. It rewrites links to captured Markdown files and unambiguous
wikilinks. Unresolved links stay visible and produce warnings. The renderer omits leading
`---` frontmatter and rejects unterminated frontmatter.

The host serves generated pages and copied assets. Git keeps the source and renderer provenance
in a private record. A source edit that produces identical HTML can advance the record alone.
The receipt stores both `accepted_revision` and `accepted_record_revision`. Scripts that
[update Markdown directly](#update-markdown-directly) must supply both revisions.

For retries, the receipt preserves the source, entry, and render profile. A single file keeps its
`.md` basename. A publisher that cannot use the saved profile reports `unsupported_render_profile`.
If a legacy receipt lacks the revision of an existing record, review that record and supply
`--reviewed-record-revision` for the upgrade.

## Add catalogue metadata

The private host lists pages in **Mes publications** at `<base_url>_catalogue/`. To describe
an HTML page, put the metadata in its `<head>` before publication.

```html
<meta name="html-publish-catalogue" content='{"title":"Demo","type":"prototype","topics":["Budget"],"projects":["Atlas"],"source_url":"https://github.com/example/project/blob/0123abc/docs/demo.md"}'>
```

Escape apostrophes and ampersands in the single-quoted HTML `content` attribute.

For Markdown, put the JSON on one line in the entry file's initial frontmatter.

```markdown
---
html-publish-catalogue: {"title":"Demo","type":"prototype","topics":["Budget"],"projects":["Atlas"],"source_url":"https://github.com/example/project/blob/0123abc/docs/demo.md"}
---
```

Both formats accept `dashboard`, `prototype`, `report`, or `unclassified` for `type`. Omit
unknown values. Keep local paths out of metadata. For `source_url`, use a GitHub `/blob/` or
`/tree/` path, or a GitLab `/-/blob/` or `/-/tree/` path. Use HTTPS without credentials,
queries, fragments, whitespace, or backslashes. The catalogue never fetches the source link.

To link to a directory, use a `tree` URL such as
`https://github.com/example/project/tree/0123abc/docs`. Pin a commit when the exact source
revision matters.

## Install

On a publisher host, use the deployed release as the client. A separate `uv tool` installation
can upgrade independently and send arguments the publisher rejects. For `om1`, see
[Host administration](#host-administration).

On a client machine, choose one installation command. Replace the wheel path or tag with a
reviewed release.

```sh
uv tool install --from /path/to/html_publish-0.1.0-py3-none-any.whl html-publish
```

```sh
uv tool install 'git+https://github.com/pascalandy/html-publish@<reviewed-tag>'
```

Confirm the version and list the bundled guides.

```sh
html-publish --version
html-publish skills list
```

## Configure a target

For a loopback test, run `config init` in an empty directory. The publisher file sets the
storage paths and canonical base URL. The client file selects the target and publisher.

```sh
html-publish config init --role publisher --config publisher.json \
  --archive "$PWD/archive.git" --runtime "$PWD/runtime" \
  --base-url http://127.0.0.1:8000/ --allow-http
html-publish config init --role client --config client.json \
  --base-url http://127.0.0.1:8000/ --target-id local-test \
  --execution local --publisher-config "$PWD/publisher.json"
```

Start the local server. Only explicit loopback tests allow HTTP. Other targets require HTTPS.

```sh
html-publish --config publisher.json host serve --port 8000
```

Leave the server running. In a second terminal, return to the same directory and
[publish with a durable receipt](#publish-with-a-durable-receipt). The test URL for
`release-notes` is `http://127.0.0.1:8000/release-notes/`.

## Work directly with the publisher

Use these commands for existing scripts that manage their own accepted revisions. Direct
`plan`, `publish`, `status`, `verify`, `history`, and `restore` commands use `publisher.json`.
They don't update a client receipt. For a page with a receipt, use the
[`artifact` commands](#publish-with-a-durable-receipt) for changes.

The examples use the [local test target](#configure-a-target) and a separate name,
`direct-notes`. Run them in the same Bash session with `jq` installed. Start with
`./release-notes.html` as page A.

### Publish one page

Preview the request. This command makes no persistent changes.

```sh
html-publish --config publisher.json --json plan \
  --name direct-notes \
  --source ./release-notes.html \
  --target http://127.0.0.1:8000/
```

Use `accept_publish` to save the accepted revision for HTML updates. It changes the saved
value only if the command exits 0 and returns an `active_revision` with outcome `published`
or `unchanged`.

```sh
accept_publish() {
  local result candidate
  if ! result="$(
    html-publish --config publisher.json --json publish "$@"
  )"; then
    printf '%s\n' "$result" >&2
    return 1
  fi
  if ! candidate="$(
    jq -er '
      select(.outcome == "published" or .outcome == "unchanged")
      | .active_revision
    ' <<<"$result"
  )"; then
    printf '%s\n' "$result" >&2
    return 1
  fi
  accepted_revision="$candidate"
}

accepted_revision=""
accept_publish \
  --name direct-notes \
  --source ./release-notes.html \
  --target http://127.0.0.1:8000/ \
  --request-id attempt-001 || exit 1
revision_a="$accepted_revision"
```

Check the saved and active revisions locally without an HTTP request.

```sh
html-publish --config publisher.json --json status \
  --name direct-notes
```

The stable test URL is `http://127.0.0.1:8000/direct-notes/`.

### Update a page

Use `revision_a` from the successful page A publish. A later `status` result is an
observation. It does not replace the accepted revision or authorize an update.

Edit `release-notes.html` to create page B. Preview the replacement with A as the expected revision.

```sh
html-publish --config publisher.json --json plan \
  --name direct-notes \
  --source ./release-notes.html \
  --target http://127.0.0.1:8000/ \
  --expected-revision "$revision_a"
```

If the plan predicts `update`, publish page B with the same expectation.

```sh
accept_publish \
  --name direct-notes \
  --source ./release-notes.html \
  --target http://127.0.0.1:8000/ \
  --expected-revision "$revision_a" \
  --request-id attempt-002 || exit 1
revision_b="$accepted_revision"
```

The update keeps the stable URL. A competing update based on revision A returns a conflict.
Retrying the same page B is `unchanged`, even with revision A as the expectation.

### Verify, review history, and restore

To check the selected export and probe delivery, run `verify`. It makes no changes.

```sh
html-publish --config publisher.json --json verify \
  --name direct-notes
```

Save one page of history. It lists commits newest first, with a summary of changed paths.

```sh
page_history="$(
  html-publish --config publisher.json --json history --name direct-notes
)" || exit 1
jq '.entries' <<<"$page_history"
```

Select the entry you want to review. In this example, the second entry contains page A.
Take both the output revision and the restore commit from that entry. Compare the output
with the latest saved content.

```sh
entry="$(jq -ce '.entries[1]' <<<"$page_history")" || exit 1
earlier_revision="$(jq -er '.archived_revision' <<<"$entry")" || exit 1
commit="$(jq -er '.archive_commit' <<<"$entry")" || exit 1
html-publish --config publisher.json --json history \
  --name direct-notes --diff "$earlier_revision" || exit 1
```

Check that `diff.from` matches `earlier_revision` and `diff.to` matches `revision_b`.
If you want the earlier content, restore the commit you just reviewed. The command expects B
to be active and appends a commit when the saved content changes.

```sh
html-publish --config publisher.json --json restore \
  --name direct-notes \
  --archive-commit "$commit" \
  --target http://127.0.0.1:8000/ \
  --expected-revision "$revision_b" \
  --request-id attempt-restore
```

To check configuration, DNS, and routing without changing them, use `--host-check`.

```sh
html-publish --config publisher.json --json status \
  --name direct-notes --host-check
```

### Update Markdown directly

For a separate Markdown publication, replace `OUTPUT_REVISION` and `RECORD_REVISION` with
the accepted output and private record revisions for that page.

```sh
html-publish --config publisher.json --json publish \
  --name direct-guide --source ./docs --format markdown --entry index.md \
  --target http://127.0.0.1:8000/ \
  --expected-revision OUTPUT_REVISION \
  --expected-record-revision RECORD_REVISION
```

### Publish through the controlled om1 host

With the remote client configuration selected by default, run the direct helper from the
client machine. Use a fresh name for the first publication.

```sh
html-publish-remote publish \
  --name direct-notes \
  --source ./release-notes.html
```

The helper forwards all six publisher commands over SSH and returns the same versioned JSON.
For Markdown, it uploads a snapshot of the source and assets. The host renders the snapshot
before publication.

## Host administration

### Manage the controlled om1 deployment

On `om1`, install or upgrade the publisher and client together with `html-publish-install`.
Use a clean checkout and its reviewed commit. The repository shortcut `just deploy-om1`
skips the installer's machine and revision checks. Run `just health-om1` to check the
installation. The [operations guide](https://github.com/pascalandy/html-publish/blob/main/docs/operations.md)
covers installation, upgrades, rollback, health checks, storage ownership, and known limits.

### Configure a separate Linux user service

On a separate Linux account or host, install the wheel with `uv tool install`. Use a dedicated
publisher configuration with an HTTPS base URL. Preview the user service with `host setup`.
Use `host setup --apply` to install it. Once the service is healthy, preview its Tailscale
Serve route with the same configuration.

```sh
html-publish --config /absolute/path/publisher.json --json host route setup
```

The preview checks the service and loopback health. It reads the port from the service record
and reports the route decision, ownership, blockers, and proposed changes. There is no port
or target override. To apply the reviewed changes, add `--apply`.

```sh
html-publish --config /absolute/path/publisher.json --json host route setup --apply
```

Apply rechecks the service, configuration, node, route, and Funnel state before changing one
Serve path. It records pending ownership first and confirms ownership only after an exact
match. A pending attempt can retry while the route remains absent and the saved HTTPS port
state still matches. A matching route after an uncertain result stays pending. Repeating a
verified setup returns `unchanged` without a Serve write. Route setup reports private HTTPS
as `not_checked`. Test delivery separately from another tailnet client.

## Run the checks

The repository's checks use temporary Git archives, runtime directories, and a controlled
loopback HTTP server.

```sh
just check
```

## Boundaries

- The publisher copies a single HTML file byte for byte to `index.html`. An HTML directory
  needs `index.html` and its relative assets. For Markdown, [select the format explicitly](#publish-markdown)
- The default input limits are 100 MiB and 2,000 files. The default command budgets are
  120 seconds for the publisher and 150 seconds for the artifact client
- Use HTTP only for explicit loopback tests. Other targets require HTTPS
- Tailnet policy controls access. External assets can still contact external hosts
- The MVP uses no Docker, database, publication service, or public Funnel. It cannot isolate
  untrusted HTML and is not production-ready

## Migrating from Postplan

Moving a page to `html-publish` gives it a new private URL. The old Postplan URL and public
access do not carry over. Keep the local artifact if the rollout fails. There is no external
fallback. Retain old pages and content archives separately.
