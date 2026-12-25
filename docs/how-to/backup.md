# Back up and restore the publication archive

The archive is the only copy of every saved page version. A daily job outside the publisher pushes its `published` branch to the private GitHub repository `pascalandy/html-publish-archive`. The dotfiles repository owns the job and installs it on `om1` only: the `pascalandy-html-publish-backup` user timer and service, and the `html-publish-backup` script. The publisher never pushes, and the archive keeps no remote configuration

Status on 2026-09-28: the job is written and tested in the dotfiles repository, but it is not deployed on `om1`. The private GitHub repository exists and has received no push. Until the first push succeeds, the archive has no remote copy. The remaining proof is a timer-driven push whose tip matches the archive, and a [restore drill](../evidence/backup/2026-09-28-restore-drill.md) run with `--source git@github.com:pascalandy/html-publish-archive.git`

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

## What the backup covers

The backup holds the full `published` history, with every `site/` tree and every private `record/` tree. It does not hold the runtime, the publisher and client configurations, receipts, the application releases, or the host and route records. A restore rebuilds the runtime from the archive. The [install procedure](deploy-om1.md#install-or-upgrade) rebuilds the application and its configuration

While daily pushes succeed, up to one day of publications exists only on `om1`. A failed push extends that window until the next successful push. It raises no alert, so read the job's journal to confirm the last run

GitHub warns about files larger than 50 MiB and rejects files larger than 100 MiB. The archive already holds one file of about 51 MiB. The publisher's default `max_bytes` input limit is 100 MiB, so no captured file can exceed the GitHub limit. If you raise `max_bytes`, one larger file blocks every later push, because the archive history is never rewritten

## Recover the editable source on another machine

Start with the publication name and the private [GitHub backup on `published`](https://github.com/pascalandy/html-publish-archive/tree/published). Open the name's directory or check out that branch locally. The commit history lets you select an older version. Work from a single archive commit throughout recovery.

1. Look for `<name>/record/source/`. For Markdown, recover that entire directory and inspect its sibling `provenance.json`. With a [disposable local publisher configuration](../../html_publish/guides/core.md#configure-a-target), run the following against the recovered directory. Set `entry` to the path recorded in the provenance. Compare the returned `render_profile_id` and `requested_revision` with `render_profile_id` and `site_revision` in the provenance. If the profiles differ, use a publisher version with the recorded profile.

   ```sh
   html-publish --config publisher.json --json plan --name "$name" \
     --source "$source_dir" --format markdown --entry "$entry" \
     --target http://127.0.0.1:8000/
   ```

2. For HTML, look for the catalogue's `source_url` in the archived entry's head and look up the name in the private [source recovery register](https://github.com/pascalandy/html-publish-archive/tree/sources). Match the register's site revision to the version you selected. For a documented hand-authored site, recover the whole `<name>/site/` directory. For a generated site, use the producer's source commit, build inputs and recipe. If neither location identifies the inputs, record what is missing and leave reconstruction unverified.

For a new generated page, commit the inputs, template, generator and its build instructions to the producer's repository before publication. Put a link to that directory **at the source commit** in the page's [catalogue metadata](../reference/contract.md#s13-private-publication-catalogue). Preserve any additional build inputs outside the publisher host, with the same access controls as their project. A link to a moving branch or an untracked local file cannot identify the version used.

To check recovery, build from the backed-up sources in a new directory and compare the resulting site with `<name>/site/` at the selected archive commit. Then change one input in the disposable copy and verify that the expected part of the output changes. These checks can run while the publisher is offline.

## Restore from the backup

A restore brings back each page's newest archived version. If an interrupted publication left a saved but inactive version, that version becomes live

1. Stop the service with `systemctl --user stop html-publish.service`. Move any damaged archive and runtime aside, and keep them until the restore succeeds
2. Clone the backup into the configured archive path:

   ```sh
   git clone --bare --branch published git@github.com:pascalandy/html-publish-archive.git \
       /home/pascal/.local/share/html-publish/archive.git
   ```

3. Confirm that the publisher configuration points at that archive and at a runtime path that does not exist yet. Start the service with `systemctl --user start html-publish.service`
4. Restore every page. `status` and `history` fail until the first restore recreates the runtime, so read each page's newest commit with Git. Set the variables as in [Use the six installed commands](publish-om1.md#use-the-six-installed-commands). Pass no `--expected-revision`, because an expectation conflicts with an absent page:

   ```sh
   archive=/home/pascal/.local/share/html-publish/archive.git
   for name in $(git --git-dir "$archive" ls-tree -d --name-only published); do
       commit="$(git --git-dir "$archive" log -1 --format=%H published -- "$name")"
       "$HTML_PUBLISH" --config "$PUBLISHER_CONFIG" --json restore \
           --name "$name" --archive-commit "$commit" --target "$PUBLISHER_TARGET"
   done
   ```

5. Require exit 0, outcome `published`, and verification `passed` for every page. Then run `status` and confirm that every page is `selected`

The [restore drill record](../evidence/backup/2026-09-28-restore-drill.md) proves steps 2 to 5 with a clone of the live archive and a throwaway loopback publisher. It did not clone from GitHub
