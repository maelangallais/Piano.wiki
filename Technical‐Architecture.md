## 🧹 Code Notes

- Some features were added over time, so you might find parts of the code that feel inconsistent or unnecessarily       complicated — they probably could have been written more cleanly.
  The overall structure isn't always logical either: certain blocks might appear in the middle of unrelated code, and things aren’t always in the order you’d expect.
  In short... it can get pretty messy.
- Variable names are inconsistent in places (you try naming 2,174 variables!)
- Icons used from [Font Awesome](https://fontawesome.com/) (free tier)

---

## 🔗 Audio Pipeline

The audio engine is based on a complex architecure of nearly 50 connections, including an effects chain and final mastering.


<img src="https://github.com/maelangallais/Piano/blob/main/docs/AudioConnectionPlan.svg" alt="Pipeline Audio" style="max-width: 100%; height: auto;">


> 💡 **Note :** The image above is a preview. For a full technical deep dive and high-precision zoom, please download the **[Visio source file here](https://github.com/maelangallais/Piano/blob/main/docs/AudioConnectionPlan.vsdx)**.

---

## ⚡ Real-Time SoundFont Synthesizer (AudioWorklet)

Instead of pre-rendering `.wav` files offline, `.sf2` playback runs on a handmade **real-time synthesizer** built directly with the `AudioWorklet` API (zero external libraries) and routed into the existing Web Audio effects pipeline:

- **Zero-copy PCM loading:** Samples are parsed once into a single normalized `Float32Array` and transferred directly to the audio thread (with progressive loading for large files over 20 MB).
- **Structure of Arrays (SoA) & zero allocations:** All voice states (up to 128 voices + a 16-slot anti-click fade-out pool) are pre-allocated in flat typed arrays in the `constructor()`, keeping `process()` 100% allocation-free to avoid Garbage Collector audio glitches.
- **Full per-voice DSP:** Real-time linear or cubic interpolation, SF2 sample looping, stereo pair linking, true SF2 ADSR volume envelopes, persistent Biquad low-pass filters, vibrato LFO, exclusive classes (e.g. hi-hats), smart sustain, and gentle soft-clipping headroom.
- **100% offline friendly:** The worklet module is loaded via a `data:` URI so the whole app still works locally by opening the HTML file directly.
