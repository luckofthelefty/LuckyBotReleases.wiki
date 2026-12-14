# Video Manager

Browse your VODs and clips.

![Video Manager, VODs](images/video-manager-vods.png)

![Video Manager](images/video-manager-clips.png)

- **VODs**: browse past broadcasts by date range. **Create Clip** on a VOD opens the clip editor.
- **Clips**: filter by range (last stream, 24 hours, 7 or 30 days, all time, custom) and creator, sort by date or views, open a clip with synced chat replay, copy its link, or download it. **Select** enables multi-select for downloading many clips to a folder at once. Deleting and retitling clips happens on Twitch; the page links straight to the Twitch clips manager.

## The clip editor

The clip editor shows the VOD's player, the VOD timeline with your stream markers, and a draggable 5 to 60 second window for the clip.

- Scroll over the timeline to zoom, drag the bar under it to pan, and press **Fit** to see the whole VOD again.
- Drag the window, or click the timeline, to place the clip. The **-1s** and **+1s** buttons beside **Start** and **End** trim it a second at a time, and **Preview** plays it.
- Give the clip a title and create it. It processes on Twitch for a few seconds; then you can open it, copy its link, or edit it on Twitch.

## The event timeline

LuckyBot keeps a record of each stream it is open for, and the clip editor draws that record against the VOD so you can find the good parts without scrubbing.

![The clip editor with the event timeline](images/clip-editor-timeline.png)

- A graph sits under the VOD track and scrolls and zooms with it: chat activity as a filled area, your viewer count as a line, a dot for each event, and a numbered badge for each chat spike.
- A list of the stream's moments sits beside the player, each with its time: chat spikes, gift subs, subs, bits, raids, tips, follows, channel point rewards, and title and category changes. A chip for each kind shows or hides it. Follows and rewards start hidden.
- Click a dot, a badge, or a row and the VOD jumps there, with the clip placed from 20 seconds before the moment to 10 seconds after, ready to trim.

Good to know:

- The record starts with version 0.6.421. A VOD of a stream from before that, or of a stream LuckyBot was closed for, has no events, and the editor says so. Clipping still works the same.
- It needs LuckyBot open while you are live. It does not need captions or the chat bot. Everything stays on your PC.
- The same record is behind the Stream Summary page, where clicking a moment opens that stream's VOD here with the clip already placed. See [Stream Summary](Stream-Summary).
