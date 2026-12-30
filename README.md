<img src="icons/icon128.png" alt="" width="80">

# Stream Captions

**Live subtitles for Kick, Twitch, and almost any video or music. Free and private.**

Stream Captions is a Chrome extension that writes captions over whatever is playing in your tab. Speech recognition runs on your own computer, so your audio never leaves it.

### **[Add to Chrome → Chrome Web Store](https://chromewebstore.google.com/detail/stream-captions/begjmcgoemaocjakcbacmdobfdinhmlg)**

## Get started

1. [Install it](https://chromewebstore.google.com/detail/stream-captions/begjmcgoemaocjakcbacmdobfdinhmlg) from the Chrome Web Store.
2. Open a stream or video on Kick or Twitch. If the page was already open, reload it.
3. Click the extension icon and turn **Captions** on.

The first time, it downloads the speech model, so give it a moment. After that the model is cached.

**On another site:** open the popup and click **Enable on this site**. Chrome asks for permission for that site only.

## What it does

- **Live streams, past streams and music.** If a page has only audio, the captions sit at the bottom of the page.
- **Easy to read.** Each sentence gets its own line, and so does each new speaker.
- **Sounds too,** such as `♪ Music` and `[explosion]`.
- **Per tab.** Turn captions on for one stream and leave the others alone.
- **No account, no API key, no cost per minute.**

## Settings

| Setting | Options |
|---|---|
| **Model** | Tiny (fastest), Base (balanced), Small (most accurate) |
| **Position** | Bottom center, bottom left, bottom right, top center |
| **Language** | English only for now |

## Good to know

- **Speed depends on your computer.** With WebGPU, Tiny and Base are close to real time. Without it, captions are much slower.
- **Live captions run a few seconds behind.** For live streams, use Tiny or Base.
- **Don't mute the player.** A muted player gives the extension nothing to hear. Low volume is fine.
- **YouTube doesn't work yet.**
- **Some other sites stay silent,** because they don't let extensions read their audio.

## Privacy

There's no tracking and no analytics, and audio and captions are never uploaded or saved. The only download is the speech model, from Hugging Face. Details are in [PRIVACY.md](PRIVACY.md).

## For developers

### Run from source

```bash
git clone https://github.com/sinafayazi/stream-captions.git
cd stream-captions
npm install
npm run setup
```

`npm run setup` copies transformers.js and the ONNX runtime into `vendor/`. Then, in Chrome:

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and pick this folder.

`npm run package` builds the zip for the store.

### How it works

```
content script (overlay.js)
  ├─ finds the player's <video> or <audio>
  ├─ taps its audio → speakers (playback is unchanged)
  │                 → AudioWorklet (capture-worklet.js)
  ├─ runs Whisper with transformers.js (WebGPU, or WASM as a fallback)
  │    └─ a word is locked in once two passes agree on it
  └─ draws the captions over the player
```

Whisper runs on the content script's own thread, because content scripts can't start a Worker from an extension URL.

### Planned

- More languages, and translation to English
- YouTube support
- `.srt` and `.vtt` export for past streams
- Caption size, opacity and number of lines
- A keyboard shortcut to turn captions on and off
- Better voice detection, so noise and music cause fewer wrong captions
- More exact timing when trimming audio

Found a bug or have an idea? [Open an issue](https://github.com/sinafayazi/stream-captions/issues).

## License

[MIT](LICENSE). It covers this code, not the streams you caption: reposting someone else's content is still subject to their rights and the site's rules.

Built with [Whisper](https://github.com/openai/whisper) and [transformers.js](https://github.com/huggingface/transformers.js).
