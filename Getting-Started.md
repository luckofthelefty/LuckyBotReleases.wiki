# Getting Started

## What you need

- Windows 10 or later (64-bit)
- A Twitch account
- OBS Studio or any software that supports browser sources

Streamer.bot is not required. You can add it later as an event source if you want bot-account sending, YouTube events, or a few Streamer.bot only events. See [[Event-Sources|Event Sources]].

---

## Install

Download the latest installer from the [Releases](https://github.com/luckofthelefty/LuckyBotReleases/releases/latest) page and run it. LuckyBot is added to your Start menu and desktop. After the first install, LuckyBot updates itself, so new versions download and install on their own.

---

## First launch

Open LuckyBot. The dashboard opens in an app window. A local server and an embedded database start automatically in the background. There is nothing else to install.

---

## Step 1 - Log in with Twitch

Click **Log in with Twitch** and authorize the app. This lets LuckyBot read your chat and events, show alerts, and act on your behalf for things like sending messages, moderation, polls, and channel points.

Once you are logged in, events from your channel start flowing in with no extra setup. Open the [[Activity-Feed|Activity Feed]] to confirm events are arriving.

---

## Step 2 - Create an overlay

Click **Overlays** in the sidebar, then **New Overlay**.

Pick a type:

- **Basic** - the drag-and-drop visual editor, good for most alert setups
- **Advanced** - an HTML, CSS, and JavaScript code sandbox for custom overlays

Give it a name and click **Create**. See [[Overlays]] for more.

---

## Step 3 - Add an alert

Inside the overlay, click **New** in the alerts panel. Type a name like "Follower Alert" and press Enter. The alert editor opens.

1. Set the **event type** in the top bar. Pick the event that triggers the alert from the **Twitch** tab, for example a follow or a sub. No Streamer.bot needed.
2. Add layers to the canvas (text, image, video, audio) from the layers panel.
3. Position and style each layer in the properties panel.
4. Set animations on each layer.
5. Set the **Duration** in the top bar.
6. Click **Save** or press Ctrl+S.

See [[Alerts-and-Variants|Alerts and Variants]] and the [[Visual-Editor|Visual Editor]].

---

## Step 4 - Add the overlay to OBS

Go back to the overlay page and click **Copy URL**. In OBS:

1. Add a new **Browser Source**.
2. Paste the URL.
3. Set the width and height to match your canvas size, usually 1920 x 1080.

---

## Step 5 - Test an alert

In the alert editor, click **Test** in the top bar. This plays the alert immediately using sample data so you can preview it in OBS before going live.

---

## Optional - Add another event source

LuckyBot already covers Twitch events through your login. If you use Streamer.bot, or want to receive events through the cloud for a mobile setup, see [[Event-Sources|Event Sources]].

---

## Where to go from here

- [[Overlays]] - manage overlays, export and import
- [[Alerts-and-Variants|Alerts and Variants]] - conditions, variants, match modes
- [[Chat]] - the built-in chat client and moderation
- [[Activity-Feed|Activity Feed]] - view stream events
- [[Settings]] - connections, themes, text-to-speech
