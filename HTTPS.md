HTTPS is recommended in general – also when you only use hdpantry at home.

- **Your login:** without HTTPS, your password and login travel unencrypted through your network (see [[Privacy and security]]).
- **The camera:** browsers only let a web page use the camera over HTTPS (or on `localhost`). Without HTTPS the live scanner will not work on your phone; taking a photo of a code and typing a code will work either way.

## Setting it up

hdpantry itself speaks plain HTTP and expects a **reverse proxy** in front of it for HTTPS – for example [Nginx Proxy Manager](https://nginxproxymanager.com), [Caddy](https://caddyserver.com) or [Traefik](https://traefik.io).

1. Point the proxy at the container (e.g. `http://<server>:3001`).
2. Put the HTTPS address into `ORIGIN` in your `.env`, e.g. `ORIGIN=https://pantry.example.com`.
3. Restart: run the `docker compose … up -d` command from [[Installation]] again.
4. Open hdpantry through the proxy and confirm the proxy under **Settings → Server → Connection** (see below). The overview at the top of that page shows at a glance whether everything is fine.

The proxy has to pass the original host name on to hdpantry (the `Host` header).

- Nginx Proxy Manager, Caddy and Traefik do this by default.
- Plain nginx needs `proxy_set_header Host $http_host;` next to `proxy_pass`.

## Several addresses

If you open hdpantry under more than one address (for example via your domain and directly via IP), list all of them, comma-separated. The first one is the main address:

```env
ORIGIN=https://pantry.example.com,http://192.168.1.50:3001
```

If the address in the browser is not in this list, logging in and every form fail with a 403 error.

## Confirming the reverse proxy

**Why**

- After several wrong passwords, hdpantry blocks the address they came from for a while (see [[Privacy and security]]).
- Behind a reverse proxy every request reaches hdpantry from the proxy, so all visitors look like one and the same address: a stranger guessing passwords would block you as well.
- The proxy passes the visitor's real address along (header `X-Forwarded-For` – Nginx Proxy Manager, Caddy and Traefik do this by default).
- Anybody could send such a header, though, so hdpantry only believes it once the proxy is confirmed.
- Someone who opens hdpantry directly, past the proxy, cannot pretend to be somebody else – the port of the container does not have to be closed for this.

> Nothing breaks without this step: login works either way, only the block after wrong passwords is less precise.

**How**

The **Connection** box shows how your request arrived and offers the way that works in your set-up:

| The box shows | What to do |
| --- | --- |
| _Reverse proxy not confirmed_, with a button | Press **Confirm reverse proxy**. hdpantry then trusts requests coming from the proxy's address. |
| _Reverse proxy not confirmed_, with three numbered steps | The proxy proves itself with a key: create the key, add the line shown there to your proxy, reload the page. |

- **With the button:** if the proxy runs in a container, its address can change when it is recreated. Enter the range of its Docker network under _Advanced_ instead (e.g. `172.18.0.0/16`).
- **With the steps:** this appears in set-ups where Docker forwards all connections itself and every request seems to come from the same address (rootless Docker, a proxy on the Docker host itself, IPv6).

### Where the key line goes

The page shows the line with your key filled in (hidden as dots until you press the eye; _Copy_ always copies the real line).

**Nginx Proxy Manager**

1. _Hosts → Proxy Hosts_, open your hdpantry host with _Edit_.
2. Tab **Custom Locations** → **Add Location**.
3. _Location_: `/` – and _Scheme_, _Forward Hostname / IP_ and _Forward Port_ exactly as on the _Details_ tab (yes, a second time).
4. Press the **gear button next to the Location field** and paste the line:

   ```nginx
   proxy_set_header X-Hdpantry-Proxy-Key "<key>";
   ```

5. **Save**.

> The host's own settings box (the gear at the top right of the tabs, called _Advanced_ in older versions) does **not** work for this line: Nginx Proxy Manager ignores it there without a warning.

**Caddy** – inside the `reverse_proxy` block of your Caddyfile:

```
pantry.example.com {
	reverse_proxy 192.168.1.50:3001 {
		header_up X-Hdpantry-Proxy-Key "<key>"
	}
}
```

**Traefik** – two more labels on the hdpantry container (use the name of your own router instead of `hdpantry`):

```yaml
labels:
  - traefik.http.middlewares.hdpantry-key.headers.customrequestheaders.X-Hdpantry-Proxy-Key=<key>
  - traefik.http.routers.hdpantry.middlewares=hdpantry-key
```

**nginx** – inside the `location` block that has `proxy_pass`:

```nginx
location / {
	proxy_pass http://192.168.1.50:3001;
	proxy_set_header Host $http_host;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
	proxy_set_header X-Hdpantry-Proxy-Key "<key>";
}
```

**Afterwards**

- Reload the page through the proxy: it should say **Reverse proxy confirmed** and name the address of your own device or internet connection.
- Treat the key like a password. _New key_ replaces it (the proxy then needs the new line).
- With several proxies in a row (for example Cloudflare in front of your own proxy), also enter the outer ones under _Advanced_, so hdpantry skips them when reading the visitor's address.

## Installing as an app

hdpantry can be added to your home screen and then opens full screen with its own icon.

- **Android (Chrome, Edge):** menu → _Install app_ / _Add to Home screen_. Long-pressing the icon afterwards offers **Scan** as a shortcut.
- **iPhone, iPad (Safari):** _Share_ → _Add to Home Screen_
- **Computer (Chrome, Edge):** install icon in the address bar

Good to know:

- Browsers only install web apps from **HTTPS** addresses. On plain `http://` Safari still adds hdpantry to the home screen; Chrome only creates a bookmark.
- The installed app is the same page as in the browser: it needs your server to be reachable and keeps nothing of your stock on the device.
- Only the app's own files (scripts, styles, symbols) are kept by the browser so it starts faster.
