# Closed Captions

Live on-screen captions of your microphone, in English. The speech engine runs on your PC, so your voice is never sent online. The page is marked Experimental.

The page has five tabs: **Live captions**, **Overlay**, **Filters**, **Guests**, and **Transcripts**.

To get started:

1. On **Live captions**, pick your microphone and press **Start captions**.
2. On **Overlay**, press **Make the captions overlay**, choose how it looks, and copy its address into an OBS Browser Source.
3. Talk. Your captions show in OBS, and a transcript of the stream is saved.

## Live captions

![Captions page](images/captions.png)

- **Audio input**: your microphone, or a virtual audio cable such as VB-Cable or VoiceMeeter. **Refresh inputs** looks again if one is missing.
- **Start captions** / **Stop**. While it gets ready the status says what it is doing, such as downloading the speech model. While it runs, a bar shows your microphone level.
- **Speech engine**:
  - **Accurate, with punctuation (Phonon-2)** is the default. It writes punctuation and capitals. The model is about 165 MB and downloads once, the first time you start captions; after that it works offline. On the first start it also times your graphics card, so give it a minute. The page then says what it is running on, for example "Running on your graphics card (..., 69x realtime)".
  - **Basic, for a slower PC** is the earlier engine, with a 40 MB model and no punctuation. If your PC runs the accurate engine too slowly to keep up with speech, the page says so and suggests switching to Basic.
- **Background noise** (accurate engine only): what happens to the sounds between your words. See below.
- **Start captions automatically when LuckyBot opens**.
- **Pause while muted in OBS**: stops captions listening while your microphone is muted. See below.
- A preview box shows each line as it is heard.

Captions keep running when you switch pages, minimize LuckyBot, or put other windows in front of it.

#### Background noise

A speech engine writes the likeliest words for whatever it hears, so a breath after a sentence, key presses, a fan, or a hand on the microphone used to come out as "Yeah" or "Okay". Your microphone now passes through a speech gate that only lets a voice through, so noise is no longer written as words. **Background noise** sets how strict it is:

- **Ignore it (recommended)**: only a voice is captioned. Room noise, breathing, key presses, and clicks are left out. This is the default.
- **Ignore more**: for a loud keyboard or a noisy room. Very quiet speech may be missed.
- **Ignore quiet noise only**: for whispering. Anything loud enough is captioned, a breath included.
- **Caption everything**: every sound goes to the speech engine, which may write words for noise.

The choice is remembered per PC. A desk or microphone stand that rings at the pitch of a voice can still get through now and then.

Sentences also no longer start with a stray "Yeah" or "Okay". The first guess at a sentence waits a moment until the next words back it up, so the first words of a sentence show about half a second later than they used to.

Feed it just your voice, without game audio mixed in, for the most accurate captions. To caption a game or another person's audio, pick a virtual audio cable as the input.

#### Pausing while your microphone is muted

Captions listen to the microphone itself, so muting it in OBS or on a mixer does not stop them by itself. There are two ways to have captions stop when you mute.

**Muted in OBS.** Under **Pause while muted in OBS**, choose your microphone as OBS names it. While that source is muted in OBS, captions stop listening and the status reads "Paused, the microphone is muted in OBS". They start again when you unmute. This needs LuckyBot connected to OBS on the OBS page; while OBS is not connected, captions are not paused. The choice is remembered per PC, and **Off** switches it off.

**Muted on a mixer or on the microphone.** A mute button on a mixer such as a GoXLR, or on the microphone, is one OBS never sees. For that, make a command with a hotkey:

1. On the Chatbot page, make a command and set **When** to **Hotkey**, with a key combination of your choice.
2. Add a **LuckyBot controls** step, set to **Captions** and **Flip** (or one command for **Switch off** and another for **Switch on**).
3. Press the hotkey when you mute, and again when you unmute.

See [Hotkeys](Commands#hotkeys) and the [LuckyBot controls step](Commands#luckybot-controls-step). The LuckyBot window has to be open, since captions run in it.

**Stop** always stops captions, paused or not.

The speech model is Phonon-2 by Fermion Research (CC BY 4.0), built on NVIDIA Parakeet TDT.

## Overlay

The captions overlay is set up on this tab. It does not need the New Overlay picker or the code editor.

![Captions, Overlay tab](images/captions-overlay.png)

1. Press **Make the captions overlay**.
2. Under **Add it to OBS**, press **Copy** and paste the address into an OBS Browser Source, set to the width and height the tab shows.
3. Set the look beside the **Preview**. The preview is the overlay itself, scaled down. While captions are stopped it shows a sample line; **Show a sample** and **Sample with a guest** put one there at any time.

The **Look** settings, in groups:

- **Text**: font (93 to pick from, sorted by name, or **Custom (URL below)** for a web font of your own), font size, weight, text color, and uppercase.
- **Style**: outline color and width, background color and opacity.
- **Layout**: vertical position, horizontal position, and text align.
- **Behavior**: max lines, and **Clear after silence (s)**.
- **Guests**: **Names while a guest is on screen**, and **Your name beside your captions** (empty uses your channel name).

A change shows in the preview at once, saves itself a moment later, and reaches OBS by itself.

It is an ordinary overlay underneath: it is in your Overlays list and can be opened in the overlay editor. **Make another one** makes a second captions overlay, for example for another scene, and a menu at the top picks which one you are editing.

If you already had a Closed Captions overlay, the tab finds it and keeps its address. When it was made with an earlier version of LuckyBot, a notice offers **Update the overlay**: your settings are kept, and code you changed by hand in the overlay editor is replaced. Guests' names need the updated overlay.

## Filters

Filters run before anything reaches your overlay or your saved transcripts. Changes save by themselves.

![Captions, Filters tab](images/captions-filters.png)

- **Slurs**: always hidden. Choose **Remove the word** (the default) or **Show \*\*\* instead**. **Your names** lists names to protect: speech engines sometimes hear a name as a slur, and when a hidden word sounds like one of these names the captions write the name instead.
- **Other words**: five groups, each set to **Leave in**, **Stars**, or **Remove**:
  - Strong swearing
  - Mild swearing
  - Sexual terms
  - Abuse terms
  - Anatomy and medical words

  Three presets set them all at once: **As spoken** (everything left in, the default), **Clean**, and **Family friendly**. **Never hide these words** keeps the words you list whatever the groups are set to. Slurs are hidden regardless.
- **Clean up**: remove filler words (um, uh, er, hmm), remove repeated words ("I I think" becomes "I think"), and capitalize the start of each line and "I".
- **Word fixes**: when the captions hear the left side, they write the right side. Good for your channel name, friends' names, and game words the engine keeps getting wrong. Up to 100.
- **Always hide**: more words to hide, the same way as slurs.
- **Try it**: type a sentence and see what the filters make of it.

The filters also apply to what guests say.

Word lists adapted from the List of Dirty, Naughty, Obscene, and Otherwise Bad Words by Shutterstock (CC BY 4.0).

## Guests

Invite up to 3 people to caption their own microphone onto your captions, for example co-streamers or a podcast guest.

![Captions, Guests tab](images/captions-guests.png)

- Press **Make an invite link** and send the link with **Copy**.
- A guest opens the link in Chrome or Edge on a computer. They need no account and nothing to install. The speech engine runs on their computer (the first start downloads the same 165 MB model there), and only the caption text is sent.
- **On your captions now** lists who joined, with **Talking**, **Connected**, or **Muted** beside each name, and **Mute** and **Remove** buttons. Remove takes someone off; to keep them out, make a new link.
- **Make a new link** or **Turn invites off** removes everyone who joined with the current link.
- While a guest's captions are on screen, each speaker gets a row with their name. On your own, your captions look the way they always do.
- Guest lines go into your transcript under the guest's name.

Inviting guests needs a paid LuckyBot Cloud account connected in Settings, because guests reach you through LuckyBot Cloud and need the internet. Your own captions stay free and work offline. To show guests on stream, update your captions overlay on the Overlay tab if it asks.

## Transcripts

Captions are saved as one transcript per stream. Transcripts stay on your PC.

![Captions, Transcripts tab](images/captions-transcripts.png)

- **Save a transcript while captions are running** turns saving on or off. A transcript starts with your first finished line.
- Each transcript has subs, raids, cheers, tips, redeems, game and title changes, stream markers, clips, and chat activity on the same timeline as your words. **Show stream events** hides or shows them.
- **Search every transcript** finds a word or phrase across all of them.
- The name follows your stream title. Rename it to keep your own; clear the name to follow the stream title again.
- **Chat activity** charts chat messages over the stream. Click a bar to jump there.
- **Chat spikes** lists moments when chat ran well above its usual pace, which are good places to look for clips.
- **Chapters** are built from game and title changes and stream markers. **Copy for YouTube** copies them for a VOD description.
- **Export**: text with timestamps, text only, subtitles (SRT) for the VOD, subtitles (WebVTT), YouTube chapters, or everything (JSON).
- **Finish transcript** ends the one being recorded; **Delete** removes a transcript.

## Captions in a browser

[cloud.luckybot.app/captions](https://cloud.luckybot.app/captions) runs the same speech engine in your browser, without the app. It is free with a LuckyBot Cloud account. It has the same filter groups and fonts, and it gives you its own caption overlay address for OBS.
