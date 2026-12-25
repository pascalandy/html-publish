# Publish and restore pages on om1

## Use the six installed commands

Run the installed CLI directly on `om1`. Choose a new publication name and keep each successful mutation result. `status`, `verify`, and `history` are observations and never replace the accepted revision

```sh
HTML_PUBLISH=/home/pascal/.local/share/html-publish/current/.venv/bin/html-publish
PUBLISHER_CONFIG=/home/pascal/.config/html-publish/publisher.json
PUBLISHER_TARGET=https://om1.donkey-arcturus.ts.net:8444/html-publish/

"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json plan \
	--name release-notes --source ./release-notes-a --target "$PUBLISHER_TARGET"
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json publish \
	--name release-notes --source ./release-notes-a --target "$PUBLISHER_TARGET" \
	--request-id release-notes-a > publish-a.json
```

Continue only when the publish exits 0, reports `published` or `unchanged`, and passes verification. Save the `active_revision` from `publish-a.json` as the accepted A revision.

Check that `archived_revision` matches that accepted revision before saving `archive_commit` for
a future restore. An `unchanged` result can serve A while the archive holds a different, pending
version. If the revisions differ, inspect [the interrupted publication](recover-publication.md#interrupted-publications)
before proceeding. In `history`, find and review the entry whose `archived_revision` matches A.
Use that entry’s `archive_commit` for A. Stop if you cannot identify the intended entry.

```sh
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json status --name release-notes
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json verify --name release-notes
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json history --name release-notes --limit 5

"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json plan \
	--name release-notes --source ./release-notes-b --target "$PUBLISHER_TARGET" \
	--expected-revision '<accepted A revision>'
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json publish \
	--name release-notes --source ./release-notes-b --target "$PUBLISHER_TARGET" \
	--expected-revision '<accepted A revision>' --request-id release-notes-b > publish-b.json
```

Apply the same success checks before accepting B. To restore A, use the commit you verified
for A and the accepted `active_revision` from `publish-b.json` as the guard.

```sh
"$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json restore \
	--name release-notes --archive-commit '<verified archive_commit for A>' \
	--target "$PUBLISHER_TARGET" --expected-revision '<accepted B revision>' \
	--request-id release-notes-restore-a > restore-a.json
```

Restore appends history and keeps the stable URL. A failed or lost mutation result does not establish a new baseline. Retain the original expected revision and intended bytes for an identical retry. The [installed run](../evidence/deployment/2026-09-22-om1-installed.md#publication-browser-and-second-device-evidence) records this six-command workflow, a stale conflict, and restored A

## Remote publication and observation

The remote client captures plan and publish sources into private local staging, uploads that copy
to a unique `incoming` directory, and invokes the installed CLI over SSH. Status, verify, history,
and restore invoke the CLI without SCP. The source artifact stays unchanged

All six commands emit the common JSON envelope. Exit 0 means success, 1 means operational failure,
and 2 means invalid usage. Exit 75 means a failure that an identical rerun may clear: SSH exited 255
on the staging setup step, the deadline expired before the host command started, a read-only result
was lost, or the host reported `lock_timeout`. A failed `scp` and a lost publish or restore result
stay exit 1. A client stopped by SIGINT or SIGTERM still writes its JSON result and exits 130 or 143. The client validates the host result's command and caller identity before
relaying it. `--command-seconds 120`, placed before the command, bounds capture, transport, and
cleanup with one deadline. Cleanup reserves up to five seconds inside that budget

Preview an initial publication

```sh
uv run html-publish-remote plan \
  --name release-notes \
  --source ./release-notes.html
```

Publish it

```sh
uv run html-publish-remote publish \
  --name release-notes \
  --source ./release-notes.html \
  --request-id release-notes-a
```

Inspect its stable URL and active revision without changing the accepted revision

```sh
uv run html-publish-remote status \
  --name release-notes
```

Save the `active_revision` only after the page A publish exits successfully and reports a successful outcome. The [bundled core guide](../../html_publish/guides/core.md) owns the canonical shell pattern. After changing the local source to B, preview and publish the guarded update with that accepted revision. A later `status` result is read-only evidence and does not replace this value

```sh
uv run html-publish-remote plan \
  --name release-notes \
  --source ./release-notes.html \
  --expected-revision "<accepted revision from page A>"

uv run html-publish-remote publish \
  --name release-notes \
  --source ./release-notes.html \
  --expected-revision "<accepted revision from page A>" \
  --request-id release-notes-b
```

The URL remains `https://om1.donkey-arcturus.ts.net:8444/html-publish/release-notes/`. A competing different update that still expects revision A exits with a conflict. An identical retry of B remains safe

If SSH fails before the remote invocation, the client reports that publication did not start. If SSH loses the result after a publish invocation starts, retain the original expected revision and run `status` to inspect the outcome. Do not adopt the observed revision as a new write baseline. Retry only the same intended bytes

Lost publish and restore results report unknown mutation effects. A client timeout stops its owned
local transport process group, but does not prove the remote publisher stopped. Incoming staging
is retained after uncertain invocation, with its path in `transport.staging`. Cleanup failures after
known completion add a warning and retained path without changing the publication result

Read paged observations and verify delivery without uploading a source

```sh
uv run html-publish-remote status --limit 20
uv run html-publish-remote status --after '<continuation>' --limit 20
uv run html-publish-remote status --name release-notes --host-check
uv run html-publish-remote verify --name release-notes
uv run html-publish-remote history --name release-notes --limit 5
uv run html-publish-remote history --name release-notes --after '<continuation>' --limit 5
```

Use the returned opaque continuation only for the same operation and name. Status totals count all
names. History totals count entries remaining after the cursor. Empty pages include `entries: []`
