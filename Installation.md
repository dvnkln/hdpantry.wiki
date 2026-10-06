hdpantry runs as a single Docker container. All data lives in one volume.

## 1. Folder and files

The quick way – create a folder and download the two files into it:

```bash
mkdir hdpantry && cd hdpantry
curl -fsSLO https://raw.githubusercontent.com/dvnkln/hdpantry/main/docker-compose.yml
curl -fsSL -o .env https://raw.githubusercontent.com/dvnkln/hdpantry/main/.env.example
```

No `curl` on your system? `wget` does the same:

```bash
wget https://raw.githubusercontent.com/dvnkln/hdpantry/main/docker-compose.yml
wget -O .env https://raw.githubusercontent.com/dvnkln/hdpantry/main/.env.example
```

Or create the folder by hand with this `docker-compose.yml`:

```yaml
services:
  hdpantry:
    image: ghcr.io/dvnkln/hdpantry:latest
    container_name: hdpantry
    restart: unless-stopped
    ports:
      - '3000:3000'
    env_file: .env
    volumes:
      - hdpantry-data:/data

volumes:
  hdpantry-data:
```

**Another port?** Change the left side of `3000:3000` (e.g. `8080:3000`) and adjust `ORIGIN` accordingly.

## 2. .env

Fill in the `.env` file you downloaded – or create it next to the `docker-compose.yml` (template: [`.env.example`](https://github.com/dvnkln/hdpantry/blob/main/.env.example)):

```env
SECRET=
TZ=Europe/Berlin
ORIGIN=http://192.168.1.50:3000
```

| Variable | What to put in |
| --- | --- |
| `SECRET` | Random string, at least 32 characters: `openssl rand -hex 32` |
| `TZ` | Your [time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g. `Europe/Berlin` |
| `ORIGIN` | **Exactly** the address you open the app with (protocol + host + port, no trailing slash) – otherwise login fails. Several addresses: comma-separated |

Examples for `ORIGIN`:

- `http://192.168.1.50:3000`
- `https://pantry.example.com` behind a reverse proxy

These three are all there is. Everything else is set inside the app.

## 3. Start

```bash
docker compose up -d
```

Open the `ORIGIN` address. On the first start you choose the language and create your account – the only one of the installation.

## 4. HTTPS

The scanner uses the camera of your phone, and browsers only allow that over HTTPS. The same goes for installing hdpantry as an app. See [[HTTPS]].

## Later

- A new version? See [[Updating]].
- Rather build the image yourself? See [[Development]].

## Trouble?

- **Login or any form fails with “Cross-site POST form submissions are forbidden” (403):** `ORIGIN` does not match the address in your browser exactly. See [[HTTPS]].
- **The container stops right away with “SECRET must be set …”:** `SECRET` is missing or shorter than 32 characters. Check with `docker logs hdpantry`.
- **Forgot your password?** See [[Reset your password]].
