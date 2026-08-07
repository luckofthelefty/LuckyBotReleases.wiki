# Settings

The Settings page is organized into tabs: Connections, Audio, Appearance, and System. The System tab is only shown in the desktop app.

---

## Connections

### Twitch

Log in with your Twitch account, or log out. Your login is what lets LuckyBot read your events and chat and act on your behalf. If a new feature needs a permission you have not granted yet, log out and back in to refresh it.

### Streamer.bot

Set the WebSocket address LuckyBot uses to reach Streamer.bot, by default `ws://127.0.0.1:8080`, and a password if your Streamer.bot server requires one. This is optional. See [[Event-Sources|Event Sources]].

### OBS Studio

Connect to OBS over its WebSocket so LuckyBot can switch scenes, toggle sources, control audio, and start or stop the stream and recording. Enter the OBS WebSocket address and password from OBS under **Tools > WebSocket Server Settings**.

### LuckyBot Cloud

Connect with a token to receive events through the cloud and to use the mobile deck. This is optional.

### Spotify

Lets chat bot commands control Spotify (play, pause, skip) and lets viewers queue song requests. Playback control needs Spotify Premium, and Spotify must be playing on a device.

Uses your own free Spotify app: create one at developer.spotify.com/dashboard, add `beacon://spotify-callback` as a Redirect URI, and paste its Client ID and Secret here, then click **Connect Spotify**. If the [[Spotify]] overlay widget already has credentials saved, **Copy from my music overlay** reuses them, and you still authorize once for playback control. This connection is separate from the widget's own Spotify connection (different permissions), though the same Spotify app works for both.

---

## Audio

### Text-to-speech

TTS is powered by a free StreamElements account.

1. Go to [streamelements.com](https://streamelements.com) and log in.
2. Find your JWT token in your account settings.
3. Paste the full JWT into the token field and save.

LuckyBot uses only the token needed to play TTS. Once configured, the section confirms your StreamElements display name. TTS can then be enabled per alert in the alert editor. See [[Alerts-and-Variants|Alerts and Variants]].

---

## Appearance

Choose a color theme for the dashboard. Click any theme card to apply it. The change takes effect immediately.

---

## System

These options are only in the desktop app.

- **Startup** - control whether LuckyBot launches with Windows.
- **App** - open the data folder where LuckyBot stores its database and settings, check for updates manually, and export every overlay as `.beacon` files.
- **Backups** - manage local backups of your data.
- **Diagnostics logs** - access logs that help troubleshoot issues on your machine.

LuckyBot also checks for updates automatically and installs them in the background, prompting you to restart when an update is ready.
