# Alerts and Variants

---

## Alerts

An alert is a canvas animation that plays when a specific event fires. Each overlay can have multiple alerts, and each alert is tied to one or more event types.

### Creating an alert

On the overlay page, click **New** in the alerts panel. Type a name and press Enter. The alert editor opens.

From the top bar, set:

- **Event type** - the event that triggers this alert. Pick it from the **Twitch**, **Streamer.bot**, or **Cloud** tab in the event picker. See [[Event-Sources|Event Sources]].
- **Duration** - how long the alert plays, in milliseconds
- **Queue behavior** - whether this alert joins the queue or fires immediately

Then build the alert on the canvas. See the [[Visual-Editor|Visual Editor]].

### Enabling and disabling alerts

Each alert has a toggle on the overlay page. A disabled alert does not play even when its event fires. This is useful for seasonal or temporary alerts you want to keep configured but inactive.

### Renaming and deleting

Click the pencil icon to rename an alert inline. To delete, click the trash icon and confirm with the checkmark. You can also right-click an alert row for a context menu.

---

## Conditions

You can require an alert to fire only when the event data matches a rule. For example, a cheer alert that only fires at 500 bits or more.

Set this with the condition builder. A simple rule checks one field against a value, for example `bits >= 500`. You can combine rules with AND and OR groups for more complex logic.

Supported operators: `==`, `!=`, `>`, `>=`, `<`, `<=`

Field names come from the event payload. Check the [[Activity-Feed|Activity Feed]] to see which fields are available for a given event type.

---

## Variants

Variants let you play a different version of an alert based on conditions. For example, a different animation for Tier 3 subs versus Tier 1, or a special alert for raids over 100 viewers.

Each variant has its own canvas layout, its own duration, and its own condition. The parent alert acts as the default that plays when no variant condition matches.

### Creating a variant

Right-click an alert row and select **New Variant**, or expand the alert row and use the variant creation form. Give the variant a name. It opens in the editor where you build its canvas and set its condition.

### Variants that fire on several events

A single variant can be set to fire on more than one event, each with its own condition. For example, one variant that plays for bits over 500, or a tip over 5 dollars, or any gift sub. Use the "Also fire this variant on" section in the variant setup to add events and conditions. The alert automatically listens for every event its variants reference.

### Match mode

When an alert has variants, choose how LuckyBot picks which one to play if more than one condition matches.

- **Priority** - plays the first matching variant in the listed order. Drag variants to reorder.
- **Random** - picks randomly from all matching variants.

The match mode dropdown appears when you expand an alert row on the overlay page.

---

## Text-to-speech

Each alert and variant can have TTS configured independently. Open the TTS panel in the editor top bar.

Options:

- Enable or disable TTS for this alert
- Voice selection
- Text template using `{variable}` placeholders from the event data, for example `{user} just followed`
- Volume
- Delay before TTS plays
- Option to announce the action name before the message

TTS uses a StreamElements account. See [[Settings]] to configure it.
