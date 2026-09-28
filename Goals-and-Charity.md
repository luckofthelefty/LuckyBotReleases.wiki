# Goals and Charity

LuckyBot includes live goal widgets for followers, subscribers, and bits, plus a live Twitch charity campaign bar. They track natively from your Twitch login, with no Streamer.bot setup.

---

## Goal widgets

The **Widget** tab of the New Overlay browser has ready-made, fully styled goals:

- **Follower Goal**: total followers toward a target
- **Sub Tracker (Current Total)**: active subscriber count toward a goal
- **Daily Sub Goal**: subs this stream, resets when you go live
- **Bits Tracker (Monthly Total)** and **Daily Bits Goal**
- **Goal Stack (Subs + Bits)**: three stacked goal lines in one overlay

Pick one, name it, copy the URL into OBS as a Browser Source, and it works. Open it in the editor to restyle anything, or build your own goal from any metric and period with **Advanced Widget Setup**. Targets and current counts can be edited on the [Stats](Stats) page. See [Widgets](Widgets) for the full picture.

For a goal that also adds time or points to a subathon, see [Thons](Thons).

---

## Charity goal

The **Charity Goal** overlay (Starter tab) shows a live progress bar for your active Twitch charity campaign, raised against the goal. It auto-hides when no campaign is running, so you can leave it in your scene year round.

It reads your active campaign directly from Twitch, so there is nothing to configure beyond styling: a label override, an option to use the charity's own logo or a fallback icon, whether to show the percent raised, whether to hide the widget when no campaign is active, and the usual appearance fields (colors, font, width, bar height, corner radius).
