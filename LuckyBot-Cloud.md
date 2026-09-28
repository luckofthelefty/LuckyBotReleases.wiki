# LuckyBot Cloud

LuckyBot Cloud is an optional online service that does two things: it receives events for you from services that only speak webhooks, and it powers the mobile companion for watching your stream from your phone.

It is optional. Everything on your own machine works without it.

---

## Connecting

Get a connection token at [cloud.luckybot.app](https://cloud.luckybot.app), then connect under [Settings](Settings) > Connections > LuckyBot Cloud. Use the same Twitch account in LuckyBot and on the cloud site, or the token is rejected. The cloud needs a subscription.

---

## Cloud events

With Cloud connected, LuckyBot receives Ko-fi, Streamlabs, StreamElements, Fourthwall, and custom WebSocket feeds through the cloud, with no local event software running. Each service gets a webhook URL on the cloud dashboard's Platforms tab; paste it into that service and events start flowing.

Cloud events show up alongside your native Twitch events, and reach overlays, the activity feed, chatbot event triggers, thons, and the tips goal. When Streamer.bot delivers the same event, the cloud copy is dropped. See [Event Sources](Event-Sources).

---

## Mobile companion

The mobile companion opens in your phone's browser and talks to your desktop through LuckyBot Cloud. From it you can watch your chat and event feed, and control your overlays, from anywhere.

---

## The Deck

Separately from the cloud, each overlay has a local Deck: a small always-on-top window on your own PC with one button per alert and pause, skip, and clear for the overlay's queue. This needs no cloud connection and is handy on a second monitor. See [Alerts and Variants](Alerts-and-Variants#the-deck).
