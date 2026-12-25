# Controlled om1 deployment

`om1` serves private pages over Tailscale HTTPS. To publish or update a page, follow the [bundled core guide](../../html_publish/guides/core.md#publish-with-a-durable-receipt).

The `html-publish` MVP keeps application releases separate from publication data.

| Task | Where to start |
| --- | --- |
| Install or upgrade the publisher on `om1` | Review the [requirements](#requirements), [check the candidate](#check-a-candidate), then [install the checked commit](#install-or-upgrade) |
| Diagnose a service or HTTPS failure | [Check the service and the Tailscale route](health.md) |
| Recover from an interrupted publication | [Inspect the saved and active revisions](recover-publication.md#interrupted-publications) |
| Restore one page to an earlier revision | Use the [installed `restore` command](publish-om1.md#use-the-six-installed-commands). The page keeps its URL |
| Roll back the application | [Switch to an earlier installed release](rollback.md). The service restarts and page content stays unchanged |

## Requirements

The working machine needs this checkout, `uv`, Git, `ssh`, and `scp`. SSH must resolve `pascal@om1.donkey-arcturus.ts.net` with strict host-key checking and noninteractive authentication

`om1` needs a clean checkout of this repository, the reviewed dotfiles `html-publish-install` command, `uv`, Git, Python, Tailscale, and a user systemd instance. The [installed verification record](../evidence/deployment/2026-09-22-om1-installed.md) names the exact source, installer, wheel, and proof limits. The [installed skills and authoring record](../evidence/skills/2026-09-22-installed-skills-and-authoring.md) owns the managed skill identity, receipt workflow, authoring cutover, and their proof limits. The [earlier deployment record](../evidence/deployment/2026-09-21-om1-controlled-mvp.md) retains its original scope

Before installing, [check the service permissions](#check-service-permissions) and review [storage and ownership](../reference/om1.md).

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

Record the tag, the promoted full source SHA, the check run and its head SHA, and the installed wheel release identity in the deployment evidence record. The [installed verification record](../evidence/deployment/2026-09-22-om1-installed.md) shows the provenance format

### Roll back after promotion

Two faults have different paths:

- A bad application release on `om1` uses the [application rollback](rollback.md) command. It returns to the previously installed release. Reinstall the reviewed source afterwards with the install procedure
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
existing [application rollback](rollback.md) procedure to restore the previous wheel.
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

## Check service permissions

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
