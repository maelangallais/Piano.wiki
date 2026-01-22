## ⌨️ Keyboard Shortcuts (not tooltipped)

Some controls are accessible via keyboard as shortcuts.

So when you are on the effects window you can control theses settings via your keyboard when you're on the concerned window:

- **Volume panel**: `↑ ↓` to increase/decrease volume
- **Panoramic knob**: `W A S D` to move the panner
- **Toggle Effects**: `Enter` or `Space` to enable/disable:
  - Sustain
  - Metronome
  - Reverb
  - Chorus
  - ADSR
  - Echo
  - Distortion
- **Close window**: 'Escape' to close any opened window

---

## 📦 Storage & Limits

All played or loaded files are temporarily stored in RAM so they can be accessed again during the session.

However, only files that are below a certain size limit will be saved persistently and remain available after reloading the site.

- 🎵 Last **10 MIDI files played** (max 500KB each) are cached
- 🎶 Last **5 `.mid` files loaded** (max 500KB each)
- 🥁 Last **5 `.sf2` files loaded** (max 20MB each)
- 🎧 Last **5 `.wav` impulse files** (max 5MB each)

Because .sf2 files often exceed 20MB, I implemented a manual pinning system:
You can manually “pin” a large .sf2 file to force it to persist in IndexedDB, even if it’s too large to be saved automatically.

⚠️ If the storage quota is exceeded, the file will not be saved at all — this is a safety measure to prevent errors and failed imports.

---

## 📜 Some short explanations of tricky features
It may seem a bit tricky at first, but you'll quickly get the hang of it.

You can play everything using just your mouse, so it's easy to try out.

The piano has 88 keys, but a regular keyboard doesn't — so I divided the keyboard into 4 usable octaves, each mapped to 12 keys. You can switch octaves by pressing the digits 1 to 9, which correspond to octaves 0 to 8.

The displayed key labels follow a QWERTY layout, but it works fine with other layouts like AZERTY — just keep in mind that the key shown as "Q" will actually be "A", for example.

Finding 48 usable keyboard keys wasn’t simple, so I had to assign some unusual ones. The default layout might feel odd, but you can change everything using the Assignment Button (the cog).
All key assignment instructions are clearly explained when you open it for the first time.