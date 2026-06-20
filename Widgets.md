# Widgets

A widget is an always-on overlay that stays visible and updates in response to events, rather than playing once like an alert. Use widgets for things that live on screen the whole stream.

---

## Creating a widget

Go to **Overlays**, click **New Overlay**, and choose the **Widget** type. Then pick a template or start blank.

Built-in templates include:

- **Spotify Now Playing** - album art, track, and progress bar. See [[Spotify]].
- **Twitch Predictions** - a live prediction card with vote bars, timer, lock, and winner reveal.
- **Pipes** - the classic pipes screensaver as a transparent overlay.
- **Maze** - a first-person 3D scene for BRB or intermission that plays your Twitch clips on the walls.

The follower, sub, bits, and charity goal bars are also always-on overlays. They live under the advanced templates. See [[Goals-and-Charity|Goals and Charity]].

---

## How widgets work

A widget is built in the [[Advanced-Editor|Advanced Editor]], so it has full HTML, CSS, and JavaScript and can define configurable fields. It listens for events through the overlay API and updates itself live. Events come from whichever sources are active, Twitch directly or Streamer.bot or Cloud. See [[Event-Sources|Event Sources]].

Add a widget to OBS the same way as any overlay: copy its URL into a Browser Source.
