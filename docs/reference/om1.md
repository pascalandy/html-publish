# om1 storage and limits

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

## Known limits

- User linger was enabled separately on 2026-09-22 after the installed preservation checks. A later user reboot produced [bounded postboot startup and delivery evidence](../evidence/deployment/2026-09-22-om1-installed.md#successful-postboot-checks-after-user-reboot). The [expired recorder attempt](../evidence/deployment/2026-09-22-om1-installed.md#expired-recorder-attempt) captured neither the outage nor the recovery
- A lost SSH connection can leave its private `incoming` directory for operator inspection. The client deadline cannot prove that remote publication stopped
- Application rollback changes the application release pointer; it does not restore publication content. Publication restore is available through the installed CLI
- The [remote backup](../how-to/backup.md) is not deployed yet. Once deployed, it runs daily, so up to one day of publications exists only on `om1` while pushes succeed. A failed push raises no alert
- The browser and second-device fault matrices remain deferred. Browser and second-device success transitions are recorded. Controlled SSH and SCP fixtures cover transport failures and timeouts, and separate private stores cover installed-executable faults
- The workflow is a controlled private MVP and is not production-ready
