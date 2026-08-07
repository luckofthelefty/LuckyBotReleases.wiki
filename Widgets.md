# Widgets

A widget is an always-on overlay that stays visible and updates in response to events, rather than playing once like an alert. Use widgets for things that live on screen the whole stream.

---

## Creating a widget

Go to **Overlays**, click **New Overlay**, and choose the **Widget** type. Then pick a template or start blank.

Built-in templates include:

- **Blank** - an empty widget to build your own from scratch.
- **Spotify Now Playing** - album art, track, and progress bar. See [[Spotify]].
- **Twitch Predictions** - a live prediction card with vote bars, timer, lock, and winner reveal.
- **Twitch Polls** - a live poll card with real-time vote bars, a countdown timer, and a winner reveal.
- **Weather** - current temperature and condition with an animated backdrop, with an option for US severe-weather alerts.
- **Closed Captions** (experimental) - live on-screen captions of your speech. See [[Captions]].
- **Sound Alerts** - an invisible overlay that plays sounds triggered by chat bot Play sound steps. See [[Commands]].
- **Up Next (Queue)** - an on-stream list for a chat bot viewer queue, showing who is up now, next in line, and who else is waiting. See [[Chat-Bot|Chat Bot]].
- **Custom WebSocket Feed** - shows `Custom.Event` payloads from LuckyBot Cloud as live key/value rows, useful for testing a raw socket feed.
- **Pipes** - the classic pipes screensaver as a transparent overlay.
- **Maze** - a first-person 3D scene for BRB or intermission that plays your Twitch clips on the walls.

Goal bars are also always-on widgets: Follower Goal, Sub Tracker (current total), Daily Sub Goal, Bits Tracker (monthly total), Daily Bits Goal, a combined Goal Stack (daily subs, daily bits, and monthly subs as three stacked lines), and the Charity Goal. See [[Goals-and-Charity|Goals and Charity]].

---

## How widgets work

A widget is built in the [[Advanced-Editor|Advanced Editor]], so it has full HTML, CSS, and JavaScript and can define configurable fields. It listens for events through the overlay API and updates itself live. Events come from whichever sources are active, Twitch directly or Streamer.bot or Cloud. See [[Event-Sources|Event Sources]].

Add a widget to OBS the same way as any overlay: copy its URL into a Browser Source.
