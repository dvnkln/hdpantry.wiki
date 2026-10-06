hdpantry runs as a single Docker container. All data lives in one volume.

> 🚧 There is **no published image yet** – hdpantry is in early development. Until the first release, build the image from the source code as described here.

## 1. Get the source

```bash
git clone https://github.com/dvnkln/hdpantry.git
cd hdpantry
```

## 2. .env

In that folder, create a `.env` file (template: [`.env.example`](https://github.com/dvnkln/hdpantry/blob/main/.env.example)):

```env
SECRET=
TZ=Europe/Berlin
ORIGIN=http://192.168.1.50:3001
```

| Variable | What to put in |
| --- | --- |
| `SECRET` | Random string, at least 32 characters: `openssl rand -hex 32` |
| `TZ` | Your [time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g. `Europe/Berlin` |
| `ORIGIN` | **Exactly** the address you open the app with (protocol + host + port, no trailing slash) – otherwise login fails. Several addresses: comma-separated |

Examples for `ORIGIN`:

- `http://192.168.1.50:3001`
- `https://pantry.example.com` behind a reverse proxy

These three are all there is. Everything else is set inside the app.

## 3. Build and start

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

This builds the image from the source and starts a container named `hdpantry-test` on port **3001**, with its own data volume.

Open the `ORIGIN` address. On the first start you choose the language and create your account – the only one of the installation.

**Another port?** Change the left side of `3001:3000` in `docker-compose.build.yml` and adjust `ORIGIN` accordingly.

## 4. HTTPS

The scanner uses the camera of your phone, and browsers only allow that over HTTPS. The same goes for installing hdpantry as an app. See [[HTTPS]].

## Trouble?

- **Login or any form fails with “Cross-site POST form submissions are forbidden” (403):** `ORIGIN` does not match the address in your browser exactly. See [[HTTPS]].
- **The container stops right away with “SECRET must be set …”:** `SECRET` is missing or shorter than 32 characters. Check with `docker logs hdpantry-test`.
- **Forgot your password?** See [[Reset your password]].
