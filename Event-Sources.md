# Event Sources

LuckyBot reacts to events on your stream, such as follows, subs, raids, cheers, and channel point redemptions. Those events can come from several sources. You can use one or several at the same time.

---

## Twitch (built in)

This is the default and needs nothing beyond your Twitch login. Every Twitch event and action works through your login alone. Streamer.bot is never required for Twitch. When you log in, LuckyBot connects directly to Twitch and receives:

- Follows, subscriptions, resubs, gift subs, and gift bombs
- Cheers and Power-Ups (gigantify an emote, message effect, celebration)
- Raids
- Channel point redemptions
- Watch streaks and mod anniversaries
- Hype trains (with the top cheerer, the top gifter, and the channels riding a shared train), polls, predictions, and charity campaigns
- Sub upgrades (a gifted sub continued, Prime to paid), which play your Sub alert when you have no alert of their own. A pay it forward arrives as a notice and as the gift itself: the gift plays your gift sub alert once, and the notice plays only an alert made for pay it forward
- The goals you set on Twitch (follower, subscriber, and Bits goals): when one begins, moves, ends, and the moment it is reached. See [Goals and Charity](Goals-and-Charity)
- Stream online and offline, and channel info updates
- Chat messages and chat notifications

Because this comes straight from Twitch, your alerts, chat, and event feed work with no other software running.

A few permissions are requested at login so the app can read these events and act for you (chat, moderation, polls, predictions, channel points, clips, and more). If a new feature later needs a permission you have not granted, sign out and back in to update it.

---

## Other direct connections

Three more services connect directly from [Settings](Settings) with no relay in between:

- **TikTok LIVE**: chat, gifts, follows, subscribes, likes, and shares from a TikTok LIVE stream, through the free TikFinity Desktop app.
- **StreamElements**: tips and other StreamElements events, with the Live events switch under Settings > Connections > StreamElements. It is off until you turn it on, and uses the same StreamElements sign-in the importer does.
- **TreatStream**: treats arrive complete, straight from your TreatStream account. While this connection is up, a treat that Streamer.bot also relays is ignored, so it counts once.

---

## Streamer.bot (optional)

[Streamer.bot](https://streamer.bot) is a separate local app some streamers already run. It is optional. Every Twitch feature works without it. Add it only if you want one of these:

- YouTube events: Super Chats, Super Stickers, memberships, membership gifts, and YouTube Gifts (Jewels)
- Kick events
- Non-Twitch sources such as tips routed through Streamer.bot
- Using Streamer.bot as your event source if you already run it

To enable it, open Streamer.bot and go to **Servers/Clients > WebSocket Server** and make sure it is running. Then set the address in LuckyBot under [Settings](Settings) > Connections if it differs from the default.

When both Twitch and Streamer.bot deliver the same event, LuckyBot fires it once. Twitch's own feed wins, Streamer.bot is the fallback, so there are no duplicate alerts or cards. A gift bomb from both shows as one row in the activity feed. Existing Streamer.bot setups keep working exactly as before.

### YouTube amounts

YouTube events carry their real value, so thon rules and chatbot trigger amount ranges work on them:

- Super Chats and Super Stickers count their dollar value.
- Membership gifts count the number of gifts.
- YouTube Gifts count their Jewels, and show in chat and the activity feed. They can set off alerts, chatbot commands, and thon rules.

On Twitch, shared chat raids and resubs count viewers and months, and a Hype Train level-up counts the level reached.

---

## LuckyBot Cloud (optional)

[LuckyBot Cloud](LuckyBot-Cloud) relays services that only speak webhooks or cloud sockets: Ko-fi, Streamlabs, StreamElements, Fourthwall, and custom WebSocket feeds. The relay comes with a subscription; a free account covers share links and chat and the activity feed in a browser. Connect it under [Settings](Settings) > Connections using a connection token.

Cloud-relayed events reach overlays, the activity feed, chatbot event triggers, thons, and the tips goal.

---

## Choosing what triggers an alert

When you pick the event type for an alert, a variant, a reaction, or a chatbot event trigger, the event picker has three tabs:

- **Twitch**: events from your Twitch login, plus TikTok LIVE, StreamElements, and TreatStream when connected
- **Streamer.bot**: events from a connected Streamer.bot
- **Cloud**: events from LuckyBot Cloud

The underlying event names are shared, so an existing Streamer.bot alert simply shows up under its source. Nothing is migrated or changed when you switch tabs.

See [Alerts and Variants](Alerts-and-Variants) for how to use these in alerts and conditions.
