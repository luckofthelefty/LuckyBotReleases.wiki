# Channel Points

Manage channel point rewards in two tabs:

![Channel Points](images/channel-points-editable.png)

- **Editable**: rewards created through LuckyBot. Each reward has **Pause** (or **Resume**), **Disable** (or **Enable**), **Edit**, and **Delete** buttons. A reward has a title, cost, color, prompt, optional text input, auto-fulfill, cooldown, and a per-stream limit. Delete asks first in a pop-up that names the reward.
- **Read-Only**: rewards created on Twitch or by another app. Twitch only lets an app manage rewards it created, so use **Copy to LuckyBot** to make an editable duplicate, then disable the original on Twitch.

A reward that sets off a chatbot command shows a **Runs** chip with that command's name. A command set to run on any redemption shows on every reward with "(any reward)".

A **Redemption queue** lists pending redemptions for editable rewards that are not auto-fulfilled, with Approve and Reject (refund) per item and Approve all and Reject all per reward.
