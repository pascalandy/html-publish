# Check the om1 service and HTTPS route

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
