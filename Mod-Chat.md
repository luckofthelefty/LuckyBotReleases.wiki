# Mod Chat

Mod chat is a private line between you and your mods while you are live. Your mods type in a private channel of your own Discord server, on their phone or PC, and you read and answer inside LuckyBot. Each mod message can also show as a private line in your chat windows, so you see it without looking away from chat.

Discord carries every message. Nothing goes through LuckyBot Cloud, and a mod message is never drawn on an overlay.

Mod chat is under **Live > Mod chat** in the sidebar. It needs LuckyBot 0.6.422 or newer.

---

## What you need

- A Discord server you own or manage.
- A channel in it for you and your mods. A private channel is the usual choice.
- About five minutes. Setup is three steps, and you only do it once.

Discord only lets a bot read a channel for another program, so you make a small bot of your own. LuckyBot runs it on your PC. There is nothing to host or install, and your mods keep using Discord as they always do.

---

## Step 1: Make your bot on Discord

1. On the Mod chat page, click **Open Discord's developer site** (or go to [discord.com/developers/applications](https://discord.com/developers/applications)) and sign in with your Discord account. Click **New Application**.

   ![The Applications page with the New Application button](images/mod-chat-01-new-application.png)

2. Give it a name, tick the box and click **Create**. The name is what your mods see in the channel, so "LuckyBot Mod Chat" or your channel's name works well.

   ![The Create a new app box](images/mod-chat-02-name-the-app.png)

3. In the menu on the left, click **Bot**.

   ![The left menu with Bot selected](images/mod-chat-03-bot-menu.png)

4. Scroll down to **Privileged Gateway Intents** and switch on **Message Content Intent**. Without it the bot cannot read what your mods write. Click **Save Changes** in the bar Discord shows at the bottom. The other two switches can stay off.

   ![The Message Content Intent switch turned on](images/mod-chat-05-message-content-intent.png)

5. On the same page, click **Reset Token**. Discord asks you to confirm, then shows the token once. Click **Copy**.

   ![The Reset Token button](images/mod-chat-06-reset-token.png)

6. Back in LuckyBot, paste the token into the box under step 1 and click **Save**. LuckyBot answers with "Saved: your bot is called ..." and step 1 gets a check mark.

For reference, this is the whole Bot page with the token button and the intent switch:

![The Bot page](images/mod-chat-04-bot-page.png)

**About the token.** It is the bot's password. Do not show it on stream or share it. LuckyBot keeps it encrypted on your PC; it is never shown again, never sent to LuckyBot Cloud and never put in an export. If you lose it or it leaks, click Reset Token again on Discord and paste the new one into LuckyBot.

**Optional.** On the Bot page you can switch off **Public Bot** so that only you can add the bot to a server.

---

## Step 2: Add it to your server

1. In LuckyBot, click **Add it to my server**. Discord opens in your browser.

   ![Step 2 on the Mod chat page](images/mod-chat-07-add-to-server.png)

2. Choose your server and click **Continue**, then **Authorize**. The three things the bot needs (View Channels, Send Messages, Read Message History) are already ticked.
3. Go back to LuckyBot. The step ticks itself off a few seconds later. **Check again** looks right away.

---

## Step 3: Choose the channel

Pick the channel your mods use from the list. Mod chat switches on as soon as you choose one.

![Step 3 with a channel chosen](images/mod-chat-08-choose-channel.png)

A channel the bot cannot use is greyed out and says "the bot is not in this channel". That is normal for a private channel. To let the bot in:

1. In Discord, open the channel's settings (the gear beside its name) and go to **Permissions**.
2. Click **Add members or roles** and type the first letters of your bot's name. It is listed under **Roles**, with the bot's name. Tick it.

   ![Add members or roles, with the bot found under Roles](images/mod-chat-10-find-the-bot.png)

3. The bot shows in the box at the top. Click **Done**.

   ![The bot chosen in the Add members or roles box](images/mod-chat-11-bot-added.png)

4. Go back to LuckyBot. The channel becomes choosable a few seconds later.

---

## Options

- **Your name on what you send.** What you type is posted by the bot, so LuckyBot puts your name in front of it. Leave the box empty to send your lines bare.
- **Also show each mod message as a private line in my chat windows.** With this on, a mod message shows as a card in your LuckyBot chat windows as well as on the Mod chat page. Only you see it. The chat overlay in OBS never draws it. A single chat window can hide these cards in its own settings, under Events, Mod chat.

  ![The option that shows mod messages in your chat windows](images/mod-chat-09-show-in-chat.png)

- **Forget the token** removes the saved token and switches mod chat off.

---

## Using it

**Your mods** type in the Discord channel as usual. Pictures, GIFs and links they post show in LuckyBot too.

**You** read and answer in either place:

- On the **Mod chat** page, type in the box at the bottom and press **Send**. **Answer** on a message sends your line as a Discord reply to it.
- In a **chat window**, click a Mod Chat card to open a box, type and send. It goes to Discord as a reply to that message.

Typing `@name` tags that mod or role in Discord, so they get a notification. `@everyone` and `@here` never notify anyone.

LuckyBot has to be open for messages to arrive. When it starts, it reads the recent messages in the channel, so you can see what was said while it was closed.

---

## If something is not working

| What you see | What to do |
|---|---|
| "Message Content Intent is still off for this bot" | Open the bot's Bot page on Discord, switch on Message Content Intent, click Save Changes, then click **Check again** in LuckyBot. |
| The token is refused | Click Reset Token on Discord, copy the new token and paste it into LuckyBot. A token only works until the next reset. |
| Step 2 does not tick itself off | Make sure you finished Discord's Authorize page for the right server, then click **Check again**. |
| Your channel is greyed out | Add the bot to the channel: its settings, Permissions, Add members or roles. See step 3. |
| Messages do not show in your chat windows | Check that the option above is on, and that the chat window has not hidden Mod chat in its own settings under Events. |
| Nothing arrives at all | Check that the switch at the top right of the Mod chat page is On and that the status line above the messages says it is connected. |
