# OBS Control

The OBS page controls OBS Studio from inside LuckyBot. You can switch scenes, toggle sources, control audio, and start or stop your stream and recording.

---

## Connecting

LuckyBot talks to OBS over the OBS WebSocket. In OBS, open **Tools > WebSocket Server Settings** and enable the server, then enter the address and password in LuckyBot under [[Settings]] > Connections.

The OBS page shows whether it is connected. If it cannot reach OBS, check that OBS is running with the WebSocket server enabled and that the address and password match.

---

## What you can control

- **Scenes** - switch the active scene.
- **Sources** - toggle source visibility in the current scene.
- **Audio Mixer** - separate **Visible** and **Hidden** tabs (sources toggled off in the current scene still appear under Hidden); mute or unmute inputs and adjust their volume.
- **Go Live / Stop Stream** and **Record / Stop Rec** - separate button pairs to start or stop streaming and recording. Both ask for confirmation first.
- **↻ Refresh** - reloads scenes, sources, and audio inputs from OBS.

---

## Control from your phone

With LuckyBot Cloud connected, the mobile deck can control OBS the same way from your phone, so you can switch scenes or mute a source without alt-tabbing. See [[LuckyBot-Cloud|LuckyBot Cloud]].
