# Channel Points

The Channel Points page manages your custom channel point rewards and the live redemption queue. It uses your Twitch login, with no Streamer.bot.

---

## Rewards

Rewards are split into two tabs.

- **Editable** - rewards LuckyBot created and can manage. You can edit and delete these.
- **Read-Only** - rewards that already existed on your channel, created elsewhere. Twitch does not allow editing rewards created by another app, so these are shown for reference.

### Creating a reward

On the Editable tab, create a reward and set its title, cost, and the other options Twitch supports. Each reward row shows status tags for anything relevant: Disabled, Paused, Text input, Auto-fulfill, Queued, and its cooldown (for example `30s CD`). Use the row's buttons to pause or resume it, enable or disable it, edit it, or delete it.

### Copying a read-only reward

To manage an existing reward in LuckyBot, use the ⋮ menu on a Read-Only reward to copy it. LuckyBot recreates it as its own reward so it becomes editable. Remove or disable the original on Twitch so viewers do not see two.

---

## Redemption queue

The redemption queue shows pending redemptions for rewards that require action. From here you can fulfill or refund each one. The count next to the heading shows how many are waiting, and the queue updates as redemptions arrive.

Redemptions also appear in [[Chat]] as cards, and they can trigger overlay alerts. See [[Event-Sources|Event Sources]].
