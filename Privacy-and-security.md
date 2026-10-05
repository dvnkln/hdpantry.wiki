What stays on your server and how your data is stored.

## In short

- Everything lives in one database file on **your** server. hdpantry has no cloud, no accounts at a third party, no statistics and no tracking.
- hdpantry makes **no connections to the outside** – with one exception that is off until you switch it on: push notifications (see below).
- Should a future version be able to contact another service, it will be listed on this page: which address, what for and what is sent.

## Who the server talks to

By default: nobody. There is no update check, nothing is looked up or reported anywhere, and no keys of other services are needed.

**Push notifications** are the one exception, and only once you switch them on for a device under **Settings → Notifications**:

- A push message cannot go from your server to your phone directly. Every browser has a push service of its maker that wakes the device: Google (Chrome, most Android browsers), Mozilla (Firefox), Apple (Safari, installed apps on iPhone and iPad) or Microsoft (Edge on Windows). hdpantry sends its messages there and nowhere else – the list is fixed in the app.
- The message is **encrypted for your device**. The push service sees that your server sent something to that device and when, not what it says.
- Nothing is sent while no device is switched on. Removing a device under Settings → Notifications ends it.
- A reminder contains the name of the content, when it expires and where it is stored – readable only on your device. More in [[Notifications]].

## What your browser loads

Nothing from other servers. Pages, scripts, styles and icons come from your own hdpantry; the text uses the fonts already on your device, and the one font of the hdpantry lettering is part of the app. The library that reads QR codes is part of the app as well.

The page **Settings → About** and a few hints in the settings contain links to this documentation and to the project on GitHub. They are ordinary links: nothing is fetched from there unless you tap one.

hdpantry also tells the browser to refuse anything from elsewhere – scripts, images, fonts, connections – so this cannot change by accident. Other websites cannot embed hdpantry in a frame, and of the sensors of your device only the camera may be used, and only by hdpantry itself.

So that hdpantry starts faster and can be installed as an app, your browser keeps a copy of its scripts, styles and symbols. Pages and your stock are never kept there – they always come from your server.

## What is stored

In the Docker volume, in the database file `/data/hdpantry.db` (and, if you switch them on, in copies of it under `/data/backups`, see [[Backups and restore]]):

- your username and your password – the password only as a salted hash (scrypt), never readable,
- your settings: language, colour scheme, style of the symbols, vibration when scanning, when something counts as “expires soon”, what you want to be reminded of and when, the backup schedule, and – if you use them – the addresses or the key of your reverse proxy,
- your containers: the code on each one exactly as it was scanned (or as you typed it) and its size if the code names one,
- what is in them: name, kind of food and symbol, optional note and amount, where it is stored, best before, fill level – and what was in them before, so a container can show its history. Marking something as eaten keeps it in that history; deleting a container in the settings removes it for good,
- what you corrected: the kind of food and symbol you chose for a name, so it is suggested that way next time,
- for every device with notifications switched on: its address at the push service and the two keys that encrypt messages for it,
- one entry for every browser you are logged in with (see below).

Codes are read on your device: the camera picture and photos of codes never leave your browser, only the text of a code is sent to your hdpantry. If a code contains a web address, hdpantry stores and shows it as text and never opens it.

## Login

- **Two cookies.** `hdpantry_theme` only remembers the colour scheme (`system`, `dark` or `light`) so the login page looks the same as the rest. `hdpantry_session` keeps you logged in. It holds a random token and nothing else; scripts cannot read it. The database only stores a fingerprint of the token, computed with your `SECRET`, so a copy of the database is not enough to log in.
- You stay logged in for 30 days after your last visit. Logging out ends it right away.
- Apart from these cookies and the app's own files mentioned above, hdpantry stores nothing in your browser.
- **Wrong passwords:** after 5 wrong passwords – at the login or when changing username or password in the settings – the address they came from is blocked for 1 minute, then for 5, then for 15 minutes each time. Each wrong password writes one line with that address to the container log (`docker logs`) – never the password or the username that was typed.
- **Forms from other websites** are refused: hdpantry only accepts what comes from the addresses listed in `ORIGIN`.

## What you should do

- **Use HTTPS** – without it your password and the cookie travel unencrypted through your network. See [[HTTPS]].
- **Keep `SECRET` secret** and do not change it without need: changing it logs out all devices.
- **Keep a backup** if the data matters to you: switch on the automatic backups (see [[Backups and restore]]) or download an export from time to time (see [[Export and import]]).
