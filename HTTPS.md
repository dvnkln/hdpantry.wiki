HTTPS is recommended in general – also when you only use hdpantry at home. Without it, your password and login travel unencrypted through your network (see [[Privacy and security]]).

For hdpantry there is a second reason: **browsers only let a web page use the camera over HTTPS** (or on `localhost`). Without HTTPS the live scanner will not work on your phone; taking a photo of a code and typing a code will work either way.

hdpantry itself speaks plain HTTP and expects a **reverse proxy** in front of it for HTTPS – for example [Nginx Proxy Manager](https://nginxproxymanager.com), [Caddy](https://caddyserver.com) or [Traefik](https://traefik.io).

1. Point the proxy at the container (e.g. `http://<server>:3001`).
2. Put the HTTPS address into `ORIGIN` in your `.env`, e.g. `ORIGIN=https://pantry.example.com`.
3. Restart: run the `docker compose … up -d` command from [[Installation]] again.

The proxy has to pass the original host name on to hdpantry (the `Host` header). Nginx Proxy Manager, Caddy and Traefik do this by default; plain nginx needs `proxy_set_header Host $http_host;` next to `proxy_pass`.

## Several addresses

If you open hdpantry under more than one address (for example via your domain and directly via IP), list all of them, comma-separated. The first one is the main address:

```env
ORIGIN=https://pantry.example.com,http://192.168.1.50:3001
```

If the address in the browser is not in this list, logging in and every form fail with a 403 error.

## Wrong passwords behind a reverse proxy

After several wrong passwords, hdpantry blocks the address they came from for a while (see [[Privacy and security]]). Behind a reverse proxy every request reaches hdpantry from the proxy, so for now all visitors count as one address: a stranger guessing passwords would block you as well, for up to 15 minutes at a time.

Telling visitors apart needs hdpantry to trust what the proxy passes along. The setting for that will arrive with the settings page; until then nothing breaks, the block is just less precise.
