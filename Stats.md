# Stats

Live counts for followers, subscribers, gifted subs, bits, raids, raiders, and tips, across six tabs. Resubs are folded into subscribers.

![Stats page](images/stats-session.png)

- **Session**: counts for the current stream. Resets automatically when you go live, or manually with Reset Session. Every value is editable.
- **Totals**: all-time totals. Followers, subscribers, and bits come live from Twitch and are not editable; gifted subs, raids, raiders, and tips can be edited to seed a starting number.
- **Aggregates**: this week and this month (or a rolling 30 days), plus top cheerer, tipper, and gifter leaderboards and an editable all-time gifter board. An **All subs** card adds subscribers and gifted subs together. **Hold weekly/monthly resets until the stream ends** is here too, for streams that cross a boundary: when it is on, a stream running into a new week or month keeps the old totals until you go offline.
- **Labels**: the latest and recent contributor per type (latest follower, latest sub, latest cheerer, tipper, raider). Edit to override what overlays show.
- **Goals**: a target and progress bar for followers, subs, bits, and tips, with a Reset Goals action.
- **Settings**: reset buttons (each one asks "Reset the ... to zero?" before it clears anything); **Aggregation timing** (calendar week and month, or a rolling 30 days); and **Sub counting**.

![Stats settings](images/stats-settings.png)

**Count only subs announced in chat** changes what a "sub" is. Off (default): a renewal counts even when the viewer never shares it, such as a Prime re-sub, a lapsed sub returning, or an offline renewal, which matches how Twitch's own analytics count. On: new subs, shared resubs, and gifted subs count, silent renewals do not, so your counters match what your chat saw. It applies from the moment you turn it on.

The all-time subscriber total follows Twitch's own number. While you are live, a new sub or a gifted sub shows on it the moment it happens, and a resub does not add to it, because a resub does not change how many subscribers you have. When no sub has come in for five minutes it takes Twitch's number again, which picks up the changes no event shows, such as a sub running out. The session, weekly, and monthly counts still count resubs.

Click any count to edit it, for example to match another tracker. Everything here is available to widgets as live variables. See [Widgets](Widgets).
