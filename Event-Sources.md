# Event Sources

LuckyBot reacts to events on your stream, such as follows, subs, raids, cheers, and channel point redemptions. Those events can come from three sources. You can use one or several at the same time.

---

## Twitch (built in)

This is the default and needs nothing beyond your Twitch login. Every Twitch event and action works through your login alone. Streamer.bot is never required for Twitch. When you log in, LuckyBot connects directly to Twitch and receives:

- Follows, subscriptions, resubs, gift subs, and gift bombs
- Cheers
- Raids
- Channel point redemptions
- Power-Ups (gigantify an emote, message effect, celebration)
- Watch streaks
- Hype train, polls, and predictions
- Stream online and offline, and channel info updates
- Chat messages and chat notifications

Because this comes straight from Twitch, your alerts, chat, and event feed work with no other software running.

A few permissions are requested at login so the app can read these events and act for you (chat, moderation, polls, predictions, channel points, clips, and more). If a new feature later needs a permission you have not granted, log out and back in to update it.

---

## Streamer.bot (optional)

[Streamer.bot](https://streamer.bot) is a separate local app some streamers already run. It is optional. Every Twitch feature works without it. Add it only if you want one of these:

- Sending chat from a separate bot account, rather than as yourself
- YouTube events
- Non-Twitch sources such as tips routed through Streamer.bot
- Using Streamer.bot as your event source if you already run it

To enable it, open Streamer.bot and go to **Servers/Clients > WebSocket Server** and make sure it is running. Then set the address in LuckyBot under [[Settings]] > Connections if it differs from the default.

If Streamer.bot is connected, LuckyBot uses it as the source for the events it provides and does not also fire the built-in Twitch copy, so there are no duplicate alerts or cards. Existing Streamer.bot setups keep working exactly as before.

---

## LuckyBot Cloud (optional)

LuckyBot Cloud receives Twitch, Ko-fi, Streamlabs, and StreamElements events through the cloud, with no local event software required. It also powers the mobile deck, which lets you control overlays and OBS from your phone.

Connect it under [[Settings]] > Connections using a connection token. A dedicated page covering Cloud and the mobile deck is being added.

---

## Choosing what triggers an alert

When you pick the event type for an alert or a variant, the event picker has three tabs:

- **Twitch** - events from your Twitch login
- **Streamer.bot** - events from a connected Streamer.bot
- **Cloud** - events from LuckyBot Cloud

The underlying event names are shared, so an existing Streamer.bot alert simply shows up under its source. Nothing is migrated or changed when you switch tabs.

See [[Alerts-and-Variants|Alerts and Variants]] for how to use these in alerts and conditions.
