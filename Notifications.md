hdpantry can remind you before something expires – on your phone or computer, without any extra app, or through Pushover, ntfy or a webhook.

- Everything is set under **Settings → Notifications**.
- It is **off until you switch it on**.

## What and when

Under **Reminders** you choose how you want to be told:

| Notify me | What you get | Tapping opens |
| --- | --- | --- |
| **Off** | nothing, whatever targets you have | – |
| **One by one** | a message per content – several packs of a product with the same date as one | that container or product |
| **Together** | one summary a day | your stock |

**From** is the hour of the day from which the messages of that day are sent. The time follows the `TZ` setting in `.env`.

**What to remind of** – each of the three can be switched on and off:

| Occasion | When |
| --- | --- |
| **Expires soon** | **Once**, on the day something reaches your “expires soon” threshold (Settings → General, 3 days by default) – or **daily**, every morning from that day until its best-before date. The small toggle next to the name switches between the two. |
| **Expires today** | On its best-before date. |
| **Has expired** | Once, on the day after. |

Every choice is saved the moment you make it.

Good to know:

- Something that is already close to its date when you record it – soup that keeps for two days, say – does not report “expires soon” right away, but the next morning.
- With _daily_ and many contents, _together_ keeps it to one message a morning.
- Nothing is announced twice. If you change the best-before date of a content, it is announced again for the new date.
- If the server was off, reminders of the last two days are caught up (of the daily ones only today's).
- The dates are estimates – a reminder is a nudge to look, not a verdict. See [[Shelf life guide values]].

## Targets

_Targets_ is the list of where the messages go.

- Every target has a name and a switch. Switched off, it keeps all its settings.
- Tap a target to change it, to send a **test** to exactly this target, or to remove it.
- You can have several targets of a kind.

| Target | Needs | Tapping opens |
| --- | --- | --- |
| [This device](#this-device) | HTTPS | the container (or your stock) in hdpantry |
| [Pushover](#pushover) | a Pushover account and its app | the Pushover app |
| [ntfy](#ntfy) | the ntfy app | the container (or your stock) in hdpantry |
| [Webhook](#webhook) | a service that accepts such requests | depends on the service |

Who can read the messages differs a lot between the targets – see [Who sees what](#who-sees-what).

### This device

Push messages straight from hdpantry, without any other service.

- Needs **HTTPS** – see [[HTTPS]].
- **Android, computer:** works in the browser and in the installed app. Installed as an app, the messages are shown as coming from hdpantry instead of from the browser.
- **iPhone, iPad:** only in the installed app (iOS 16.4 or newer): add hdpantry to the home screen, open it from there and add the device.
- Add it on every device that should get messages.

If adding is not possible, the entry says why:

- the page was not opened over HTTPS,
- you declined notifications for this site once – allow them in the site settings of your browser and reload,
- or the browser cannot receive push messages.

### Pushover

Through your [Pushover](https://pushover.net) account – useful for devices that cannot get push messages from the app, or if you use Pushover anyway.

1. Log in at pushover.net. Your **user key** is at the top right of the page.
2. Create an application (_Create an Application/API Token_; name it e.g. “hdpantry”). Its **API token** is the _app token_ hdpantry asks for.
3. In hdpantry: _Add a target → Pushover_, enter both and save. hdpantry checks them at Pushover right away.

**Only to these devices** (optional)

- Left empty, the message goes to all devices of your Pushover account.
- Otherwise enter one device name, or several separated by commas.
- After saving, the names of your devices at Pushover are listed below the field. Tap one to add it, tap again to take it out.
- Careful with typing: a name Pushover does not know means _to all devices_ there.

**What the message looks like**

- It carries a link _Open in hdpantry_.
- Tapping the notification itself opens the Pushover app. That is how Pushover works and cannot be changed from outside.

### ntfy

Through [ntfy](https://ntfy.sh) – the public service ntfy.sh or an ntfy server of your own. The message carries the icon of hdpantry and a link to the container.

1. Install the ntfy app on your phone and subscribe to a **topic** there.
2. In hdpantry: _Add a target → ntfy_, enter the same topic and save. **Server** stays `https://ntfy.sh` unless you run your own.
3. Use _Test_.

> **Pick a long topic name nobody can guess**, e.g. `hdpantry-k3v9x2mq7p`. On ntfy.sh a topic is open to everyone who knows its name – to read and to write.

**Access token** (optional)

- For a protected topic on your own server or with an ntfy account (`tk_…`).
- It is stored but never shown again.

**Icon address** (optional)

- ntfy only passes on the _address_ of the icon; the phone loads it by itself.
- Left empty, it is the icon of your hdpantry – fine if your phone can reach hdpantry.
- If it cannot (hdpantry only in your home network), enter an address that is public, e.g. `https://raw.githubusercontent.com/dvnkln/hdpantry/main/static/icons/notify.png`.

**Good to know**

- Tapping the notification opens the container in hdpantry – which works wherever your phone can reach it.
- Tried against an ntfy server of our own: message, link and icon address arrive as described. A topic without access rules could be read there without logging in.
- **Not tried:** the public service ntfy.sh, the access token, and how the notification _looks_ in the ntfy app on a phone.

### Webhook

Sends every message as an HTTP `POST` to an address of your choice, with content you write yourself. That reaches Gotify, Home Assistant, Apprise and anything else that accepts such a request.

**Address**

- Where to send it (`http://` or `https://`).
- Redirects are not followed.

**Content** – what is sent. These placeholders are filled in:

| Placeholder | Becomes |
| --- | --- |
| `{{title}}` | the title of the message (the name of the content, or “Stock: 2 expire soon”) |
| `{{message}}` | the text, e.g. “expires in 3 days · Fridge” or the list of the day |
| `{{url}}` | the address of the container (or of your stock) in your hdpantry |
| `{{count}}` | how many contents the message is about |
| `{{test}}` | `true` for a test message, otherwise `false` |

- If the content is JSON, the values are escaped for you – a quote in a name cannot break it – and it is sent as `application/json`.
- Anything else is sent as plain text.
- `{{url}}` uses the first `https://` address of `ORIGIN` (otherwise the first address).

**Header** (optional)

- One extra line such as `Authorization: Bearer …` for services that want a key.
- It is stored but never shown again.

#### Templates

Both were tried against the real services with hdpantry.

**Gotify**

- Address: `https://gotify.example.com/message`
- Header: `X-Gotify-Key: <application token>`
- Content:

```json
{
  "title": "{{title}}",
  "message": "{{message}}",
  "priority": 5
}
```

**Apprise** – for everything hdpantry has no target of its own for: Telegram, Discord, Matrix, e-mail and [many more](https://github.com/caronc/apprise/wiki).

1. hdpantry does not contain Apprise. You need the [Apprise API](https://github.com/caronc/apprise-api) running as a container of its own.
2. Save your Apprise addresses there under a key, e.g. `hdpantry`.
3. In hdpantry – address: `http://apprise.example.com:8000/notify/hdpantry`, content:

```json
{
  "title": "{{title}}",
  "body": "{{message}}"
}
```

If you would rather keep nothing in Apprise, use the address `…/notify` and add a line `"urls": "<your Apprise address>"` to the content.

**Other services** work the same way: look up what their API expects and put the placeholders where title and text belong. Use _Test_ – it shows what the other side answered if it refuses.

## Who sees what

| Target | Who can read the content |
| --- | --- |
| This device | Only your server and your device. The push service of your browser's maker passes the message on but cannot read it |
| Pushover | Pushover. The HTTPS connection protects title, text and link on the way, not from Pushover |
| ntfy, public service ntfy.sh | ntfy.sh, and anyone who knows the name of your topic |
| ntfy, a server of your own | That server – and anyone who can reach it and knows the topic, unless it is protected |
| Webhook | Whoever runs the address you entered receives what you put into the content |

This is the short version. What exactly hdpantry sends and stores, and the links to the privacy information of each service: [Privacy and security → Notifications](Privacy-and-security#notifications).
