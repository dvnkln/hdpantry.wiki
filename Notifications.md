hdpantry can remind you on your phone or computer before something expires – as push notifications, without any extra app. This is **off until you switch it on**.

## Switching it on

1. Open hdpantry over **HTTPS** (see [[HTTPS]]) on the device that should get the messages.
2. Go to **Settings → Notifications** and press **Switch on for this device**. Your browser asks whether hdpantry may send notifications – allow it.
3. Under **Reminders**, choose how you want to be told (see below).
4. Press **Send test** to check that a message arrives.

Every device is switched on by itself. Under **Your devices** you see all of them, can give them a name and remove them.

| Device | What it needs |
| --- | --- |
| Android (Chrome, Edge, Firefox) | Works in the browser. Installed as an app, the messages show “hdpantry” as the sender instead of the browser. |
| iPhone, iPad | Only in the **installed app**: _Share → Add to Home Screen_, then open hdpantry from the home screen and switch it on there. |
| Computer (Chrome, Edge, Firefox) | Works in the browser; the browser has to be running. |

## What you are reminded of

- **Expires soon** – on the day something reaches your “expires soon” threshold (Settings → General, 3 days by default).
- **Expires today** – on its best-before date.
- **Has expired** – once, on the day after.

Each of the three can be switched on and off. You also choose:

- **One by one or together:** a message per content (tapping it opens that container), or one summary a day (tapping it opens your stock).
- **From when:** the hour of the day from which the messages of that day are sent. The time follows the `TZ` setting in `.env`.

Good to know:

- Something that is already close to its date when you record it – soup that keeps for two days, say – does not report “expires soon” right away. Its date itself is still announced.
- Nothing is announced twice. If you change the best-before date of a content, it is announced again for the new date.
- If the server was off, reminders of the last two days are caught up.
- The dates are estimates – a reminder is a nudge to look, not a verdict. See [[Shelf life guide values]].

## Trouble?

- **“Needs HTTPS”:** push messages only work over an `https://` address.
- **“Blocked in the browser”:** you declined notifications for this site once. Allow them in the site settings of your browser and reload the page.
- **“Not possible here”:** this browser cannot receive push messages – on iPhone and iPad, use the installed app.
- **The test says a device is no longer there:** the browser dropped its registration (site data cleared, app removed). hdpantry takes it out of the list; switch it on again on that device.
- **Nothing arrives although the test worked:** check the battery and notification settings of your phone for the browser or the installed app.

## What leaves your server

Push messages cannot reach a device directly; they travel through the push service of your browser's maker, encrypted for your device. This is the only connection hdpantry makes to the outside, and only for devices you switch on. Details: [[Privacy and security]].
