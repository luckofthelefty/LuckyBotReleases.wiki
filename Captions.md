# Captions

Experimental. Live, on-screen closed captions of your speech, generated on your machine with no cloud service involved.

---

## Setting it up

1. Pick your audio input from the dropdown (your microphone, or a virtual audio cable if you want to caption game or desktop audio). Click **Refresh inputs** if a device you plugged in does not show up.
2. Click **Start**. The first run downloads a small speech model (about 40 MB), then begins listening.
3. Optionally check **Auto-start** so captions begin listening as soon as the app opens.

The status line shows Idle, Downloading model, Listening, or an error. Live partial and final transcriptions appear on the page as you speak.

---

## Showing captions on stream

Add the Closed Captions overlay template from **Overlays > New Overlay**, then copy its URL into an OBS Browser Source, the same as any other overlay. See [[Overlays]].

---

## Getting good accuracy

Speech recognition works best on a clean voice-only input. If you want to caption over game audio, route your mic through a virtual audio device (such as VB-Cable or VoiceMeeter) so the captured input is voice only, not a mix with game sound.
