# OBS Control

Connect OBS under **Settings > Connections > OBS Studio**. It has three boxes, named the way OBS names them: **Server IP**, **Server Port**, and **Server Password**. In OBS, open Tools, WebSocket Server Settings, tick Enable WebSocket server, and click Show Connect Info. Copy the port and the password from there, and leave Server IP as localhost when OBS runs on the same PC. See [Settings](Settings#obs-studio).

The OBS page then gives you:

![OBS page](images/obs.png)

- **Go Live / Stop Stream** and **Record / Stop Rec** buttons with a status pill, each with a confirmation, plus **Refresh** to reload scenes, sources, and audio.
- A **transition bar**: pick the **Transition** and its **Duration** in milliseconds (transitions with a fixed length, such as Cut, have no duration).
- A **scene switcher** with the live scene tagged LIVE. Click a scene to switch to it live with the chosen transition.
- A **Sources** panel for the current scene. Each source shows an eye and says **Shown** or **Hidden**; click it to switch.
- An **Audio mixer** with a volume slider per input and a speaker button to mute and unmute, split into Visible and Hidden tabs.

LuckyBot reloads the scene list by itself when OBS finishes loading a scene collection.

If OBS cannot be reached, the page says so and links to Settings. The message in Settings names the address that was tried, and tells you when OBS refused the password.

## Studio mode

Turn on the **Studio mode** switch and the page shows **Preview** and **Program** side by side, the same as OBS does. The switch turns studio mode on in OBS itself.

![OBS page in studio mode](images/obs-studio-mode.png)

- Click a scene to put it in Preview (tagged PREVIEW), then press **Transition** to send it live. Double-click a scene to send it live straight away.
- **Quick transitions** under the Transition button send Preview live with a different transition once, such as Cut or a short or long Fade, then go back to your usual one.
- While studio mode is on, the Sources panel edits the Preview scene, the same as OBS.
- **Picture updates** sets how often the two pictures refresh: 1, 5, or 10 times a second.

## OBS and the rest of LuckyBot

The same connection is used by other parts of the app:

- Chatbot steps can switch scenes, toggle sources and filters, and mute inputs.
- A command can be limited to the OBS scenes you pick, and OBS values can be used in its messages and conditions. See [Commands](Commands).
- The Ad Manager can start a break when OBS switches to a scene you name, and hold breaks while OBS is on a scene you name. See [Ad Manager](Ad-Manager).
- LuckyBot can refresh one of its own browser sources automatically if the page stops responding.
