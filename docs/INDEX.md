# html-publish documentation

To publish a page from your own machine, [save a receipt with the source](../html_publish/guides/core.md#publish-with-a-durable-receipt).
If you lost the result of a publish, [retry with the receipt](../html_publish/guides/recovery.md).

## How-to guides

| Task | Guide |
| --- | --- |
| Install or upgrade on `om1` | [Check a candidate, install it, and promote a stable tag](how-to/deploy-om1.md) |
| Diagnose an outage | [Check the service and the Tailscale HTTPS route](how-to/health.md) |
| Undo an application upgrade without changing pages | [Roll back the application](how-to/rollback.md) |
| Publish or restore one page at its stable URL | [Run the installed commands](how-to/publish-om1.md) or [use the remote client](how-to/publish-om1.md#remote-publication-and-observation) |
| Investigate different saved and active revisions or clean up failed staging | [Recover an interrupted publication](how-to/recover-publication.md) |
| Back up the archive or rebuild the runtime | [Check backup coverage](how-to/backup.md) and [restore from the backup](how-to/backup.md#restore-from-the-backup) |
| Find the original Markdown or HTML on another machine | [Recover editable source](how-to/backup.md#recover-the-editable-source-on-another-machine) |
| Host pages on a separate Linux account or machine | [Set up a Linux user service](how-to/linux-service.md) |

## Reference

- [Behavior contract by topic](reference/contract.md#reference-by-topic) covers command results, revisions, delivery, and privacy
- [Storage, ownership, and known limits on `om1`](reference/om1.md) lists paths, ports, and deployment constraints
- [Testing rules and checks](reference/testing.md) explains where tests belong and what `just check` enforces
- [Dated evidence](evidence/) records what each verification covered

## Explanation

- [Publisher architecture](explanation/architecture.md) describes how the modules store and activate revisions
