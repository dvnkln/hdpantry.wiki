```bash
docker compose pull
docker compose up -d
```

That is all: the database is updated automatically on start and your stock stays as it is. Your data lives in the `hdpantry-data` volume and is not touched by pulling a new image.

- **What changed?** See the [release notes](https://github.com/dvnkln/hdpantry/releases). Inside the app, **Settings → About** shows the running version; click it to open the notes of exactly that version.
- **A specific version** instead of the newest: use e.g. `image: ghcr.io/dvnkln/hdpantry:0.1.0` in your `docker-compose.yml`.
- **To be safe**, make a backup before updating – see [[Backups and restore]].
