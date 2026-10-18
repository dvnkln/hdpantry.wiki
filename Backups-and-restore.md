All data is in one SQLite database inside the volume (`/data/hdpantry.db`): your stock, your account and your settings.

There are two ways to keep a copy, and they do different things:

| | Contains | Restored |
| --- | --- | --- |
| **Backup** (this page) | Everything: stock, account, settings | On the server, with the commands below |
| **[[Export and import]]** | Only the stock, as a readable file | In the app, with a few taps |

## Scheduled backups in the app

Under **Settings → Maintenance** the task **Backup** copies the database on a schedule. It is **off by default**.

- The switch in its row turns it on. A tap on the row unfolds the rest.
- **How often**, **time** (and the weekday for weekly): when the copy is made. Times are in the time zone of the server (`TZ` in `.env`). The small arrow next to “How often” brings back the default schedule.
- **How many backups to keep:** older ones are deleted automatically.
- **Run now** makes a backup right away – also while the task is off.

**How it went**

- The row says when the task runs and when it last ran; unfolded, it also shows how long that took and when it runs next.
- If a run fails, the reason is shown there, and **Settings → Server** lists it in its overview.
- If the server was off at the planned time, the backup is made shortly after the next start.

**Where the copies are**

- In `/data/backups` inside the volume, named like `hdpantry-2026-09-27_030000.db`.
- On the same page you can download or delete each one.

> A backup inside the volume does not help when the volume itself is lost. Download a copy from time to time, or include the volume in the backup of your server.

A backup file contains the scrambled form of your password (never the password itself) and your logins. Keep it as private as the server.

### The other tasks on that page

They look after the app itself:

- **Send notifications** – every hour, cannot be switched off. Whether anything is sent is decided under Settings → Notifications.
- **Database care**
- **Delete expired logins**

## Backing up the whole volume

That works as well – with one thing to watch:

- Copy it **while the container is stopped**, or always copy the three files `hdpantry.db`, `hdpantry.db-wal` and `hdpantry.db-shm` together.
- hdpantry keeps recent changes in the `-wal` file for a moment. A copy of only `hdpantry.db` taken while the app is running may be incomplete.
- The backups made by the app do not have this problem.

## Restoring a backup

Restoring happens on the server, not in the app:

```bash
docker compose stop

# Volume name: see `docker volume ls` (ends with hdpantry-data).
# Backup from the volume: /data/backups/<file>
# Downloaded backup in the current folder: /in/<file>
docker run --rm -v <volume name>:/data -v "$PWD":/in alpine sh -c '
  cp /data/backups/hdpantry-2026-09-27_030000.db /data/hdpantry.db &&
  rm -f /data/hdpantry.db-wal /data/hdpantry.db-shm &&
  chown 1000:1000 /data/hdpantry.db'

docker compose start
```

What the three lines do:

1. put the backup in place of the database,
2. remove the leftover helper files of the old database,
3. give the file to the user the app runs as.

Afterwards everything is as it was when the backup was made – including username and password of that time.
