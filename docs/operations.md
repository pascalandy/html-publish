# Controlled om1 deployment

`om1` serves private pages over Tailscale HTTPS. To publish or update a page, follow the [bundled core guide](../html_publish/guides/core.md#publish-with-a-durable-receipt).

The `html-publish` MVP keeps application releases separate from publication data.

| Task | Where to start |
| --- | --- |
| Install or upgrade the publisher on `om1` | Review the [requirements](#requirements), [check the candidate](#check-a-candidate), then [install the checked commit](#install-or-upgrade) |
| Diagnose a service or HTTPS failure | [Check the service and the Tailscale route](#health-checks) |
| Recover from an interrupted publication | [Inspect the saved and active revisions](#interrupted-publications) |
| Restore one page to an earlier revision | Use the [installed `restore` command](#use-the-six-installed-commands). The page keeps its URL |
| Roll back the application | [Switch to an earlier installed release](#application-rollback). The service restarts and page content stays unchanged |

## Requirements

The working machine needs this checkout, `uv`, Git, `ssh`, and `scp`. SSH must resolve `pascal@om1.donkey-arcturus.ts.net` with strict host-key checking and noninteractive authentication

`om1` needs a clean checkout of this repository, the reviewed dotfiles `html-publish-install` command, `uv`, Git, Python, Tailscale, and a user systemd instance. The [installed verification record](evidence/deployment/2026-09-22-om1-installed.md) names the exact source, installer, wheel, and proof limits. The [installed skills and authoring record](evidence/skills/2026-09-22-installed-skills-and-authoring.md) owns the managed skill identity, receipt workflow, authoring cutover, and their proof limits. The [earlier deployment record](evidence/deployment/2026-09-21-om1-controlled-mvp.md) retains its original scope

## Candidate checks and stable promotion

`main` is the candidate line. There is no stable branch and no scheduled build. Both project workflows start only from manual dispatch. A pull request update, a branch push, a schedule, or a stable tag starts nothing. Routine iteration relies on the local `just check` gate

The Checks workflow runs Ubuntu with Python 3.11 and macOS with Python 3.13. Each job uploads its `/tmp/html-publish-verify/*/artifacts/` evidence, even when a prior step fails. The Installed Linux host workflow is also available on `main`. Run it on demand when the candidate changes host or installer behavior

### Check a candidate

Run the manual Checks workflow when a commit needs independent platform evidence, for example before a controlled `om1` install or a stable promotion.

1. Choose the candidate on `main` and record its full lowercase commit SHA. Commit the intended package version in `pyproject.toml` and any lockfile change before the run. If source or version changes afterward, repeat this gate for the new commit
2. Dispatch Checks against `main`:

```sh
gh workflow run check.yml --ref main
```

3. Wait for the run to finish, then record its conclusion, head SHA, and both job outcomes:

```sh
gh run list --workflow check.yml --limit 1
gh run view '<run id>' --json headSha,conclusion,jobs
```

4. Require the Ubuntu and macOS jobs to succeed. Compare the run's recorded head SHA, the `headSha` field, with the candidate SHA. If they differ because `main` advanced, stop. Do not install or promote the candidate with that run. Select and review a new candidate explicitly, then repeat this procedure
5. The workflow checks out the event commit itself. Do not add a source-ref override

A check result covers only the commit named in its head SHA.

### Install the checked candidate

Install the candidate on `om1` with [the install procedure](#install-or-upgrade), passing the same SHA as `--revision`. Use the installation before promoting it.

### Promote with a stable tag

Promotion marks a commit as stable. Promote only a commit that a successful manual Checks run covers and that `om1` has exercised. Promotion creates one annotated `vX.Y.Z` tag on that exact commit. The tag version matches that commit's packaged `pyproject.toml` version. Promotion changes no source and no version file, and starts no build or deployment

```sh
git tag -a 'vX.Y.Z' '<promoted full commit SHA>' -m 'html-publish vX.Y.Z'
git push origin 'vX.Y.Z'
```

Never move or delete an existing stable tag. A newer promotion adds a new tag on its own commit. The tag records the stable source. Reinstalling a stable version later uses the install procedure with that tag's commit as `--revision`

### Record a promotion

Record the tag, the promoted full source SHA, the check run and its head SHA, and the installed wheel release identity in the deployment evidence record. The [installed verification record](evidence/deployment/2026-09-22-om1-installed.md) shows the provenance format

### Roll back after promotion

Two faults have different paths:

- A bad application release on `om1` uses the [application rollback](#application-rollback) command. It returns to the previously installed release. Reinstall the reviewed source afterwards with the install procedure
- A regretted stable promotion identifies the previous stable tag. Reinstall that tag's commit with the install procedure. The application rollback command remains the fast path to the previously installed release

## Install or upgrade

Run the dotfiles entrypoint as `pascal` on `om1`. Supply the absolute root of a clean checkout and its independently reviewed full commit

```sh
html-publish-install \
	--source /absolute/path/to/reviewed/html-publish \
	--revision '<reviewed full lowercase commit SHA>'
```

The [reviewed dotfiles installer](https://github.com/pascalandy/dotfiles/blob/e868e5246d60960fd68ecebb461a49621a86e036/dot_local/bin/executable_html-publish-install) rejects the wrong machine, user, operating system, dirty checkout, or mismatched revision. It invokes `uv run --frozen python -m html_publish.deploy install --source` inside that checkout. It does not install skills or enable user linger

The deployment module builds a wheel on `om1` and exports the locked runtime requirements from `uv.lock`. It installs both in a content-addressed virtual environment. The release ID hashes the wheel and requirements bytes. The module writes the publisher configuration and user unit, starts the service, installs the Tailscale route, and runs health checks. Repeating the command with the same wheel and requirements reports `unchanged`. A changed wheel or a lockfile-only change to the exported requirements creates and activates a new application release. `just deploy-om1` remains a repository convenience command without the dotfiles entrypoint's machine and revision checks

The systemd unit keeps the backward-compatible `python -m html_publish.server --directory <public>`
command and passes the nonsecret publisher-config path through
`HTML_PUBLISH_PUBLISHER_CONFIG`. Older wheels ignore that environment variable and continue to
serve stable files with the same command. A new wheel enables the catalogue only when the config
loads, its runtime matches the exact served public directory, and the actual bound listener address
is loopback. `html-publish --config <publisher.json> host serve` also enables the catalogue on an
actual loopback listener. If the managed config is invalid or mismatched on loopback, static pages
continue from the explicit directory and `/_catalogue/` returns a generic 503 without probing
another archive. On a wildcard or non-loopback listener, static serving stays unchanged, the
catalogue route returns 404, and no catalogue archive is read. With the environment variable absent,
standalone file-only behavior remains unchanged and the route returns 404. The catalogue is available
at `<base_url>_catalogue/`, for example `https://publisher.example/pages/_catalogue/`. It reads Git
history and selection on each request; it needs no archive migration.

Before upgrading this route, run the existing manual on-`main` Checks procedure above against the
exact candidate SHA. Install only that checked SHA with the authorized `html-publish-install`
entrypoint. Keep the existing private Tailscale Serve mapping and its user/device ACL. Do not add
Funnel or another public ingress. Confirm the mapping has no unexpected handlers and no Funnel
entry. An authenticated second tailnet client must be allowed by the ACL.

After the service restarts, check loopback health at
`http://127.0.0.1:4177/_html-publish-health`. Also request an existing publication and the
catalogue through loopback at `http://127.0.0.1:4177/<name>/` and
`http://127.0.0.1:4177/_catalogue/`. From the authenticated second tailnet client, request the
same existing canonical publication URL and `<base_url>_catalogue/`. If any check fails, use the
existing [application rollback](#application-rollback) procedure to restore the previous wheel.
After rollback, recheck loopback health and existing stable publication URLs. A previous wheel
without catalogue support may correctly return 404 for `<base_url>_catalogue/`; compare rollback
health with that previous wheel's capabilities. Do not change the archive or publication URLs.

To preview an install without changing anything, run the preflight alone from the checkout. The JSON result reports `outcome` `planned`, `release` `null`, and whether install would write the configuration or create the route. Add `-v` to print each step on stderr, or `--debug` to add every command with its timing

```sh
uv run --frozen python -m html_publish.deploy install --source "$PWD" --dry-run
```

The installer checks configuration, route ownership, unit state, and pointer shape before creating deployment state or preparing a wheel. A conflicting configuration or route stops the install before activation. It checks those inputs again after preparing the release. Existing routes on ports 443, 8443, and 5173 remain untouched

On activation failure, recovery restores this attempt's unit and configuration bytes and modes, exact application symlinks, and enabled state. This also applies to same-wheel reinstalls. Recovery refuses to overwrite a file, pointer, or route that no longer matches this attempt's writes. It removes only a newly created, still-matching `/html-publish` handler. It never restores a complete Tailscale Serve snapshot

The error reports both the original failure and any recovery failures. If file or pointer recovery fails, the installer skips restarting the recovered service and reports that omission. Inspect the reported state before retrying. Application releases, the archive, and publication runtime remain in place. An incomplete application release is retained for inspection and blocks reuse of that wheel and requirements until the operator resolves it

Run one installer at a time. Recovery is scoped to a caught failure in the current process. It is not a durable transaction across SIGKILL, crashes, or power loss. The installer accepts enabled, disabled, or absent units and refuses other unit-file states before changing them. Child commands have a 120-second deadline, followed by bounded process-group termination and direct-child reaping

SIGTERM and SIGINT cancel the deploy command, stop its owned command group, and enter the same caught-failure recovery for install or rollback. Cancellation stops health checks instead of recording a failed check and continuing. The command reports the cancellation and any recovery failures as JSON on stderr, then exits 143 for SIGTERM or 130 for SIGINT. Further cancellation signals do not interrupt cleanup or recovery. The command restores the caller's prior signal handlers when it returns

## Storage and ownership

The `pascal` user owns the service and all deployment state

| Purpose | Path |
| --- | --- |
| Application releases | `/home/pascal/.local/share/html-publish/app-releases` |
| Active application pointer | `/home/pascal/.local/share/html-publish/current` |
| Previous application pointer | `/home/pascal/.local/share/html-publish/previous` |
| Incoming transfer staging | `/home/pascal/.local/share/html-publish/incoming` |
| Publication Git archive | `/home/pascal/.local/share/html-publish/archive.git` |
| Publication runtime | `/home/pascal/.local/share/html-publish/runtime` |
| Publisher configuration | `/home/pascal/.config/html-publish/publisher.json` |
| User systemd unit | `/home/pascal/.config/systemd/user/html-publish.service` |
| Archive backup timer | `/home/pascal/.config/systemd/user/pascalandy-html-publish-backup.timer`, installed by the dotfiles repository |
| Archive backup remote | `git@github.com:pascalandy/html-publish-archive.git`, branch `published`, private |

The user service listens on `127.0.0.1:4177`. Tailscale serves HTTPS on port 8444 and proxies `/html-publish` to that loopback service

The generated service sets `ProtectSystem=strict` and `ProtectHome=read-only`. Publisher commands run outside that service and retain their normal write access. Before installing on a host, prove that its user manager enforces these settings with a temporary service. The following rehearsal uses only a fresh private tree and a transient unit. It does not change `html-publish.service` or any route

```sh
rehearsal=$(mktemp -d "$HOME/.local/state/html-publish-sandbox.XXXXXX")
python3 - "$rehearsal" <<'PY'
import sys
from pathlib import Path
root = Path(sys.argv[1])
for name in ("archive.git", "runtime/releases/a", "runtime/public", "app-releases", "config"):
    (root / name).mkdir(parents=True, exist_ok=True)
(root / "runtime/releases/a/index.html").write_text("sandbox read proof")
(root / "runtime/public/page").symlink_to("../releases/a")
(root / "probe.py").write_text('''import errno, sys
from pathlib import Path
root = Path(sys.argv[1])
readonly = sys.argv[2] == "readonly"
assert (root / "runtime/public/page/index.html").read_text() == "sandbox read proof"
for name in ("archive.git", "runtime/releases/a", "runtime/public", "app-releases", "config"):
    target = root / name / "write-probe"
    try:
        target.write_text("probe")
    except OSError as error:
        assert readonly and error.errno in (errno.EROFS, errno.EACCES, errno.EPERM), error
    else:
        target.unlink()
        assert not readonly, f"Unexpected write access to {target}"
print("PASS selected export readable; " + ("writes denied" if readonly else "baseline writes allowed"))
''')
PY
python3 "$rehearsal/probe.py" "$rehearsal" writable
systemd-run --user --wait --pipe --collect \
  --unit="html-publish-sandbox-$(basename "$rehearsal")" \
  --property=Type=oneshot --property=TimeoutStartSec=30 \
  --property=NoNewPrivileges=yes --property=PrivateTmp=yes \
  --property=ProtectSystem=strict --property=ProtectHome=read-only \
  "$(command -v python3)" "$rehearsal/probe.py" "$rehearsal" readonly
```

Require both `PASS` results and exit status 0. Preserve the rehearsal tree and command output as evidence. Unit generation tests alone do not prove host enforcement

## Health checks

Run the complete application and route check through the installed application on `om1`

```sh
/home/pascal/.local/share/html-publish/current/.venv/bin/html-publish-deploy health
```

The JSON result reports the active application release and checks the user service, the exact Tailscale route, the loopback health endpoint, and the HTTPS health endpoint. The command exits 75 when every failed check is an HTTP probe that could not connect, for example while the restarted service is still starting; rerun it after a short wait. Any other failed check exits 1

For direct host diagnosis, run

```sh
ssh pascal@om1.donkey-arcturus.ts.net \
  'systemctl --user status html-publish.service'

ssh pascal@om1.donkey-arcturus.ts.net \
  'tailscale serve status --json'
```

The stable publication root is `https://om1.donkey-arcturus.ts.net:8444/html-publish/`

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
version. If the revisions differ, inspect [the interrupted publication](#interrupted-publications)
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

Restore appends history and keeps the stable URL. A failed or lost mutation result does not establish a new baseline. Retain the original expected revision and intended bytes for an identical retry. The [installed run](evidence/deployment/2026-09-22-om1-installed.md#publication-browser-and-second-device-evidence) records this six-command workflow, a stale conflict, and restored A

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

Save the `active_revision` only after the page A publish exits successfully and reports a successful outcome. The [bundled core guide](../html_publish/guides/core.md) owns the canonical shell pattern. After changing the local source to B, preview and publish the guarded update with that accepted revision. A later `status` result is read-only evidence and does not replace this value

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

## Publication recovery and cleanup

Use the [installed commands](#use-the-six-installed-commands) to inspect saved and active state, verify delivery, read history, and restore a prior revision without manual Git commands

### Interrupted publications

An interrupted publication leaves one of three durable states, and `status` reports each one. Before the archive branch advances, the previous saved and active state remains authoritative and the original input is retried. After the branch advances but before selection, `status` reports the saved-but-inactive revision and an identical retry with the original valid expectation reuses it without a duplicate commit. After the release rename, the same retry validates and reuses the existing export. After selection, the page may be active but unverified: run `verify`, then repeat identical input, which returns `unchanged` without another commit. Changed live content against the old expectation conflicts

A process kill releases the publication lock, so a retry can acquire it immediately. Process-interruption recovery is proven; power-loss resilience is not claimed

### Private failed staging

A failed export or a failed activation keeps its private staging directory under `runtime/staging` and reports its path and size in the error. Successful commands remove only their own staging. `status` reports pending staging entries and their total size under `staging`

Reviewed manual cleanup after confirming no publication is in flight:

1. Run `status` and confirm no other publisher process holds the lock
2. Run `verify` for every name you expect to be active and confirm each passes
3. Remove only `runtime/staging/release-*` and `runtime/staging/link-*` entries
4. Leave `runtime/releases`, `runtime/public`, and the Git archive untouched

An orphaned Git ref lock is reported in the `archive_failure` message and is never removed automatically. After confirming no publisher process runs, remove the named `*.lock` file under the archive and retry

## Remote backup

The archive is the only copy of every saved page version. A daily job outside the publisher pushes its `published` branch to the private GitHub repository `pascalandy/html-publish-archive`. The dotfiles repository owns the job and installs it on `om1` only: the `pascalandy-html-publish-backup` user timer and service, and the `html-publish-backup` script. The publisher never pushes, and the archive keeps no remote configuration

Status on 2026-09-28: the job is written and tested in the dotfiles repository, but it is not deployed on `om1`. The private GitHub repository exists and has received no push. Until the first push succeeds, the archive has no remote copy. The remaining proof is a timer-driven push whose tip matches the archive, and a [restore drill](evidence/backup/2026-09-28-restore-drill.md) run with `--source git@github.com:pascalandy/html-publish-archive.git`

The job runs this push. It ignores global and system Git configuration, disables hooks, and fails instead of prompting for SSH input:

```sh
GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1 GIT_TERMINAL_PROMPT=0 \
	GIT_SSH_COMMAND='/usr/bin/ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes -i /home/pascal/.ssh/id_ed25519' \
	/usr/bin/git -c core.hooksPath=/dev/null \
	--git-dir /home/pascal/.local/share/html-publish/archive.git \
	push --porcelain git@github.com:pascalandy/html-publish-archive.git refs/heads/published:refs/heads/published
```

The job logs the tip it pushes, then Git's result for the branch: `[new branch]` on the first push, the old and new commits on an update, and `[up to date]` when nothing changed. The branch only moves forward, so the push never needs force. If GitHub rejects a push as non-fast-forward, the archive or the backup was replaced. Stop and compare both histories. Never force-push or rewrite either history

To back up right after an important publication, start the job and compare both branch tips:

```sh
systemctl --user start pascalandy-html-publish-backup.service
journalctl --user -u pascalandy-html-publish-backup.service -n 20
git ls-remote git@github.com:pascalandy/html-publish-archive.git refs/heads/published
git --git-dir /home/pascal/.local/share/html-publish/archive.git rev-parse published
```

### What the backup covers

The backup holds the full `published` history, with every `site/` tree and every private `record/` tree. It does not hold the runtime, the publisher and client configurations, receipts, the application releases, or the host and route records. A restore rebuilds the runtime from the archive. The [install procedure](#install-or-upgrade) rebuilds the application and its configuration

While daily pushes succeed, up to one day of publications exists only on `om1`. A failed push extends that window until the next successful push. It raises no alert, so read the job's journal to confirm the last run

GitHub warns about files larger than 50 MiB and rejects files larger than 100 MiB. The archive already holds one file of about 51 MiB. The publisher's default `max_bytes` input limit is 100 MiB, so no captured file can exceed the GitHub limit. If you raise `max_bytes`, one larger file blocks every later push, because the archive history is never rewritten

### Recover the editable source on another machine

Start with the publication name and the private [GitHub backup on `published`](https://github.com/pascalandy/html-publish-archive/tree/published). Open the name's directory or check out that branch locally. The commit history lets you select an older version. Work from a single archive commit throughout recovery.

1. Look for `<name>/record/source/`. For Markdown, recover that entire directory and inspect its sibling `provenance.json`. With a [disposable local publisher configuration](../html_publish/guides/core.md#configure-a-target), run the following against the recovered directory. Set `entry` to the path recorded in the provenance. Compare the returned `render_profile_id` and `requested_revision` with `render_profile_id` and `site_revision` in the provenance. If the profiles differ, use a publisher version with the recorded profile.

   ```sh
   html-publish --config publisher.json --json plan --name "$name" \
     --source "$source_dir" --format markdown --entry "$entry" \
     --target http://127.0.0.1:8000/
   ```

2. For HTML, look for the catalogue's `source_url` in the archived entry's head and look up the name in the private [source recovery register](https://github.com/pascalandy/html-publish-archive/tree/sources). Match the register's site revision to the version you selected. For a documented hand-authored site, recover the whole `<name>/site/` directory. For a generated site, use the producer's source commit, build inputs and recipe. If neither location identifies the inputs, record what is missing and leave reconstruction unverified.

For a new generated page, commit the inputs, template, generator and its build instructions to the producer's repository before publication. Put a link to that directory **at the source commit** in the page's [catalogue metadata](contract.md#s13-private-publication-catalogue). Preserve any additional build inputs outside the publisher host, with the same access controls as their project. A link to a moving branch or an untracked local file cannot identify the version used.

To check recovery, build from the backed-up sources in a new directory and compare the resulting site with `<name>/site/` at the selected archive commit. Then change one input in the disposable copy and verify that the expected part of the output changes. These checks can run while the publisher is offline.

### Restore from the backup

A restore brings back each page's newest archived version. If an interrupted publication left a saved but inactive version, that version becomes live

1. Stop the service with `systemctl --user stop html-publish.service`. Move any damaged archive and runtime aside, and keep them until the restore succeeds
2. Clone the backup into the configured archive path:

   ```sh
   git clone --bare --branch published git@github.com:pascalandy/html-publish-archive.git \
       /home/pascal/.local/share/html-publish/archive.git
   ```

3. Confirm that the publisher configuration points at that archive and at a runtime path that does not exist yet. Start the service with `systemctl --user start html-publish.service`
4. Restore every page. `status` and `history` fail until the first restore recreates the runtime, so read each page's newest commit with Git. Set the variables as in [Use the six installed commands](#use-the-six-installed-commands). Pass no `--expected-revision`, because an expectation conflicts with an absent page:

   ```sh
   archive=/home/pascal/.local/share/html-publish/archive.git
   for name in $(git --git-dir "$archive" ls-tree -d --name-only published); do
       commit="$(git --git-dir "$archive" log -1 --format=%H published -- "$name")"
       "$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json restore \
           --name "$name" --archive-commit "$commit" --target "$PUBLISHER_TARGET"
   done
   ```

5. Require exit 0, outcome `published`, and verification `passed` for every page. Then run `status` and confirm that every page is `selected`

The [restore drill record](evidence/backup/2026-09-28-restore-drill.md) proves steps 2 to 5 with a clone of the live archive and a throwaway loopback publisher. It did not clone from GitHub

## Application rollback

Roll back to the previously installed application release

```sh
/home/pascal/.local/share/html-publish/current/.venv/bin/html-publish-deploy rollback
```

To select a known installed release, run the deployment module with its release ID

```sh
/home/pascal/.local/share/html-publish/current/.venv/bin/html-publish-deploy rollback \
	--release 'sha256-<wheel-and-locked-requirements-digest>'
```

Add `--dry-run` to name the release rollback would select without changing a pointer or the service.

Rollback changes the application release pointer and restarts the service. It does not restore publication content or earlier unit and configuration files. A failed rollback restores the exact original application pointers if they still match this attempt's writes. Recovery restart failures remain visible in the error

Return to the reviewed checkout with the same `html-publish-install --source ... --revision ...` command after a rollback

## Known limits

- User linger was enabled separately on 2026-09-22 after the installed preservation checks. A later user reboot produced [bounded postboot startup and delivery evidence](evidence/deployment/2026-09-22-om1-installed.md#successful-postboot-checks-after-user-reboot). The [expired recorder attempt](evidence/deployment/2026-09-22-om1-installed.md#expired-recorder-attempt) captured neither the outage nor the recovery
- A lost SSH connection can leave its private `incoming` directory for operator inspection. The client deadline cannot prove that remote publication stopped
- Application rollback changes the application release pointer; it does not restore publication content. Publication restore is available through the installed CLI
- The [remote backup](#remote-backup) is not deployed yet. Once deployed, it runs daily, so up to one day of publications exists only on `om1` while pushes succeed. A failed push raises no alert
- The browser and second-device fault matrices remain deferred. Browser and second-device success transitions are recorded. Controlled SSH and SCP fixtures cover transport failures and timeouts, and separate private stores cover installed-executable faults
- The workflow is a controlled private MVP and is not production-ready

## Installed Linux user service

Use this path only with a separate Linux account or host approved for the setup. The existing
`om1` installer above has its own release and recovery procedure. Install a wheel as a durable uv
tool, then select an absolute publisher config:

```sh
uv tool install --from /absolute/path/html_publish-0.1.0-py3-none-any.whl html-publish
html-publish --config /absolute/path/publisher.json host serve --port 4177
html-publish --config /absolute/path/publisher.json --json host setup
html-publish --config /absolute/path/publisher.json --json host setup --apply
html-publish --config /absolute/path/publisher.json --json host route setup
html-publish --config /absolute/path/publisher.json --json host route setup --apply
```

`host serve` stops serving on SIGINT or SIGTERM and dies from that signal, so systemd records a
clean stop. It writes its access log only with `-v`. `host setup` previews by default. Apply writes a record at
`$XDG_STATE_HOME/html-publish/hosts/<unit-name>.json`, or under `~/.local/state` when the variable is
unset. It writes `<unit-name>.service` under `$XDG_CONFIG_HOME/systemd/user`, or under `~/.config`.
The default unit name is `html-publish.service`. Use `--unit-name html-publish-<name>` to isolate a
verification installation. Apply starts or restarts the user unit, checks loopback health, and
returns each completed or uncertain effect. Repeat apply returns `unchanged` without a restart.

`host route setup` is a separate command from service setup. It previews one route for an already
owned healthy service by default. Ordinary `host setup --apply` manages only the owned user service
and never inspects or changes Tailscale. Route setup checks the exact recorded configuration,
package, executable, unit, user-manager state, listener, and loopback health before it inspects
Tailscale. The command has no route port or target override. It takes the loopback port from the
service record and derives the HTTPS host, port, and mount from the configured public URL.

Route ownership uses a separate unit-keyed record under
`$XDG_STATE_HOME/html-publish/routes/<unit-basename>.json`, or under `~/.local/state` when the
variable is unset. Preview reads that record but never creates or changes it. It reports the selected
service, route, node and Serve observations, prerequisites, ownership, route decision, blockers, and
proposed effects. An unrecorded equal route is foreign. Owned, pending, drifted, colliding, and
unfamiliar state remain distinct decisions. Every blocker clears proposed effects.

`host route setup --apply` reloads the selected configuration and rechecks the owned service, node,
route, collisions, and Funnel exposure before it changes one scoped Serve path. It writes pending
route ownership before invoking Serve, then checks the selected route and surrounding Serve state.
Only an exact match can complete ownership. A retry proceeds only when the matching pending route
remains absent and its saved HTTPS-port state matches. An equal route after an uncertain command
remains pending. A verified owned repeat returns `unchanged` without a Serve write.

Route apply configures the mapping but does not prove private HTTPS delivery. Issue #60 remains
blocked until an authenticated disposable Linux node and a second tailnet client are available for
the exact-byte create and update checks. The existing `om1` installer remains a separate deployment
workflow with its own route lifecycle and evidence.

The [installed Linux hosting recipe](../.agents/skills/verify-html-publish/features/installed-linux-hosting.md)
owns the focused command and artifact fields for controlled installed-wheel evidence. Its fake
systemctl and Tailscale state can show CLI behavior and state preservation, but cannot prove a real
service restart or private HTTPS delivery. The isolated user-service job in
`.github/workflows/host-systemd.yml` proves restart only after it passes on hosted Ubuntu.

To remove the isolated verification installation, read its record first and compare the current
unit bytes, mode, and effective `FragmentPath`. If they still match,
stop and disable only its named unit, remove only its unit file, run `systemctl --user daemon-reload`,
and remove only its host record.
Leave the archive, runtime, receipts, config, and uv tool installation intact. The hosted Ubuntu
script performs these scoped checks. External HTTPS configuration has a separate lifecycle.
