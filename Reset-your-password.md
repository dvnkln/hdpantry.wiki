Still know your password? Change it in the app under **Settings → Account**.

Forgot your password – or your username? Run this on the server hdpantry is running on:

```bash
docker exec hdpantry node reset-password.js
```

It sets a new temporary password, logs out all devices and shows you what to log in with:

```text
Password reset – all devices were logged out.

  Username:           yourname
  Temporary password: FhFWyIVsrat1zKh8
```

The app does not need a restart.

## Good to know

- `hdpantry` in the command is the container name from the `docker-compose.yml` in [[Installation]]. Built from source as in [[Development]], it is `hdpantry-test`.
- The command needs access to the server, so nobody can reset your password from the web.
- No shell on the server, only a web interface like Portainer? Open the container's console there and run `node reset-password.js`.
- The temporary password is meant for one login: afterwards choose your own under **Settings → Account**. That also logs out every other device.
