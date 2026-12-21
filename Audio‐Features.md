## 🎧 Reverb & Impulse Response

Reverb only works when a `.wav` impulse response is provided. Without it, the reverb will not function — the casual sound of the piano will be heard if it's enabled with an empty buffer.

You can import your own `.wav` files (mono or stereo), or use this file with 134 impulse responses included:  
🧷 File not included by default for size reasons.

Here's the link to it: [Samplicity Bri M7 Main – 02 – Wave, 32 bit, 48 Khz, v1.1.zip (409 Mb)](https://web.archive.org/web/20190201211631/http://173.255.214.63/m7lib/Samplicity%20M7%20Main%20-%2002%20-%20Wave,%2032%20bit,%2048%20Khz,%20v1.1.zip)

And its most recent version: [Samplicity – Bricasti IRs version 2023-10.zip (964 Mb)](http://www.samplicity.com/bricasti-m7-impulse-responses/)

Recommended external IR packs:
- [Samplicity Bricasti M7 Impulses (Web Archive)](https://web.archive.org/web/20190201211631/http://www.samplicity.com/bricasti-m7-impulse-responses/)  
  These range from 196MB to 409MB — too large to embed by default.

⚠️ The file will be treated the same whether it’s mono, stereo, left channel, or right channel — so don’t worry too much about what exactly you’re importing.
Sure, it may not be ultra-realistic, but it’s more than enough: it works well, it sounds fine, and it does the job.

---
## 🎵 SoundFonts & MIDI

On first launch, **3 SoundFonts** (`airfont_320_neo`, `Creative (emu10k1) 8MBGMSFX`, `midi_sequencer`) and **10 sample `.mid` files** are automatically added to your recent files so you can test the synthesizer right away.

You can also import your own `.sf2` and `.mid` files. SoundFonts under 20MB are saved automatically in IndexedDB; larger files (which load with a progress bar) can be pinned manually if you want to keep them across sessions.

⚠️ Please note that the overall output level of some instruments — or even specific notes — may sound unexpectedly low. For example, in some soundfonts, certain instruments are routed to the reverb or chorus effects at only 11% (or even 1%) of their full level, making them much quieter than expected when those effects are turned on.  
🎧 This behavior is **not a bug**, nor an issue with this synthesizer — it’s part of the original design of the soundfont itself.

To mitigate this, the app includes a **toggle** in the Reverb and Chorus panels inside the effects window: a green/red button (without an icon) lets you enable or disable `.sf2` effect send levels so the app only uses _your_ settings.

Recommended free SF2s (Wayback Machine):

| Name | Size | Status / Link |
|------|------|------|
| Creative (emu10k1) 8MBGMSFX | 7.2MB | Included by default · [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/Creative%20%28emu10k1%298MBGMSFX.SF2) |
| airfont_320_neo | 18.8MB | Included by default · [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_320_neo.sf2) |
| airfont_340 | 76.8MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_340.sf2) |
| airfont_380_final | 263.1MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_380_final.sf2) |

Those are the best I came up with (the airfont series in particular sounds really good), but if you want to browse more by yourself, the Wayback Machine archive is a great place to look:  
[WayBack Machine page](https://archive.org/download/free-soundfonts-sf2-2019-04)

> Compatible with SoundFont 2 specs (including 24-bit SF2.04 files)!

---

## 🔊 ADSR Behavior

- **SoundFont (`.sf2`) mode:** Each voice uses its own real-time SF2 ADSR envelope (Delay, Attack, Hold, Decay, Sustain, Release), reacting dynamically to Note-Off and the sustain pedal. Held instruments (strings, organs, pads) play as long as they are held and release cleanly on Note-Off, while percussive/plucked instruments (pianos, guitars) resonate naturally with sustain.
- **Classic piano mode:** Recorded piano notes already include their natural decay, with a dynamic release applied on key release. The custom ADSR panel in the Effects window can be toggled on to shape classic piano notes.

---

## 🎨 Per-Key SF2 Instrument Assignment

When a `.sf2` file is loaded, you can assign specific SoundFont instruments directly inside the key reassignment window:
- **Keyboard Mode:** assign a different instrument per piano key (great for keyboard splits).
- **Piano Mode:** assign multiple computer keys to the same piano note with different instruments, or map a single computer key to multiple notes playing different instruments at the same time.
- Assigned instruments appear as **color-coded badges** on the keys (with full SF2 names on hover) and in a **scrollable legend bar** above the piano to highlight or clear any instrument in one click.
