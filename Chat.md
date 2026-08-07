# Chat

The Chat page is a full Twitch chat client built into LuckyBot. You can read and send chat, moderate, follow several channels at once, and pop chat out into its own window or an OBS dock. It works with just your Twitch login. Streamer.bot is only needed for a few extras noted below.

---

## Reading chat

Open **Chat** in the sidebar. Your own channel loads by default. Messages arrive directly from Twitch, so no other software is required.

Each message shows the chatter name in their color, their badges, and the message with emotes rendered. Cheers, subs, raids, follows, announcements, channel point redemptions, watch streaks, and Power-Ups appear inline as event cards.

---

## Sending chat

Type in the box at the bottom and press Enter. Messages send as you, directly through Twitch.

To send from a separate bot account instead, connect Streamer.bot and turn on the bot-account option in **Settings > Sending** inside the Chat page.

You can reply to a specific message by hovering it and choosing reply.

---

## Multiple channels

You can moderate other channels alongside your own.

- Click **Add** and pick a channel you moderate to open it in a new tab.
- Drag tabs to reorder them.
- **Show my channel tab** in **Settings > Display** hides your own tab if you only want to watch other channels (also useful while moderating others).
- Open any channel in its own window from **Settings > Popouts & Overlays**.

Your own channel reads and sends through Twitch directly. Moderated channels read over Twitch chat and support the same moderation actions. Messages from a shared chat session or a raid can be dimmed with **Dim shared chat and raid messages**, so your own channel's messages stand out.

---

## Moderation

Hover over a message for quick actions: reply, delete, time out, ban, shout out, and pin.

A moderation strip above the compose box controls the room: slow mode, followers-only, subscribers-only, emote-only, unique chat, and shield mode.

When a message is deleted or a user is banned or timed out, by you or anyone else, the chat reflects it. In **Settings > Moderation** you can choose whether removed messages are struck through and muted, or removed from the feed entirely.

---

## Event cards, filters, and colors

Stream events show inline as cards: subs, resubs, gift subs, gift bombs, raids, follows, cheers, announcements, channel point redemptions (including Highlight My Message), watch streaks, and Power-Ups.

In **Settings > Events** you can show or hide each category and set its card color. **Expand each recipient** shows every "gifted a sub to..." line individually, like native Twitch chat, instead of collapsing a gift bomb into one "gifted N subs" line. These settings can be applied to all channels or to a specific channel using the channel selector at the top of that tab.

---

## Highlights

You can call out certain messages with a background color, each with its own color picker in **Settings > Display**:

- First chat of the stream
- First-time chatters
- Messages directed at you (mentions)

---

## Display options

In **Settings > Display**:

- **Show all badges** - off keeps Mod, VIP, and Sub badges and hides cosmetic ones (game badges, Prime, Turbo); on shows every badge
- **Show pronouns**
- **Show timestamps** - a clock (`hh:mm`) or relative (`1m ago`) format, and 12-hour or 24-hour for the clock format
- **Show English translation** - pick a target language from a curated list of around 30 (French, German, Spanish, Portuguese, Italian, Japanese, Korean, Mandarin, and more)
- **Extension messages** from chat extensions
- **Emote extensions** - separate toggles for BetterTTV, FrankerFaceZ, and 7TV
- **Trusted links** - domains you have chosen to trust open without a warning prompt next time; remove one to require the prompt again
- **Chat text size** (dock and popout only) - Small, Default, Large, Extra large, or Huge
- GIFs and direct image links unfurl inline in the dock and popout chat

---

## Clear chat on a new stream

By default the chat clears when a new stream starts, the same as Twitch. To keep the log between streams, turn off **Clear chat when a new stream starts** in **Settings > Display**.

---

## Popouts and the OBS dock

- **Popout window** - open chat, or a single channel, in its own window from **Settings > Popouts & Overlays**. **Keep this window on top** pins a popout above other apps.
- **OBS dock** - copy a dock URL and add it in OBS under **View > Docks > Custom Browser Docks** to keep chat visible while you stream. The URL carries a token so OBS can load it without logging in.

---

## Settings tabs

The Chat settings dialog has these tabs:

- **Display** - badges, pronouns, timestamps, translation, highlights, emote extensions, trusted links, text size, clear-on-stream
- **Events** - which event cards show, and their colors, per channel
- **Moderation** - how deleted and banned messages appear
- **Sending** - send as yourself or as a bot account
- **Popouts & Overlays** - open chat or a single channel in its own window, the OBS chat dock, and the OBS chat overlay builder
