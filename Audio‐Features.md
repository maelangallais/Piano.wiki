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

⚠️ Please note that the overall output level of some instruments — or even specific notes — may sound unexpectedly low. For example, in the best_for_low_data.sf2 soundfont, certain instruments are routed to the reverb effects processor at only 11% of their full level. As a result, they may sound up to 10 times quieter than expected.
Others are sent at just 1%, making them almost inaudible.
🎧 This behavior is **not a bug**, nor an issue with this synthesizer — it’s part of the original design of the soundfont itself. While it may seem unusual, that’s how the author intended it.

To mitigate this, the app includes a **toggle** to adjust how these effects are handled when they are activated in the effects window. You will find a button, either green or red and wihtout icon to activate / deactivate the inputs from `.sf2` files and only care about _your_ inputs.

You can import your own `.sf2` files, but some are too large to be saved persistently. Files under 20MB are saved; larger files must be pinned manually in IndexedDB.

Recommended free SF2s (Wayback Machine):

| Name | Size | Link |
|------|------|------|
| Creative (emu10k1) 8MBGMSFX | 7.2MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/Creative%20%28emu10k1%298MBGMSFX.SF2) |
| airfont_320_neo | 18.8MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_320_neo.sf2) |
| airfont_340 | 76.8MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_340.sf2) |
| airfont_380_final | 263.1MB | [🔗 Download](https://archive.org/download/free-soundfonts-sf2-2019-04/airfont_380_final.sf2) |

Those are the best I came up with (and I heard about the airfont that are apparently really good) but if you want to check it by yourself the best place to do so (for me) is on the WayBack Machine (but you can surely find SoundFonts else where by yourself if you want to!): 
[WayBack Machine page](https://archive.org/download/free-soundfonts-sf2-2019-04)

> Fully compatible with SoundFont 2 specs !!

---

## 🔊 ADSR Behavior

- `.sf2` notes automatically receive a basic ADSR envelope on load.
- Real recorded piano notes already include their natural decay.
- When you apply your own ADSR, it **layers on top** of the existing one.
- This can cause unusual results but is usually subtle and acceptable.

A **dynamic release** is applied by default when you release a key.
It can feel quite rough or even awkward, and I fully agree — it’s far from perfect.
Accurately predicting how long a sound should take to fade out is tricky, and I haven't found a reliable way to improve it yet.
So yes, it may sound a bit off or unnatural in some cases, but that’s just how it is for now.

I prefer being transparent about this rather than pretending everything works flawlessly.

It only happens on the sounds from `.sf2` files. I mean, there's a dynamic release with the basic piano too but I tried my best to make it as near as perfect as I could and it's fine but for the other intruments, I did not try to find the perfect release time... 
