# LuckyBot Cloud

LuckyBot Cloud is an optional online service at [cloud.luckybot.app](https://cloud.luckybot.app). It installs overlays people share with you, puts your chat and activity feed in any browser, relays events from services that only speak webhooks, and lets you control your stream from your phone.

It is optional. Everything on your own machine works without it.

---

## Free and paid accounts

Every account starts free. A Ko-fi subscription makes it paid.

**Free account**

- Install overlays shared with a link.
- Chat, moderation, stream actions, and your activity feed in the cloud's own pages, from any browser or phone.
- Live captions in the browser at cloud.luckybot.app/captions, with a caption overlay link for OBS.

**Subscription**

- The LuckyBot app's live connection: Ko-fi, Fourthwall, Streamlabs, StreamElements, and custom WebSocket events relayed to the app without Streamer.bot.
- The remote Deck: fire alerts and control queues from your phone.
- Remote OBS control.
- Sharing your own overlays with a link.
- Inviting guests to your captions on the app's Captions page.

---

## Connecting

Get a connection token at cloud.luckybot.app, then connect under [Settings](Settings) > Connections > LuckyBot Cloud. Use the same Twitch account in LuckyBot and on the cloud site, or the token is rejected.

A free account connects too. Settings says "Linked to a free account. You can install overlays shared with a link." That is a normal state: the app keeps the token for share links, and checks again every 30 minutes, so a new subscription takes effect without restarting. **Check again** asks right away.

---

## Cloud events

With a subscription, LuckyBot receives Ko-fi, Streamlabs, StreamElements, Fourthwall, and custom WebSocket feeds through the cloud, with no local event software running. Each service gets a webhook URL on the cloud dashboard's Platforms tab; paste it into that service and events start flowing.

Cloud events show up alongside your native Twitch events, and reach overlays, the activity feed, chatbot event triggers, thons, and the tips goal. When Streamer.bot delivers the same event, the cloud copy is dropped. See [Event Sources](Event-Sources).

---

## Share links

A subscriber can share any overlay from the Overlays page: LuckyBot uploads it with its images, sounds, and video and gives back a link like `https://cloud.luckybot.app/share/...`. Anyone with the link and a cloud account (free is enough) can install it. Installing asks before it downloads anything, and the overlay then goes through the normal import review. Keys and tokens saved in an overlay's settings are left out of what is uploaded. See [Overlays](Overlays).

---

## Mobile pages

The cloud's pages open in your phone's browser. Chat and the activity feed work on a free account. The Deck (alert controls) and remote OBS come with a subscription and reach your desktop app through its cloud connection.

Pages that LuckyBot shows inside OBS (docks, decks, popouts, and the chat browser source) do not open their own cloud connection. Only the main dashboard window does.

---

## The local Deck

Separately from the cloud, each overlay has a local Deck: a small always-on-top window on your own PC with one button per alert and pause, skip, and clear for the overlay's queue. This needs no cloud connection and is handy on a second monitor. See [Alerts and Variants](Alerts-and-Variants#the-deck).

---

## Terms and privacy

Signing in to LuckyBot Cloud means agreeing to the [Terms of Service](https://luckybot.app/terms.html). The [Privacy Policy](https://luckybot.app/privacy.html) says what the cloud keeps, for how long, and how to have your account deleted.
