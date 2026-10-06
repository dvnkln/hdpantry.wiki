What stays on your server and how your data is stored.

## In short

- Everything lives in one database file on **your** server. hdpantry has no cloud, no accounts at a third party, no statistics and no tracking.
- hdpantry makes **no connections to the outside** – unless you set up [notifications](#notifications). Then messages go to the targets you added, and nowhere else.
  - To your own devices they travel through the push service of your browser's maker, which cannot read them.
  - If you add Pushover, ntfy or a webhook as a target, that service receives them in readable form.
- Should a future version be able to contact another service, it will be listed on this page: which address, what for and what is sent.

## Who the server talks to

By default: nobody.

- There is no update check.
- Nothing is looked up or reported anywhere.
- No keys of other services are needed.

**Notifications** are the one exception, and only for targets you added yourself under **Settings → Notifications**. The next section lists every address and what is sent there.

## Notifications

Off by default. If you switch them on, hdpantry reminds you before something expires. Where the messages go is up to you – see [[Notifications]].

- A reminder contains the name of the content, when it expires and where it is stored.
- Nothing is sent while there is no target or reminders are off.
- Removing a target ends it. If you never add a target, none of the services below is ever contacted.

Who can read the content of a message depends on the target:

| Target | Where the message goes | Who can read the content |
| --- | --- | --- |
| [Your own devices](#your-own-devices) | The push service of your browser's maker | Only your server and your device |
| [Pushover](#pushover) | `api.pushover.net` | Pushover |
| [ntfy](#ntfy), public service ntfy.sh | `ntfy.sh` | ntfy.sh, and anyone who knows the name of your topic. According to ntfy, messages are also published to Google's notification service |
| [ntfy](#ntfy), a server of your own | The server you entered | That server – and anyone who can reach it and knows the topic, unless it is protected |
| [Webhook](#webhook) | The address you entered | Whoever runs that address |

> **How to read the sections below**
>
> - _What hdpantry sends_ is what the app does – you can check it in the source code.
> - _What the service states_ are the service's own words, read on 6 October 2026. hdpantry cannot check them; the linked pages have the current wording.
> - _From our own test_ is what was tried with hdpantry itself.

### Your own devices

Push messages straight from the app, without any extra app or account.

**How it works**

1. Your browser registers with the push service of its maker and gives hdpantry an address there.
2. To remind you, your server sends the message to that address.
3. The push service passes it on to your device.

| Browser | Push service |
| --- | --- |
| Chrome and most Android browsers | Google, `fcm.googleapis.com` |
| Firefox | Mozilla, `updates.push.services.mozilla.com` |
| Safari, installed apps on iPhone and iPad | Apple, `web.push.apple.com` |
| Edge on Windows | Microsoft, `*.notify.windows.com` |

hdpantry only accepts addresses at these services. The list is fixed in the app.

**What the push service cannot see**

- The content. It is encrypted with keys that only your browser has. The standard for this ([RFC 8291](https://www.rfc-editor.org/rfc/rfc8291.html)) is built so that the push service can pass a message on but can neither read nor change it.

**What the push service does learn**

- That your server sent a message to that device, when, and how large it was. In the words of the standard: “The timing and length of communication cannot be hidden from the push service.”
- That the message is to be delivered right away, and that it may be dropped if the device cannot be reached for a day.
- The public key of your installation – the same for all your devices.
- A contact address. For every installation this is the project page `https://github.com/dvnkln/hdpantry`, not the address of your server.

**The picture**

- The small picture of a notification is part of the app. Your device loads it from **your** hdpantry, not from the push service.

**From our own test**

- A test message and reminders arrived on an Android phone and on a computer.

**Stored in hdpantry**

- Your devices, with their name, their address at the push service and the two keys that encrypt messages for them, in the database.
- Removing a device in the settings, or switching notifications off in the browser, ends it. A device the push service no longer knows is removed automatically.

### Pushover

Address: `api.pushover.net`

**What hdpantry sends**

- Title, text and a link to your hdpantry (the link contains the address of your hdpantry)
- Your application token and your user key – also once when you save the target, to check them
- The names of your devices, if you limited the target to some of them

hdpantry sends no pictures. Nothing of it is encrypted beyond the HTTPS connection: that protects it on the way, not from Pushover. **Pushover can read all of it.**

**What Pushover states**

- “Messages on our servers are stored in plain-text but are only stored long enough to send them out to your devices”.
- Messages that were delivered but not acknowledged by a device are deleted from its servers after 21 days.
- For its iPhone and Android apps, Pushover encrypts a message with a key of the device before sending it through Apple's and Google's notification servers.

Sources: [Are messages/notifications encrypted?](https://support.pushover.net/i46-are-messages-notifications-encrypted) · [Notification storage and delivery](https://support.pushover.net/i39-notification-storage-and-delivery)

**From our own test**

- A test message arrived in the Pushover app on a phone.

**Not used by hdpantry**

- Pushover offers [end-to-end encryption](https://pushover.net/api#e2ee) with a key of your own. According to Pushover it covers title, text and link and hides them from Pushover's servers as well. hdpantry does not support it.

**Stored in hdpantry**

- Token, user key, your choice of devices and the device names Pushover reported, in the database.
- Token and user key are never shown again in the app.

### ntfy

Address: `ntfy.sh`, or the server you entered

**What hdpantry sends**

- Title and text, to the topic you entered
- A link to your hdpantry and the address of the icon (both contain the address of your hdpantry, unless you entered another icon address)
- Your access token, if you entered one

Nothing of it is encrypted beyond the connection – and the connection only if the server address starts with `https://`. That protects it on the way, not from the server. **The server can read all of it.**

The icon itself is not sent. The ntfy app loads it from the address in the message: your hdpantry, or the icon address you entered.

**What ntfy states about the public service ntfy.sh**

- Messages are kept on its servers for 12 hours.
- “The logs do contain topic names and IP addresses”, used for nothing “other than troubleshooting and rate limiting”.
- In the words of the documentation, “all messages are also published to Firebase Cloud Messaging (FCM)” – Google's service that delivers notifications to the Android app from the Play Store and to the iPhone app. In the words of the privacy policy: “Message metadata and content may be transmitted through Google's FCM infrastructure”.
- “Everyone can read and write to any topic.” Whoever knows or guesses the name of your topic can read your messages and send you some.

Sources: [Privacy policy](https://docs.ntfy.sh/privacy/) · [Will you know what topics exist?](https://docs.ntfy.sh/faq/#will-you-know-what-topics-exist-can-you-spy-on-me) · [Is Firebase used?](https://docs.ntfy.sh/faq/#is-firebase-used) · [Access control](https://docs.ntfy.sh/config/#access-control)

**From our own test**

- Against an ntfy server of our own: title, text, link and icon address arrived as described.
- A topic without access rules could be read there without logging in.
- **Not tried:** the public service ntfy.sh, an access token on a protected topic, and how the notification looks in the ntfy app on a phone.

**With an ntfy server of your own**

What is kept, who may use a topic and whether anything is passed on is then your configuration. According to the ntfy documentation:

- Firebase is optional and only works with an Android app you build yourself.
- Topics are open to everyone who can reach the server, unless you set up access control.
- If you set `upstream-base-url` for instant notifications on iPhones, your server sends ntfy.sh, for every message, the ID of the message and a checksum of the topic address – not the content.

Sources: [Firebase](https://docs.ntfy.sh/config/#firebase-fcm) · [Access control](https://docs.ntfy.sh/config/#access-control) · [iOS instant notifications](https://docs.ntfy.sh/config/#ios-instant-notifications)

**Stored in hdpantry**

- Server, topic, icon address and the access token, in the database.
- The access token is never shown again in the app.

### Webhook

Address: the one you entered

**What hdpantry sends**

- Exactly the content you wrote, with the placeholders filled in
- The header, if you set one

It goes to that address and nowhere else; redirects are not followed. Whether it is encrypted on the way depends on the address (`https://` or `http://`).

**What happens to it there**

- What the receiving service does with the message, and whether it passes it on, is up to that service.
- Apprise, for example, forwards the message to every service you configured there. Each of them then receives it.
- The services you can reach through Apprise or Gotify were not looked at for this page.

**Stored in hdpantry**

- Address, content and header, in the database.
- The header is never shown again in the app.

## What your browser loads

Nothing from other servers.

- Pages, scripts, styles and icons come from your own hdpantry.
- The text uses the fonts already on your device; the one font of the hdpantry lettering is part of the app.
- The library that reads QR codes is part of the app as well.

**Links**

- The page **Settings → About** and a few hints in the settings contain links to this documentation and to the project on GitHub.
- They are ordinary links: nothing is fetched from there unless you tap one.

**Locked down**

- hdpantry also tells the browser to refuse anything from elsewhere – scripts, images, fonts, connections – so this cannot change by accident.
- Other websites cannot embed hdpantry in a frame.
- Of the sensors of your device only the camera may be used, and only by hdpantry itself.

**Kept by the browser**

- So that hdpantry starts faster and can be installed as an app, your browser keeps a copy of its scripts, styles and symbols.
- Pages and your stock are never kept there – they always come from your server.

## What is stored

In the Docker volume, in the database file `/data/hdpantry.db` – and, if you switch them on, in copies of it under `/data/backups` (see [[Backups and restore]]):

| What | Details |
| --- | --- |
| **Account** | Your username and your password – the password only as a salted hash (scrypt), never readable. |
| **Settings** | Language, colour scheme, style of the symbols, vibration when scanning, when something counts as “expires soon”, what you want to be reminded of and when, the backup schedule, and – if you use them – the addresses or the key of your reverse proxy. |
| **Containers** | The code on each one exactly as it was scanned (or as you typed it) and its size if the code names one. |
| **Contents** | Name, kind of food and symbol, optional note and amount, where it is stored, best before, fill level. |
| **History** | What was in a container before, so it can show its history. |
| **Corrections** | The kind of food and symbol you chose for a name, so it is suggested that way next time. |
| **Notification targets** | For a device its address at the push service and the two keys that encrypt messages for it. For Pushover, ntfy and webhooks what you entered, including keys and tokens. |
| **Logins** | One entry for every browser you are logged in with (see [Login](#login)). |

Good to know:

- Marking something as eaten keeps it in the history. Deleting a container in the settings removes it for good.
- Keys and tokens of notification targets are never shown again in the app, but they are in the database and its backups.

**Codes are read on your device**

- The camera picture and photos of codes never leave your browser. Only the text of a code is sent to your hdpantry.
- If a code contains a web address, hdpantry stores and shows it as text and never opens it.

## Login

**Two cookies**

| Cookie | What it is for |
| --- | --- |
| `hdpantry_theme` | Only remembers the colour scheme (`system`, `dark` or `light`), so the login page looks the same as the rest. |
| `hdpantry_session` | Keeps you logged in. It holds a random token and nothing else; scripts cannot read it. |

- The database only stores a fingerprint of the token, computed with your `SECRET`, so a copy of the database is not enough to log in.
- You stay logged in for 30 days after your last visit. Logging out ends it right away.
- Apart from these cookies and the app's own files mentioned above, hdpantry stores nothing in your browser.

**Wrong passwords**

- After 5 wrong passwords – at the login or when changing username or password in the settings – the address they came from is blocked for 1 minute, then for 5, then for 15 minutes each time.
- Each wrong password writes one line with that address to the container log (`docker logs`) – never the password or the username that was typed.

**Forms from other websites** are refused: hdpantry only accepts what comes from the addresses listed in `ORIGIN`.

## What you should do

- **Use HTTPS** – without it your password and the cookie travel unencrypted through your network. See [[HTTPS]].
- **Keep `SECRET` secret** and do not change it without need: changing it logs out all devices.
- **Keep a backup** if the data matters to you: switch on the automatic backups (see [[Backups and restore]]) or download an export from time to time (see [[Export and import]]).
