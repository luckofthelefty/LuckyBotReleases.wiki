# OBS Control

Connect OBS under **Settings > Connections > OBS Studio** (enable the WebSocket server in OBS first). The OBS page then gives you:

![OBS page](images/obs.png)

- **Go Live / Stop Stream** and **Record / Stop Rec** buttons with a status pill, each with a confirmation, plus **Refresh** to reload scenes, sources, and audio.
- A **transition bar**: pick the **Transition** and its **Duration** in milliseconds (transitions with a fixed length, such as Cut, have no duration).
- A **scene switcher** with the live scene tagged LIVE. Click a scene to switch to it live with the chosen transition.
- A **Sources** panel for the current scene. Each source shows an eye and says **Shown** or **Hidden**; click it to switch.
- An **Audio Mixer** with a volume slider per input and a speaker button to mute and unmute, split into Visible and Hidden tabs.

LuckyBot reloads the scene list by itself when OBS finishes loading a scene collection.

## Studio mode

Turn on the **Studio mode** switch and the page shows **Preview** and **Program** side by side, the same as OBS does. The switch turns studio mode on in OBS itself.


- Click a scene to put it in Preview (tagged PREVIEW), then press **Transition** to send it live. Double-click a scene to send it live straight away.
- **Quick transitions** under the Transition button send Preview live with a different transition once, such as Cut or a short or long Fade, then go back to your usual one.
- While studio mode is on, the Sources panel edits the Preview scene, the same as OBS.
- **Picture updates** sets how often the two pictures refresh: 1, 5, or 10 times a second.

The same connection lets chatbot steps switch scenes, toggle sources and filters, and mute inputs, and lets LuckyBot refresh one of its own browser sources automatically if the page stops responding.
