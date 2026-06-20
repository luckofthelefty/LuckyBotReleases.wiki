# Goals and Charity

LuckyBot includes progress bar overlays for follower, subscriber, and bits goals, plus a live Twitch charity campaign bar. They track natively from your Twitch login, with no Streamer.bot setup.

---

## Goal overlays

Three goal templates are available:

- **Follower Goal** - progress toward a follower target
- **Sub Goal** - progress toward a subscriber target
- **Bits Goal** - progress toward a bits target

Each can be set to track:

- **Persistent** - counts up and stays
- **Daily** - resets each stream
- **Monthly** - resets each month

To add one, go to **Overlays**, click **New Overlay**, and pick the goal template. Set your target and styling in the overlay's fields, then add its URL to OBS as a Browser Source.

---

## Charity goal

The **Charity Goal** overlay shows a live progress bar for your active Twitch charity campaign, raised against the goal. It auto-hides when no campaign is running, so you can leave it in your scene year round.

Add it the same way as a goal overlay. It reads your active campaign directly from Twitch, so there is nothing to configure beyond styling.
