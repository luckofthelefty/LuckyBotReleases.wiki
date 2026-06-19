# Activity Feed

The activity feed shows your stream events in real time. Use it to monitor what is happening and to check event data when building alert conditions.

Events come from whichever sources are active: Twitch directly through your login, plus Streamer.bot if you have it connected. When both deliver the same event, the feed shows one entry, not a duplicate. See [[Event-Sources|Event Sources]].

---

## Streamer.bot connection

If you connect Streamer.bot, the feed also shows its events. It connects over a local WebSocket at `ws://127.0.0.1:8080` by default. To change the address, click the gear icon at the top right, enter the new address, then click **Reconnect**. The status indicator shows whether Streamer.bot is connected. Twitch events still appear whether or not Streamer.bot is connected.

---

## The event list

Each row in the feed shows:

- The service the event came from (Twitch, YouTube, etc.)
- The event type as a colored badge (Follow, Sub, Raid, etc.)
- The viewer's display name
- A summary of the event details (tier, months, amount, message, etc.)
- How long ago the event arrived (e.g. `3m ago`), refreshed automatically

Click the chevron on the right of any row to expand it and see the full event data. All fields from the event payload are shown as key/value pairs. Nested objects are flattened with dot notation, for example `user.name`.

---

## Tabs

The tab bar at the top groups events by service (Twitch, YouTube, etc.). Click a tab to filter the feed to that service.

To add or remove service tabs, click the **+** button at the right end of the tab bar and check or uncheck the services you want.

---

## Filtering event types

Some event types are hidden by default because they are noisy and not usually useful (chat messages, viewer count updates, connection lifecycle events, etc.).

Right-click any service tab to open a menu with a **Filter events** option. This opens a searchable list of event types for that service where you can toggle each one on or off. From here you can also select all, deselect all, or reset to defaults.

---

## Customizing event display

Each event type can be customized to show different information or use different colors. Click **Customize** on any expanded event row to enter edit mode.

From there you can set:

- **Label** - override the badge text for this event type
- **User template** - a `{{fieldKey}}` template for the name column
- **Meta template** - a `{{fieldKey}}` template for the summary column, or toggle individual fields on or off
- **Badge color and background**
- **User text color and size**
- **Meta text color and size**

Insert buttons next to each template input let you add field tokens at the cursor position.

Click **Reset** to remove all customizations for that event type.

Customizations are saved to your browser's local storage and persist between sessions.

---

## Replaying events

Click **Replay** on any expanded event row to send that event through your overlays as if it had just arrived live. All overlays in your workspace will process the event, evaluate variant conditions, and queue any matching alerts.

This is useful for testing alert configurations without waiting for a real event. The button label briefly changes to **Fired** to confirm the event was dispatched.

---

## Alert queue controls

Below the event feed there is an **Alert Queues** panel. This lets you monitor and control your alert queues without leaving the activity feed.

Global controls (apply to all queues at once):

- **Pause / Resume** - stops new alerts from playing across all queues. Events that arrive while paused stay in the queue.
- **Skip** - cuts the currently playing alert short on every queue.
- **Clear** - drops all queued alerts on every queue.
- **Mute TTS / Unmute TTS** - silences or restores text-to-speech across all queues.

Expand the panel with the arrow to see per-queue controls. Each row shows the queue name, blocking/non-blocking status, which overlays are assigned (and whether they are loaded in OBS), the currently playing alert, and how many are waiting. The same pause, skip, clear, and mute controls are available per queue.

---

## OBS browser dock

You can add the Activity Feed as a browser dock in OBS so it stays visible while you stream without taking up space in the main LuckyBot window.

1. Open the Activity Feed in LuckyBot.
2. Click the dock icon in the top right of the header.
3. The dock URL is copied to your clipboard.
4. In OBS, go to **View > Docks > Custom Browser Docks**, add a new dock, and paste the URL.

The URL includes a token so OBS can load the feed without needing to log in. The feed in dock mode behaves identically to the pop-out window - same event list, same tabs, same connection.

If you need to invalidate an existing dock URL (for example if you shared it accidentally), you can regenerate your token from the Activity Feed settings. The old URL will stop working immediately.

---

## Pop-out window

Click the pop-out icon in the header to open the feed in a separate Electron window. The pop-out includes the alert queue toolbar at the top so you can pause, skip, clear, and mute alerts without switching back to the main window.

---

## Event storage

The feed keeps the last 1000 events in local storage. They persist between app restarts.
