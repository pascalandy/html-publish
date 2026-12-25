# Roll back the om1 application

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
