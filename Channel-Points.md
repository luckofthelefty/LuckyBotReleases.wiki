# Channel Points

Manage channel point rewards on the left, in two tabs, and answer the redemption queue on the right.

![Channel Points](images/channel-points-editable.png)

- **Editable**: rewards created through LuckyBot. Each reward has **Pause** (or **Resume**), **Disable** (or **Enable**), a **Cooldown** checkbox, **Edit**, and **Delete**. Delete asks first in a pop-up that names the reward.
- **Read-Only**: rewards created on Twitch or by another app. Twitch only lets an app manage rewards it created, so use **Copy to LuckyBot** to make an editable duplicate, then disable the original on Twitch.

## Making or editing a reward

**+ New reward** and **Edit** open the same form:

- **Title**, **Cost**, **Color**, and an optional **Prompt** shown to the viewer.
- **Require the viewer to enter text**.
- **Auto-fulfill (skip the approval queue)**. Leave it off for a reward you want to approve or refund yourself.
- **Cooldown between redemptions**, with the length in seconds under it.
- **Max per stream** and **Max per viewer per stream**. 0 means no limit.

What is set shows as tags on the reward, for example "Queued", "60s cooldown", "5 per stream", or "2 per viewer per stream".

The **Cooldown** checkbox on a reward switches its cooldown on and off without opening the form. Twitch keeps the length while the cooldown is off, so you can turn it back on without typing it again. A reward that has no length yet needs one set in **Edit** first.

A reward that sets off a chatbot command shows a **Runs** chip with that command's name. A command set to run on any redemption shows on every reward with "(any reward)".

## Redemption queue

The **Redemption queue** lists the redemptions waiting for a yes or no, grouped by reward. Each one shows the viewer, what they typed, and how long ago, with a button to approve it and one to reject it. Rejecting gives the viewer their points back. **Approve all** and **Reject all** settle everything waiting for one reward.

Only rewards made in LuckyBot that are not set to Auto-fulfill show here. Twitch lets an app read and settle redemptions only for rewards that same app made, so a Read-Only reward's queue cannot be shown. To see the waiting requests for every reward, add the **Reward queue (Twitch)** tile to Home (see [Twitch panels](Twitch-Panels)), or copy the reward to LuckyBot.

**Also on the Activity feed**, at the top of the queue, adds a **Reward queue** tab at the bottom of the [Activity](Activity-Feed) feed, in the app and its pop-out. The tab shows only while a reward waits for approval, and it slides the same queue up so you can answer it without leaving the feed. The setting is kept per PC and starts off.

## Rewards and commands

A command can do what this page does:

- The Twitch action step can change a reward, and **Refund or approve a viewer's redemption**. On a command that runs on a reward, that settles the redemption that ran it, so a song request can give the points back when the song is turned down. Twitch only gives points back for a redemption that is still waiting, so the reward must not be Auto-fulfill, and it has to be a reward made in LuckyBot.
- The LuckyBot controls step can switch a reward made in LuckyBot on or off.

See [Commands](Commands).
