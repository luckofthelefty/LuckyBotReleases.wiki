# Overlays

An overlay is a browser page that runs inside OBS as a Browser Source. Each overlay has its own URL, its own set of alerts, and its own canvas size.

---

## Creating an overlay

Go to **Overlays** in the sidebar and click **New Overlay**.

Pick a type:

- **Basic** - the drag-and-drop visual editor. Good for alert animations with images, text, video, and audio.
- **Advanced** - the HTML, CSS, and JavaScript code sandbox. Use this for anything that needs custom code, such as a Spotify widget or a chat overlay.
- **Widget** - an always-on overlay that stays on screen and updates live, rather than playing one-off alerts. See [[Widgets]].
- **Static** - an always-on overlay similar to a widget, for content that does not need alert playback logic.

After picking a type, give the overlay a name and click **Create**.

---

## Overlay types

### Basic

Basic overlays use the visual alert editor. You add alerts to the overlay, each alert has layers (text, image, video, and so on), and each layer has animation settings. The canvas is a fixed size that maps directly to your OBS browser source size.

See the [[Visual-Editor|Visual Editor]].

### Advanced

Advanced overlays give you a full code editor with HTML, CSS, and JavaScript tabs and a live preview. You can define configurable fields that appear as form controls in the settings panel.

A JavaScript API is injected automatically so the overlay can listen for events:

```js
LUCKYBOT.on('Twitch.Follow', (data) => {
  // data is the event payload
});

// listen for all events
LUCKYBOT.on('*', (type, data) => {});
```

See the [[Advanced-Editor|Advanced Editor]].

---

## Alerts work without Streamer.bot

Overlays receive Twitch events directly from your login, so alerts play with nothing else running. If you connect Streamer.bot or LuckyBot Cloud, those become additional sources. See [[Event-Sources|Event Sources]].

---

## Managing overlays

Each overlay card shows the name, canvas size, overlay type, and URL.

From the card you can:

- **Enable or disable** the overlay with the toggle. A disabled overlay still loads but does not play alerts.
- **Rename** with the pencil icon.
- **Assign a queue** with the queue dropdown. This controls how alerts from this overlay are queued. See [[Queues]].
- **Copy the URL** for OBS.
- **Export** the overlay as a `.beacon` file.
- **Delete** the overlay (two clicks to confirm).

---

## Exporting and importing

Overlays can be exported as `.beacon` files and imported on another machine or shared with others.

To export, click the download icon on the overlay card. To import, click **Import** at the top of the Overlays page and select a `.beacon` file. A confirmation screen shows the overlay name, type, and alert count before anything is created. For advanced overlays, a warning is shown because the file contains JavaScript that will run in your browser.

Imported alerts start disabled by default. Media files are not included in exports, so any images or videos referenced by an alert need to be re-added after importing.

---

## Canvas size

The canvas size sets the dimensions of the overlay page. Match it to your OBS browser source size so alerts appear in the right positions.

Common sizes:

- 1920 x 1080 (standard 1080p)
- 2560 x 1440 (1440p)
- 1280 x 720 (720p)
- 1080 x 1920 (vertical)

The canvas size can be changed from inside the alert editor or the advanced editor top bar.
