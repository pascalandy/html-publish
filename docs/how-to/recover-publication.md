# Recover an interrupted publication on om1

Use the [installed commands](publish-om1.md#use-the-six-installed-commands) to inspect saved and active state, verify delivery, read history, and restore a prior revision without manual Git commands

## Interrupted publications

An interrupted publication leaves one of three durable states, and `status` reports each one. Before the archive branch advances, the previous saved and active state remains authoritative and the original input is retried. After the branch advances but before selection, `status` reports the saved-but-inactive revision and an identical retry with the original valid expectation reuses it without a duplicate commit. After the release rename, the same retry validates and reuses the existing export. After selection, the page may be active but unverified: run `verify`, then repeat identical input, which returns `unchanged` without another commit. Changed live content against the old expectation conflicts

A process kill releases the publication lock, so a retry can acquire it immediately. Process-interruption recovery is proven; power-loss resilience is not claimed

## Private failed staging

A failed export or a failed activation keeps its private staging directory under `runtime/staging` and reports its path and size in the error. Successful commands remove only their own staging. `status` reports pending staging entries and their total size under `staging`

Reviewed manual cleanup after confirming no publication is in flight:

1. Run `status` and confirm no other publisher process holds the lock
2. Run `verify` for every name you expect to be active and confirm each passes
3. Remove only `runtime/staging/release-*` and `runtime/staging/link-*` entries
4. Leave `runtime/releases`, `runtime/public`, and the Git archive untouched

An orphaned Git ref lock is reported in the `archive_failure` message and is never removed automatically. After confirming no publisher process runs, remove the named `*.lock` file under the archive and retry
