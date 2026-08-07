# Settings

The Settings page is organized into tabs: Connections, Audio, Appearance, and System. The System tab is only shown in the desktop app.

---

## Connections

### Twitch

Log in with your Twitch account, or log out. Your login is what lets LuckyBot read your events and chat and act on your behalf.

A **Twitch Auth** section shows your token status and expiry, with a manual **Refresh Auth Token** button (tokens also refresh automatically every 15 minutes) and a log for troubleshooting. If the token has expired or no refresh token is stored, log out and back in to re-authenticate.

### Streamer.bot

Set the WebSocket address LuckyBot uses to reach Streamer.bot (default `ws://127.0.0.1:8080`), and a password only if your Streamer.bot server has authentication enabled. **Enable debug events** shows Streamer.bot's own debug events in the Activity feed; off by default since they are noisy. Click **Save & Reconnect**. This is optional. See [[Event-Sources|Event Sources]].

### OBS Studio

Connect to OBS over its WebSocket so LuckyBot can switch scenes, toggle sources, control audio, and start or stop the stream and recording. Enter the OBS WebSocket address (default `localhost:4455`) and password from OBS under **Tools › WebSocket Server Settings**, then click **Connect**.

A status dot shows Disconnected, Connecting, or Connected, with specific error messages ("Authentication failed. Check password." or "Could not connect. Is OBS running with WebSocket enabled?"). A **Disconnect** button appears once connected.

### LuckyBot Cloud

Receive Twitch, Ko-fi, Streamlabs, and StreamElements events through the cloud, no local Streamer.bot required. Get a connection token at [cloud.luckybot.app](https://cloud.luckybot.app).

Click **Validate** first to confirm the token and see which account it belongs to, then **Save & Connect**. The status indicator shows Connected (with your account name), Connecting/Reconnecting, Disconnected and retrying, or an error such as a rejected token or an expired subscription (with a renewal link). Click **Disconnect** to remove the saved token.

### StreamElements

Connects to a StreamElements account to import its overlays and AlertBox. Get your JWT token at streamelements.com/dashboard/account/channels (click **Show secrets**, then copy the JWT Token). The token is stored encrypted and only ever sent to StreamElements.

Once connected, this section shows your StreamElements channel name and ID, with a **Disconnect** button.

### Lumia Stream

Lets chat bot commands, timers, and walk ons control Lumia Stream lights (trigger a Lumia command, set a light color, fire a Lumia alert). Enter your API token from Lumia's settings and the port (default `39231`), set a min and max brightness (1-100), and click **Test connection** to confirm it and see the Lumia version.

Color commands never leave the brightness bounds you set: a viewer's "red 100" is capped at your max, "red 0" is raised to your min, and a color with no brightness given uses your max.

### TikTok LIVE

See TikTok LIVE chat alongside your Twitch chat (tagged TT in the combined view) and fire alerts and command triggers on TikTok gifts, follows, subscribes, likes, and shares. Watch-only: LuckyBot cannot send TikTok chat or moderate, and events only arrive while the TikTok account is live.

Two connection modes:

- **Through TikFinity (free)** - install TikFinity Desktop, connect your TikTok account there, and LuckyBot reads its local Events API.
- **Direct connection** - connect straight to TikTok with just your username; a paid Euler Stream API key is optional and improves reliability.

A status indicator shows Connected, Connecting/Waiting, or a connection error, with **Reconnect** and turn-off buttons.

### Spotify

Lets chat bot commands control Spotify (play, pause, skip) and lets viewers queue song requests. Playback control needs Spotify Premium, and Spotify must be playing on a device.

Uses your own free Spotify app: create one at developer.spotify.com/dashboard, add `beacon://spotify-callback` as a Redirect URI, and paste its Client ID and Secret here, then click **Connect Spotify** (or **Reconnect** once already connected). If the [[Spotify]] overlay widget already has credentials saved, **Copy from my music overlay** reuses them, and you still authorize once for playback control. Use **Test** to confirm the connection, and **Disconnect** to remove it. This connection is separate from the widget's own Spotify connection (different permissions), though the same Spotify app works for both.

---

## Audio

### Text-to-speech

Choose a provider from the dropdown, then fill in its fields. All keys are stored encrypted.

- **ElevenLabs** - API key and Voice ID. A link opens the ElevenLabs voice library to pick one.
- **Amazon Polly (AWS)** - AWS Access Key ID, Secret Access Key, a region (US East, US West, EU West, EU Central, AP Southeast, AP Northeast), and a voice picker (Brian, Amy, Emma, Matthew, Joanna, Salli, Joey, Ruth, Stephen). A link opens AWS's full voice list.
- **TTS.Monster** - API key and Voice ID, with links to get a key and browse voices.

If more than one audio output device is available, an **Output Device** dropdown appears (this only affects playback in the editor; OBS browser sources route audio through the OBS mixer regardless). Click **Save**, or **Test** to play a short sample through the current settings. TTS can then be enabled per alert in the alert editor. See [[Alerts-and-Variants|Alerts and Variants]].

---

## Appearance

Choose a color theme for the dashboard. Click any theme card to apply it. The change takes effect immediately.

---

## System

These options are only in the desktop app.

### Startup

- **Run LuckyBot at Windows startup**
- **Open Activity Feed window at startup**
- **Keep running in the background when the window closes** - closing the window hides LuckyBot to the tray and keeps counting subs, follows, and bits, and keeps the chat bot and overlays running. Quit fully from the tray icon. Pair this with running at startup so nothing is missed while your PC is on.
- **Ask for confirmation before closing LuckyBot**

Chat windows that should reopen automatically are configured per channel under **Chat > ⚙ > Popouts & Overlays**, not here.

### App

- **Open data folder** - opens the folder where LuckyBot stores its database and app files.
- **Check for updates** - manually checks for a new version, showing the result (up to date, an update available, ready to install, or an error) and download progress.
- **Export all overlays** - saves every overlay as a separate `.beacon` file, with a confirmation of how many were exported.

LuckyBot also checks for updates automatically and installs them in the background, prompting you to restart when an update is ready.

### Diagnostics logs

Export websocket and server logs into a single ZIP file to share for troubleshooting. Choose a time range (last 24 hours, 3 days, 7 days, or all available) and click **Export Logs ZIP**; the resulting file path is shown on success.

### Backups

LuckyBot takes a database snapshot automatically before each update, and can take them on a schedule.

- **Automatic scheduled backups** - toggle on and pick a frequency (Daily, Weekly with a weekday picker, Monthly with a day of month, or Custom with individual weekday checkboxes) and a time of day.
- **Skip while I'm live** - postpones a scheduled backup until after the stream.
- **Keep the last N backups** - how many snapshots to retain (2 to 50).
- **Back up now** - takes a manual snapshot at any time; the local server briefly restarts to take it.

Each backup shows the app version it was taken on and the timestamp. Click **Restore** to roll back to that snapshot; the app restarts to apply it. If the installer for that version is not in the backup folder, you are offered **Restore database only** instead, or you can drop the matching `LuckyBot-Setup-x.y.z.exe` into the shown backup folder and try again.

